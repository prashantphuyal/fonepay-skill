---
name: fonepay
description: Integrate Fonepay Dynamic QR payment for Nepal. Use when the user asks to add Fonepay payment, generate a QR code for payment, implement Fonepay integration, or handle payment verification with Fonepay.
argument-hint: [backend: supabase|lambda|other] [frontend: react|vue|other]
---

You are helping the user integrate Fonepay Dynamic QR — a payment network used in Nepal.

## Overview

The integration has 5 parts:
1. **Backend:** `generate-fonepay-qr` — HMAC-SHA512 sign + call Fonepay API → return qrMessage + WebSocket URL + PRN
2. **Backend:** `verify-fonepay-payment` — check payment status by PRN (used for polling)
3. **Frontend:** Generate QR on button click, open modal
4. **Frontend:** QR modal with 3 payment detection methods (WebSocket + polling + manual button)
5. **Frontend:** 5-minute expiry countdown + cleanup on close

Always ask the user which backend platform (Supabase Edge Functions, AWS Lambda, etc.) and frontend framework (React, Vue, etc.) if not specified in $ARGUMENTS. Default to **Supabase + React** if unspecified.

---

## Secrets — Backend Only (NEVER expose to frontend)

| Secret Name | Description |
|---|---|
| `FONEPAY_MERCHANT_CODE` | Merchant code |
| `FONEPAY_MERCHANT_SECRET` | HMAC-SHA512 signing key |
| `FONEPAY_USERNAME` | API username |
| `FONEPAY_PASSWORD` | API password |

### Setting secrets on Supabase (two ways)

**Via dashboard (easiest):**
Go to `https://supabase.com/dashboard/project/YOUR_REF/settings/functions` → Edit secrets → add all 4.

**Via CLI:**
```sh
supabase secrets set \
  FONEPAY_MERCHANT_CODE=your_code \
  FONEPAY_MERCHANT_SECRET=your_secret \
  FONEPAY_USERNAME=your_username \
  "FONEPAY_PASSWORD=your_password"
```

> ⚠️ **Most common failure:** If you get `INVALID USERNAME OR PASSWORD` from Fonepay, the secrets are not set in the Supabase project. The function deployed fine but the env vars are empty. Fix: set secrets via dashboard or CLI above.

---

## HMAC Signature Reference

| Operation | Data to hash | Algorithm | Output |
|---|---|---|---|
| Generate QR | `amount,prn,merchantCode,remarks1,remarks2` | HMAC-SHA512 | lowercase hex |
| Verify Payment | `prn,merchantCode` | HMAC-SHA512 | lowercase hex |

---

## Step 1 — Backend: Generate QR (Supabase Edge Function)

**File:** `supabase/functions/generate-fonepay-qr/index.ts`
**Deploy:** `supabase functions deploy generate-fonepay-qr --no-verify-jwt`

```typescript
import "@supabase/functions-js/edge-runtime.d.ts";

const corsHeaders = {
  "Access-Control-Allow-Origin": "*",
  "Access-Control-Allow-Headers": "authorization, x-client-info, apikey, content-type",
};

Deno.serve(async (req) => {
  if (req.method === "OPTIONS") {
    return new Response(null, { headers: corsHeaders });
  }

  try {
    const { amount, remarks1, remarks2 } = await req.json();

    if (!amount || amount <= 0) {
      return new Response(
        JSON.stringify({ error: "Invalid amount" }),
        { status: 400, headers: { ...corsHeaders, "Content-Type": "application/json" } }
      );
    }

    const merchantCode = Deno.env.get("FONEPAY_MERCHANT_CODE")!;
    const merchantSecret = Deno.env.get("FONEPAY_MERCHANT_SECRET")!;
    const username = Deno.env.get("FONEPAY_USERNAME")!;
    const password = Deno.env.get("FONEPAY_PASSWORD")!;

    // Unique transaction ID (PRN)
    const transactionId = `POS_${crypto.randomUUID().replace(/-/g, "").slice(0, 20)}`;

    // HMAC-SHA512: amount,prn,merchantCode,remarks1,remarks2
    const dataToHash = `${amount},${transactionId},${merchantCode},${remarks1 || ""},${remarks2 || ""}`;
    const encoder = new TextEncoder();
    const key = await crypto.subtle.importKey(
      "raw",
      encoder.encode(merchantSecret),
      { name: "HMAC", hash: "SHA-512" },
      false,
      ["sign"]
    );
    const signature = await crypto.subtle.sign("HMAC", key, encoder.encode(dataToHash));
    const dataValidation = Array.from(new Uint8Array(signature))
      .map((b) => b.toString(16).padStart(2, "0"))
      .join("");

    const payload = {
      amount,
      remarks1: remarks1 || "",
      remarks2: remarks2 || "",
      prn: transactionId,
      merchantCode,
      dataValidation,
      username,
      password,
    };

    const response = await fetch(
      "https://merchantapi.fonepay.com/api/merchant/merchantDetailsForThirdParty/thirdPartyDynamicQrDownload",
      {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify(payload),
      }
    );

    const data = await response.json();

    // GOTCHA: Fonepay sometimes returns localhost in the WebSocket URL — fix it
    let wsUrl = data.thirdpartyQrWebSocketUrl || "";
    if (wsUrl && (wsUrl.includes("localhost") || wsUrl.includes("127.0.0.1"))) {
      const wsPath = wsUrl.replace(/^wss?:\/\/[^/]+/, "");
      wsUrl = `wss://ws.fonepay.com${wsPath}`;
    }

    return new Response(
      JSON.stringify({ ...data, thirdpartyQrWebSocketUrl: wsUrl, prn: transactionId }),
      { headers: { ...corsHeaders, "Content-Type": "application/json" } }
    );
  } catch (error) {
    return new Response(
      JSON.stringify({ error: error instanceof Error ? error.message : String(error) }),
      { status: 500, headers: { ...corsHeaders, "Content-Type": "application/json" } }
    );
  }
});
```

---

## Step 2 — Backend: Verify Payment Status (Supabase Edge Function)

**File:** `supabase/functions/verify-fonepay-payment/index.ts`
**Deploy:** `supabase functions deploy verify-fonepay-payment --no-verify-jwt`

```typescript
import "@supabase/functions-js/edge-runtime.d.ts";

