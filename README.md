<div align="center">

  <img src="assets/logo.png" alt="Tampyo" width="260">

  <h3>Digital loyalty cards in Apple Wallet and Google Wallet, for local shops.</h3>

  <p>
    <img alt="Status: pre-launch" src="https://img.shields.io/badge/Status-Pre--launch-30363D?style=flat-square">
    <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-30363D?style=flat-square&logo=typescript&logoColor=white">
    <img alt="Next.js" src="https://img.shields.io/badge/Next.js-30363D?style=flat-square&logo=nextdotjs&logoColor=white">
    <img alt="Fastify" src="https://img.shields.io/badge/Fastify-30363D?style=flat-square&logo=fastify&logoColor=white">
    <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-30363D?style=flat-square&logo=postgresql&logoColor=white">
    <img alt="Apple Wallet" src="https://img.shields.io/badge/Apple_Wallet-30363D?style=flat-square&logo=apple&logoColor=white">
    <img alt="Google Wallet" src="https://img.shields.io/badge/Google_Wallet-30363D?style=flat-square&logo=google&logoColor=white">
  </p>

  <p>
    <a href="https://tampyo.fr"><strong>tampyo.fr</strong></a>
    &nbsp;·&nbsp;
    <a href="README.fr.md">Version française</a>
    &nbsp;·&nbsp;
    <a href="docs/architecture.md">Architecture</a>
  </p>

  <img src="assets/hero.png" alt="The merchant dashboard of a demo pizzeria, with visits over 30 days, next to an iPhone showing its stamp card: 5 stamps out of 10" width="100%">

</div>

> This repository contains documentation and visuals only; Tampyo's source code is proprietary.

## What is Tampyo

Neighbourhood shops still run loyalty on paper cards that customers forget, lose or put through the wash. Tampyo moves that card to the customer's phone.

**For the merchant.** Set up a card with stamps or points, print a counter poster, and credit purchases from any phone or tablet. The dashboard shows who comes back and when. On the Pro plan, announcements and birthday messages reach the customers who agreed to receive them.

**For the customer.** Scan the poster, fill in a short form, add the card to the phone's wallet. There is no app to install, and the balance updates by itself after each visit.

## How it works

<table>
  <tr>
    <td width="20%"><img src="assets/step-1-poster.png" alt="Counter poster of a demo beauty salon with a QR code"></td>
    <td width="20%"><img src="assets/step-2-signup.png" alt="Sign-up form on a phone, in the salon's colours"></td>
    <td width="20%"><img src="assets/step-3-wallet.png" alt="Loyalty card on an iPhone, 41 points out of 100"></td>
    <td width="20%"><img src="assets/step-4-till.png" alt="Till screen scanning the customer's QR code"></td>
    <td width="20%"><img src="assets/step-5-reward.png" alt="Till screen: 104 points, a free treatment ready to be given"></td>
  </tr>
  <tr>
    <td valign="top"><strong>1. Scan.</strong> The customer scans the shop's poster.</td>
    <td valign="top"><strong>2. Sign up.</strong> A short form and a code by email.</td>
    <td valign="top"><strong>3. Add.</strong> The card goes into the phone's wallet.</td>
    <td valign="top"><strong>4. Credit.</strong> At the till, the merchant scans the card and enters the amount.</td>
    <td valign="top"><strong>5. Reward.</strong> Once the threshold is reached, the till offers it.</td>
  </tr>
</table>

What happens at the till, and on the customer's phone a moment later:

<div align="center">
  <img src="assets/scan-to-pass.gif" alt="Left, the till scans a QR code, finds Julie Martin and adds 18 points. Right, her card goes from 41 to 59 points and a notification appears" width="620">
</div>

<sub>The till is the real application, reading a real QR code. The phone is Tampyo's own preview of the pass, not a recording of a device. All shops and customers shown here are fictional. The product is in French, its launch market.</sub>

## Screenshots

