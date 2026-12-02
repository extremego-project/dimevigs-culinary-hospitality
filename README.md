# Dimevigs Culinary & Hospitality

Responsive culinary, cakes & confections, catering, event/interior decoration and hospitality website with server-side Paystack NGN checkout.

## Deploy on Render
1. Create a **public GitHub repository** and upload the contents of this folder.
2. In Render select **New + → Web Service**, then connect the repository.
3. Runtime: Node; Build command: `npm install`; Start command: `npm start`; Health check path: `/health`.
4. Add `PAYSTACK_SECRET_KEY` in Render Environment. Use a Paystack test secret key first (`sk_test_...`); use a live key only when ready to accept real payments.
5. Deploy. Render will provide your public URL.

## Paystack
The secret key is used only on the server via `process.env.PAYSTACK_SECRET_KEY`. Never put it in frontend code or commit it. Checkout initializes a transaction in NGN (amount converted to kobo), redirects to Paystack, then verifies the returned reference server-side.

## Run locally
`npm install`, copy `.env.example` to `.env`, add your test secret key, then `npm start`. Open http://localhost:10000.

Before launch, verify the business contact details and complete a test payment.