const corsHeaders = {
  "Access-Control-Allow-Origin": "*",
  "Access-Control-Allow-Headers": "authorization, x-client-info, apikey, content-type",
};

Deno.serve(async (req) => {
  if (req.method === "OPTIONS") {
    return new Response(null, { headers: corsHeaders });
  }

  try {
    const { prn } = await req.json();

    if (!prn) {
      return new Response(
        JSON.stringify({ error: "PRN (transaction ID) is required" }),
        { status: 400, headers: { ...corsHeaders, "Content-Type": "application/json" } }
      );
    }

    const merchantCode = Deno.env.get("FONEPAY_MERCHANT_CODE")!;
    const merchantSecret = Deno.env.get("FONEPAY_MERCHANT_SECRET")!;
    const username = Deno.env.get("FONEPAY_USERNAME")!;
    const password = Deno.env.get("FONEPAY_PASSWORD")!;

    // HMAC-SHA512: prn,merchantCode
    const dataToHash = `${prn},${merchantCode}`;
    const encoder = new TextEncoder();
    const key = await crypto.subtle.importKey(
      "raw",
      encoder.encode(merchantSecret),
      { name: "HMAC", hash: "SHA-512" },
      false,
      ["sign"]
    );
    const signature = await crypto.subtle.sign("HMAC", key, encoder.encode(dataToHash));
    const dataValidation = Array.from(new Uint8Array(signature))
      .map((b) => b.toString(16).padStart(2, "0"))
      .join("");

    const response = await fetch(
      "https://merchantapi.fonepay.com/api/merchant/merchantDetailsForThirdParty/thirdPartyDynamicQrGetStatus",
      {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ prn, merchantCode, dataValidation, username, password }),
      }
    );

    const data = await response.json();
    return new Response(JSON.stringify(data), {
      headers: { ...corsHeaders, "Content-Type": "application/json" },
    });
  } catch (error) {
    return new Response(
      JSON.stringify({ error: error instanceof Error ? error.message : String(error) }),
      { status: 500, headers: { ...corsHeaders, "Content-Type": "application/json" } }
    );
  }
});
```

> **Note on IDE errors:** If the editor shows `Cannot find name 'Deno'` — this is a cosmetic IDE issue only (missing Deno language extension). The functions deploy and run perfectly on Supabase's Deno runtime regardless.

---

## Step 3 — Frontend: Call Generate QR (React)

Store these in `.env.local` (Vite) — never hardcode:
```
VITE_SUPABASE_URL=https://YOUR_REF.supabase.co
VITE_SUPABASE_ANON_KEY=your_anon_key
```

```tsx
const BACKEND_URL = import.meta.env.VITE_SUPABASE_URL;
const ANON_KEY = import.meta.env.VITE_SUPABASE_ANON_KEY;

