# WFA Asia — payments & shared-data backend

The Express server behind the WFA Asia ordering app (`FD-payment` /
`fd-payment.vercel.app`). It does three separate jobs:

1. **Payments** — creates Stripe Checkout Sessions, verifies them, and
   fires WhatsApp (Green API or Twilio) + email (Resend) notifications
   once a guest pays.
2. **Shared data store** — orders, the menu, tables, outlets, and ad
   banners all live here (in Firestore, if configured — see below), so
   a guest's phone and the merchant's dashboard device see the same
   data instead of each being stuck with their own local copy.
3. **File uploads** — menu photos and ad banners (images/GIFs/video) go
   to Cloud Storage (if configured), returning a URL instead of
   embedding the whole file in Firestore.

This is a real working backend, not a toy — but it's sized for one
venue's worth of traffic, not a production platform. See "Before
relying on this for real" at the bottom for what to tighten up.

## 1. Payments: Stripe

Payments use Stripe Checkout. Set these on the server (never in the
frontend code):

- `STRIPE_SECRET_KEY` — your Stripe secret key (`sk_live_…`, or `sk_test_…`
  while testing)
- `STRIPE_WEBHOOK_SECRET` — the signing secret of the webhook you create in
  step 4

The frontend only needs the backend's address (`BACKEND_URL`); the guest is
sent to Stripe's hosted payment page and brought back to the app afterwards.

## 2. Run it locally

```bash
npm install
cp .env.example .env   # then fill in STRIPE_SECRET_KEY at minimum
npm run dev
```

Listens on `http://localhost:4000` by default.

## 3. Deploy it (Render)