<table>
  <tr>
    <td colspan="2"><img src="assets/dashboard.png" alt="Dashboard: active customers, visits per day over 30 days, busiest hours, share of returning customers"><br><sub><strong>Dashboard.</strong> Visits compared with the previous period, busiest hours, returning customers.</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/editor-stamps.png" alt="Card editor in stamp mode, with a live iPhone preview of a red pizzeria card"><br><sub><strong>Card editor, stamps.</strong> The preview follows every change.</sub></td>
    <td width="50%"><img src="assets/editor-points.png" alt="Card editor in points mode, with a live iPhone preview of a pink beauty salon card"><br><sub><strong>Card editor, points.</strong> The merchant sets the rule; the till applies it.</sub></td>
  </tr>
  <tr>
    <td width="50%" align="center"><img src="assets/dashboard-mobile.png" alt="Dashboard on a phone" width="260"><br><sub><strong>Dashboard on a phone.</strong></sub></td>
    <td width="50%"><img src="assets/pricing.png" alt="Pricing: free up to 50 customers, Pro at 29 euros a month"><br><sub><strong>Pricing.</strong> Free up to 50 customers.</sub></td>
  </tr>
</table>

## Architecture

```mermaid
flowchart LR
  customer(["Customer's phone"])
  merchant(["Merchant"])

  subgraph monorepo["Turborepo monorepo"]
    web["Web app<br/>Next.js, React"]
    api["API<br/>Fastify, TypeScript"]
    passes["Pass generator<br/>TypeScript package"]
    data["Data layer<br/>Prisma"]
  end

  db[("PostgreSQL<br/>Supabase")]
  auth["Supabase Auth"]
  stripe["Stripe"]
  wallets["Apple Wallet<br/>Google Wallet"]

  merchant --> web
  customer --> web
  web --> api
  web --> auth
  api --> auth
  api --> data --> db
  api --> passes --> wallets
  api --> stripe
  wallets -- "card updates" --> customer
```

The browser never reads the database: every piece of data goes through the API, which decides who may see what. The reasoning behind the main choices is in [docs/architecture.md](docs/architecture.md).

## Engineering highlights

- **Apple Wallet without a pass library.** The usual library kept pulling in dependencies with open security advisories. I replaced it with a small in-house package covering generation and updates, and checked its output against an independent reference tool.
- **Two wallets, one source of truth.** Apple and Google update a card in very different ways, and one of them drops whatever an update leaves out. The database holds the full state of every card, and each pass is rebuilt from it.
- **Stamps and points in one model.** Both are a balance, a rule and reward thresholds. "One pizza, one stamp" and "€1, 10 points" go through the same path, and the poster, the till and the card all follow the same rule.
- **A till made for a queue.** Scan or type a short code, enter the amount, done. The same points can never pay for two rewards, even when two devices confirm at the same moment.
- **Merchants isolated from each other, customers from merchants.** Each request is limited to the shop that makes it. A merchant's screens never show a customer's email or date of birth, and marketing messages need separate consent.
- **Tests that have to fail first.** About 1,400 automated tests, plus end-to-end journeys on Chromium and WebKit. When a test guards a fix, I remove the fix to check that the test fails. No test can reach a live service.

## Tech stack

| Layer | Tools |
|---|---|
| Web | Next.js 16, React 19, Tailwind CSS 4, Framer Motion |
| API | Fastify 5, TypeScript, Zod |
| Data | PostgreSQL, Prisma, Supabase |
| Wallets | Apple Wallet passes, Google Wallet API |
| Payments and email | Stripe, Resend |
| Quality | Vitest, Testing Library, Playwright, GitHub Actions |
| Hosting | Vercel, Railway |
| Monorepo | Turborepo, npm workspaces |

## Status and roadmap

Tampyo is in pre-launch. The website is online; sign-up is not open yet.

- **Built:** merchant dashboard and statistics, card editor, till, customer sign-up, counter poster, announcements and birthday messages, subscriptions.
- **Before launch:** validating Apple Wallet on real devices with an Apple developer account, getting Google's approval to publish passes, switching payments to live mode.
- **Next:** a page per customer, and automatic messages such as "one stamp to go".

## About

I designed, built and deployed Tampyo alone: product, design, front end, back end and infrastructure. More on [my GitHub profile](https://github.com/ethanbdrd) and at [tampyo.fr](https://tampyo.fr).

## Contact

- **You run a shop:** everything is explained at [tampyo.fr](https://tampyo.fr) (in French).
- **Anything else:** [ethan.baudrand@proton.me](mailto:ethan.baudrand@proton.me)

---

<sub>© 2026 Ethan Baudrand. All rights reserved. See [LICENSE](LICENSE). Apple Wallet is a trademark of Apple Inc. Google Wallet is a trademark of Google LLC. Tampyo is not affiliated with either company.</sub>
