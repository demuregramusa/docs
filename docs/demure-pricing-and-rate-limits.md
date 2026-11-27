# DemureGram Ecosystem Pricing, Rate Limits & PayPal / Whop Integration

All DemureGram platforms share one central edge billing, entitlement, and rate-limiting hub at **`https://billing.demuregram.com`**.

## Payment Gateways
- **PayPal Subscriptions (Live):** PayPal Balance, Venmo (US), Pay Later, and debit/credit cards (`POST https://billing.demuregram.com/api/checkout/paypal`).
- **Whop Checkout (Ready):** Cards, Apple Pay, Google Pay, crypto, and affiliate referrals (`POST https://billing.demuregram.com/api/checkout/whop`).
- **Admin Lifetime Unlimited:** `iam23yhb@gmail.com` always resolves to `admin_lifetime` (zero ads, zero rate limits across all 8 platforms).

## Ecosystem Pricing & Rate-Limit Matrix

| Platform | Free (Ad-Supported) | Pro Tier | Business / Family | Burst Limit |
| --- | --- | --- | --- | --- |
| **Demure One All-Access** | — | **\$12.99/mo** (\$119/yr) | **\$24.99/mo** (5 seats) | 240–600 req/min |
| **FamilyFlix** | \$0 (23,275+ titles w/ VAST ads) | **\$3.99/mo** (\$34.99/yr, Ad-Free 4K) | **\$6.99/mo** (6 profiles, 5 streams) | 120–600 req/min |
| **BRiNn Mobile & Cloud** | \$0 (WebRTC + Global TURN) | **\$4.99/mo** (1 US line, 500 mins, 1,000 SMS) | **\$9.99/mo** (2 lines, 2,500 mins, 5,000 SMS) | 30–240 req/min |
| **ChatDPI Platform** | \$0 (30 prompts/day) | **\$6.99/mo** (3,000 prompts/mo) | **\$14.99/mo** (15,000 API/chat calls) | 20–360 req/min |
| **LibreChat + Agents + RAG + Code** | \$0 (25 msgs/day) | **\$5.99/mo** (1,500 runs, 50 RAG docs) | Included in Demure One Family | 90 req/min |
| **AI Media Studio (Flux2 + Wan2.2)** | \$0 (5 images/day watermarked) | **\$7.99/mo** (250 HD images + 20 videos/mo) | Included in Demure One Family | 15 jobs/min |
| **CashOut Lock Reserve** | \$0 (1 lock vault) | **\$2.99/mo** (10 vaults, exports) | **\$7.99/mo** (unlimited vaults) | 60–120 req/min |
| **Demure Speed Builder** | \$0 (BYO AI key, 20 runs/day) | **\$7.99/mo** (200 runs/day, custom domains) | **\$19.99/mo** (1,000 runs/day) | 30–120 req/min |
| **DemureGram Social** | \$0 (ad-supported feed) | **\$2.99/mo** (Verified, ad-free, HD reels) | **\$7.99/mo** (analytics & reach) | 180 req/min |

## Live API & Webhook Endpoints
- **Pricing Portal:** `https://billing.demuregram.com/pricing`
- **Health & Gateway Status:** `GET https://billing.demuregram.com/health`
- **User Entitlements:** `GET https://billing.demuregram.com/api/entitlements?email=<email>&app=<app>`
- **Rate-Limit & Quota Guard:** `POST https://billing.demuregram.com/api/ratelimit/check`
- **PayPal Webhook:** `POST https://billing.demuregram.com/api/webhooks/paypal`
- **Whop Webhook:** `POST https://billing.demuregram.com/api/webhooks/whop`