1. Push this folder to its own GitHub repo (`wfa-pay-BE`)
2. [render.com](https://render.com) → **New +** → **Web Service** →
   connect that repo, branch `main`
3. Runtime: **Node** (not Docker) · Build command: `npm install` ·
   Start command: `npm start`
4. Under **Environment**, add at minimum:
   - `STRIPE_SECRET_KEY` and `STRIPE_WEBHOOK_SECRET` (see steps 1 and 4)
   - `ALLOWED_ORIGIN` → `*` for now (tighten to your real frontend URL
     once you have one — see the frontend's own README)
5. Create the service — you'll get a URL like
   `https://wfa-pay-be.onrender.com`

Then put that URL into `BACKEND_URL` near the top of `src/App.jsx` in
the frontend repo.

## 4. Register the Stripe webhook

Stripe Dashboard → Developers → Webhooks → **Add endpoint**:

- Endpoint URL: `<your backend URL>/webhook`
- Event: `checkout.session.completed`
- Copy the endpoint's **signing secret** into `STRIPE_WEBHOOK_SECRET`

The webhook is what records a payment even if the guest closes their phone
right after paying. Requests with a wrong signature are rejected.

## 5. Set up persistent storage (Firestore)

Without this, orders/menu/etc. live in server memory and **reset every
time the server restarts** (Render's free tier does this after ~15 min
idle, and on every redeploy). Firestore fixes that — data survives
restarts permanently.

1. [console.cloud.google.com](https://console.cloud.google.com) →
   create a project (or use an existing one)
2. Search **Firestore** → **Create database** → **Native mode** → pick
   a region
3. **⚠️ Note the exact database ID it gets** — shown at the top of the
   Firestore page (e.g. `wfa-data`). This is NOT necessarily
   `"(default)"`, and it matters — see the warning box below.
4. **IAM & Admin → Service Accounts → Create Service Account** → give
   it the **Cloud Datastore User** role
5. That service account → **Keys** → **Add Key → Create new key →
   JSON** — downloads a `.json` file
6. Copy that file's entire contents into a Render environment variable
   named `GOOGLE_SERVICE_ACCOUNT_JSON`
7. If your database ID isn't `wfa-data`, also add
   `FIRESTORE_DATABASE_ID` on Render set to the real one

Check Render's **Logs** tab after it redeploys — you should see:
```
Firestore connected (database: "wfa-data") — data will persist across restarts.
```

**⚠️ Database name gotcha (cost us a while to track down):** the
Firestore client defaults to a database literally named `"(default)"`.
If your database was created with a custom name (which the Firestore
console does by default) rather than `"(default)"`, connecting without
specifying the name doesn't fail loudly — it logs a successful-looking
"Firestore connected" message, but then every actual read/write fails
with a `5 NOT_FOUND` error, because it's silently trying to reach a
database that doesn't exist. This file already handles it correctly
(`getFirestore(app, databaseId)`, defaulting to `"wfa-data"`, override-
able via `FIRESTORE_DATABASE_ID`) — just make sure that name actually
matches what you see in the Firestore console.

If `GOOGLE_SERVICE_ACCOUNT_JSON` is missing entirely, you'll instead
see `[notice] GOOGLE_SERVICE_ACCOUNT_JSON not set...` — the server
still runs fine, just without persistence, until you set it.

## 6. Set up file storage (Cloud Storage)

Firestore caps every document at **1MiB** — a single decent photo, and
especially any video clip, can exceed that on its own. Without Cloud
Storage set up, menu photo/banner uploads will eventually fail with a
Firestore `INVALID_ARGUMENT: ... exceeds the maximum allowed size`
error once they get large enough.

1. Same Google Cloud project as above → search **Cloud Storage** →
   **Buckets** → **Create**
2. Name it anything globally unique (e.g.
   `your-project-id-media`) · same region as Firestore · leave
   **Uniform bucket-level access** on (Google's current default — the
   code is written to work with this)
3. **Remove Public Access Prevention** on the bucket (Bucket details →
   "Public access" section) — this has to be off before you can grant
   public read access in the next step
4. Bucket → **Permissions** → **Grant access** → principal `allUsers`
   → role **Storage Object Viewer** → Save (confirms it's making the
   bucket's contents publicly readable — expected, since these are
   guest-facing menu photos/banners)
5. **IAM & Admin → IAM** → find your service account (the same one
   from step 5 above) → edit → **Add another role** → **Storage Object
   Admin** — without this specific role, uploads fail with a `403:
   storage.objects.create` permission error even though Firestore
   itself works fine (these are separate Google services with
   separate permissions)
6. Add `GCS_BUCKET_NAME` on Render, set to your bucket's exact name

Check Render's Logs for:
```
Cloud Storage connected (bucket: "your-bucket-name").
```

If `GCS_BUCKET_NAME` isn't set, uploads keep working the old way
(embedded directly in Firestore) until they hit the 1MiB ceiling.

## 7. WhatsApp and email (optional)

Both are independently optional — if their env vars are missing, that
notification channel is just skipped (logged, not thrown).

- **WhatsApp**: Twilio's WhatsApp sandbox works immediately for testing
  (numbers must first "join" the sandbox by messaging a code). For a
  real business number, apply through Twilio for WhatsApp Business API
  access — involves Meta business verification, takes a few days.
- **Email**: [Resend](https://resend.com) needs a verified sending
  domain before `RECEIPT_FROM_EMAIL` will work. Any transactional
  email provider (Postmark, SendGrid) would drop in similarly — swap
  the `fetch` call in `notifyOnPayment()`.

### WhatsApp: Green API (preferred) or Twilio

The backend sends WhatsApp through [Green API](https://green-api.com). Two
ways to set it up; settings saved in the app win over environment variables,
and Twilio is used only if neither is set. With nothing set, WhatsApp is
skipped and logged.

**A. In the app (easiest): Merchant → WhatsApp.** Enter the Green API
instance ID, token, optional API URL, and the merchant / supplier numbers,
then press **Send test message**. The token is encrypted on the server
(AES-256-GCM) and never shown again, only its last four characters. This
screen is protected by an admin key, not the browser PIN. Set these two on
the backend first (each 16+ random characters):

| Variable | Purpose |
| --- | --- |
| `ADMIN_API_KEY` | You type this into Merchant → WhatsApp to unlock it. Admin routes refuse everything if it isn't set |
| `CONFIG_ENCRYPTION_KEY` | Encrypts the saved token. Back it up: if it is lost, re-enter the token |

**B. Environment variables (fallback):**

| Variable | Value |
| --- | --- |
| `GREENAPI_ID_INSTANCE` | Instance ID from the Green API console |
| `GREENAPI_API_TOKEN` | API token of that instance (keep it secret) |
| `GREENAPI_API_URL` | Optional. The API URL shown for your instance in the console; defaults to `https://api.green-api.com` |
| `MERCHANT_WHATSAPP_NUMBER` | Number(s) that get "New order paid"; international format, comma-separated for several |
| `SUPPLIER_WHATSAPP_NUMBER` | Optional. Number(s) that get the "Restock check" message |

The instance must show as **authorized** (WhatsApp account linked by QR code)
in the Green API console, or sends fail. Numbers like `+65 9123 4567` are
converted to Green API's `6591234567@c.us` form; a group id ending in
`@g.us` is passed through as is. A failed send is logged
(`Green API WhatsApp send failed: HTTP …`) and never blocks the order.

Other variables on Render → Environment (or Cloud Run → Variables & Secrets):
`RESEND_API_KEY`, `RECEIPT_FROM_EMAIL`. For Twilio instead:
`TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_WHATSAPP_FROM`.

## Request size limit

Uploads are sent here as base64 in the request body before being
forwarded to Cloud Storage. The body parser accepts up to **25mb** per
request — comfortably covers a few photos or a short, compressed video
clip. A `413 Payload Too Large` error means this limit
(`express.json({ limit: ... })` near the top of `server.js`) needs
raising — though keeping uploads small in the first place is the
better fix; see the frontend README's content specs.

## What each endpoint does

| Endpoint | Purpose |
|---|---|
| `POST /create-checkout-session` | Starts a Stripe checkout for a cart total (the real total — subtotal + service charge + GST). Saves the order as pending first |
| `GET /checkout-session/:id` | Looks up payment status for a session |
| `POST /order-paid` | Re-verifies with Stripe, fires notifications, records the order once |
| `POST /webhook` | Stripe's own confirmation — the reliable source of truth |
| `GET/PUT /arena/:venue/:collection[/:id]` | Social Arena games and birthday gifts (tables online, challenges, gifts) |
| `POST /upload` | Saves a file to Cloud Storage, returns its URL |
| `GET /orders`, `POST /orders` | Shared order list (each order is its own record — safe against two orders arriving at once). Each order includes `subtotal`, `serviceCharge`, and `gst` alongside the final `total`, for reporting. |
| `POST /orders/seed` | One-time demo history load, guarded against overwriting real orders |
| `GET /notifications`, `POST /notifications` | Shared WhatsApp/email activity log |
| `GET /store/:key`, `POST /store/:key` | Generic storage for the menu, tables, outlets, banners, and GST/service charge settings (key `wfa-tax-settings`) |
| `GET/PUT/DELETE /admin/whatsapp-config`, `POST /admin/whatsapp-config/test` | Saved WhatsApp (Green API) settings. Need the `x-admin-key` header |

## Before relying on this for real

- Run one Stripe test payment end to end (test keys) and confirm the order lands on the dashboard even if you close the tab right after paying
- Tighten `ALLOWED_ORIGIN` to your actual frontend domain instead of `*`
- Set up Firestore (step 5) and Cloud Storage (step 6) if you haven't
  — without them, data resets on restart and uploads eventually fail
- Add real request logging/monitoring
- Consider rate-limiting the public endpoints
- Move off Twilio's WhatsApp sandbox to a verified business sender
  before depending on those notifications for real service