const generateQR = async () => {
  const response = await fetch(`${BACKEND_URL}/functions/v1/generate-fonepay-qr`, {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      apikey: ANON_KEY,
      Authorization: `Bearer ${ANON_KEY}`,
    },
    body: JSON.stringify({
      amount: 35000,               // amount in paisa or rupees per your merchant config
      remarks1: "Purchase; CompanyName",
      remarks2: "CustomerName",
    }),
  });

  const data = await response.json();

  if (data?.qrMessage) {
    // Open modal — pass: data.qrMessage, data.thirdpartyQrWebSocketUrl, data.prn
  } else {
    // Show error: data.error or data.message
  }
};
```

---

## Step 4 — Frontend: QR Modal (React)

Complete production-ready modal with all 3 detection methods:

```tsx
import { useEffect, useRef, useState } from "react";

const BACKEND_URL = import.meta.env.VITE_SUPABASE_URL;
const ANON_KEY = import.meta.env.VITE_SUPABASE_ANON_KEY;
const QR_EXPIRY_SECONDS = 5 * 60;

export function FonepayQRModal({ qrMessage, websocketUrl, prn, amount, onSuccess, onClose }) {
  const [secondsLeft, setSecondsLeft] = useState(QR_EXPIRY_SECONDS);
  const [qrScanned, setQrScanned] = useState(false);
  const [checking, setChecking] = useState(false);
  const successHandled = useRef(false);
  const wsRef = useRef(null);
  const pollRef = useRef(null);
  const timerRef = useRef(null);

  const cleanup = () => {
    wsRef.current?.close();
    if (pollRef.current) clearInterval(pollRef.current);
    if (timerRef.current) clearInterval(timerRef.current);
  };

  // Guard: prevent duplicate success from WS + polling racing
  const handleSuccess = () => {
    if (successHandled.current) return;
    successHandled.current = true;
    cleanup();
    onSuccess();
  };

  const checkPayment = async (manual = false) => {
    if (manual) setChecking(true);
    try {
      const res = await fetch(`${BACKEND_URL}/functions/v1/verify-fonepay-payment`, {
        method: "POST",
        headers: {
          "Content-Type": "application/json",
          apikey: ANON_KEY,
          Authorization: `Bearer ${ANON_KEY}`,
        },
        body: JSON.stringify({ prn }),
      });
      const data = await res.json();

      // Check ALL success indicators Fonepay may return
      const isSuccess =
        data?.isSuccess === true ||
        data?.paymentSuccess ||
        data?.transactionStatus?.paymentSuccess ||
        data?.status === "SUCCESS" ||
        data?.statusCode === "S00";

      // QR scanned but not yet paid
      const isScanned = data?.statusCode === "S01" || data?.qrVerified;

      if (isScanned) setQrScanned(true);
      if (isSuccess) handleSuccess();
    } finally {
      if (manual) setChecking(false);
    }
  };

  useEffect(() => {
    // 5-minute countdown
    timerRef.current = setInterval(() => {
      setSecondsLeft((s) => {
        if (s <= 1) { cleanup(); return 0; }
        return s - 1;
      });
    }, 1000);

    // WebSocket — primary real-time detection (direct to Fonepay's WS server)
    try {
      const ws = new WebSocket(websocketUrl);
      wsRef.current = ws;
      ws.onmessage = (event) => {
        try {
          const raw = JSON.parse(event.data);
          // GOTCHA: transactionStatus may be double-serialized (string inside JSON)
          const txStatus =
            typeof raw.transactionStatus === "string"
              ? JSON.parse(raw.transactionStatus)
              : raw.transactionStatus;
          if (txStatus?.paymentSuccess) handleSuccess();
          else if (txStatus?.qrVerified) setQrScanned(true);
        } catch (_) {}
      };
    } catch (_) {}

    // Polling fallback every 3s — CRITICAL: mobile users switch apps, killing WebSocket
    pollRef.current = setInterval(() => checkPayment(), 3000);

    return cleanup;
  }, []);

  const expired = secondsLeft === 0;
  const mins = String(Math.floor(secondsLeft / 60)).padStart(2, "0");
  const secs = String(secondsLeft % 60).padStart(2, "0");

  return (
    <div className="modal-overlay" onClick={(e) => e.target === e.currentTarget && onClose()}>
      <div className="modal">
        <button className="modal-close" onClick={onClose}>✕</button>
        <h2>Pay with Fonepay</h2>
        <p className="modal-amount">Rs {amount?.toLocaleString()}</p>

        {!expired ? (
          <>
            <div className="qr-wrapper">
              <img
                src={`https://api.blanxer.com/public/qr?q=${encodeURIComponent(qrMessage)}`}
                alt="Scan with your banking app"
                width={220}
                height={220}
              />
            </div>
            <p className="instructions">Open your banking app and scan the QR code</p>
            {qrScanned && <p className="scanned-notice">QR scanned — waiting for confirmation...</p>}
            <div className="timer">
              Expires in <span className={secondsLeft < 60 ? "timer-urgent" : ""}>{mins}:{secs}</span>
            </div>
            <button className="check-btn" onClick={() => checkPayment(true)} disabled={checking}>
              {checking ? "Checking..." : "Check Payment"}
            </button>
          </>
        ) : (
          <div className="expired">
            <p>QR code expired.</p>
            <button className="check-btn" onClick={onClose}>Generate New QR</button>
          </div>
        )}
      </div>
    </div>
  );
}
```

---

## Step 5 — Supabase Project Setup Checklist

```
□ supabase init                                    (in project root)
□ supabase functions new generate-fonepay-qr
□ supabase functions new verify-fonepay-payment
□ Write function code (Steps 1 & 2 above)
□ supabase link --project-ref YOUR_REF
□ Set secrets via dashboard OR supabase secrets set
□ supabase functions deploy generate-fonepay-qr --no-verify-jwt
□ supabase functions deploy verify-fonepay-payment --no-verify-jwt
□ Add VITE_SUPABASE_URL and VITE_SUPABASE_ANON_KEY to .env.local
□ Add .env.local and supabase/functions/.env to .gitignore
```

**Quick test (curl) to verify functions are working:**
```sh
curl -s -X POST "https://YOUR_REF.supabase.co/functions/v1/generate-fonepay-qr" \
  -H "Content-Type: application/json" \
  -H "apikey: YOUR_ANON_KEY" \
  -H "Authorization: Bearer YOUR_ANON_KEY" \
  -d '{"amount": 10, "remarks1": "Test", "remarks2": "Test"}'
```
Expected: response with `qrMessage` field. If you get `INVALID USERNAME OR PASSWORD` → secrets not set.

---

## Key Gotchas (battle-tested — apply every time)

1. **Secrets not set = `INVALID USERNAME OR PASSWORD`** — The most common failure. Fonepay returns a 409 with this message when `FONEPAY_USERNAME`/`FONEPAY_PASSWORD` env vars are empty. Always set secrets via Supabase dashboard or CLI before testing.

2. **WebSocket URL fix** — Fonepay sometimes returns `localhost` or `127.0.0.1` in `thirdpartyQrWebSocketUrl`. Always replace the host with `wss://ws.fonepay.com`.

3. **Double-serialized JSON** — `transactionStatus` in WebSocket messages may be a JSON string inside JSON. Always parse it with: `typeof raw.transactionStatus === "string" ? JSON.parse(raw.transactionStatus) : raw.transactionStatus`

4. **Never WebSocket-only** — Mobile users switch to their banking app to pay, which drops the WebSocket connection. Polling every 3s via the verify endpoint is mandatory as a fallback.

5. **`successHandled` ref** — WebSocket and polling can both detect success at the same moment. Always guard with `if (successHandled.current) return` to prevent double-firing success callbacks.

6. **`--no-verify-jwt` on deploy** — Fonepay callbacks are public-facing. Both edge functions must be deployed without JWT verification.

7. **`error instanceof Error ? error.message : String(error)`** — In Deno/TypeScript strict mode, `catch (error)` types `error` as `unknown`. Always use this pattern instead of `error.message` directly.

---

## Debugging Guide

| Symptom | Cause | Fix |
|---|---|---|
| `INVALID USERNAME OR PASSWORD` | Secrets not set in Supabase | Set via dashboard → Settings → Functions → Edit secrets |
| QR image shows broken/blank | `qrMessage` is empty or invalid | Check function response in browser DevTools Network tab |
| WebSocket never fires | Mobile app switching drops WS | Normal — polling handles it |
| Success fires twice | Missing `successHandled` ref guard | Add `useRef(false)` guard |
| QR image loads but wrong | Wrong QR service URL | Use `https://api.blanxer.com/public/qr?q={encoded}` |
| `Cannot find name 'Deno'` in editor | Missing Deno language extension | IDE-only error, safe to ignore — won't affect deployment |

---

## Architecture

```
User clicks "Pay" → Frontend
    ↓
POST /generate-fonepay-qr (Supabase Edge Function)
    ↓ HMAC-SHA512 sign → POST Fonepay API
    ↓ returns: qrMessage, wsUrl (fixed), prn
Frontend QR Modal:
    ├── QR image (https://api.blanxer.com/public/qr?q=...)
    ├── WebSocket → wss://ws.fonepay.com/... (real-time, primary)
    ├── setInterval 3s → POST /verify-fonepay-payment (polling fallback)
    ├── "Check Payment" button (manual fallback)
    └── 5-min countdown timer → expires → "Generate New QR"

User scans QR in banking app → pays
    ↓
WebSocket message OR polling response → paymentSuccess = true
    ↓ (guarded by successHandled ref)
onSuccess() → show success UI → optional webhook (n8n, Zapier)
```
