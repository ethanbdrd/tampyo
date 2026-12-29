# Architecture

This page explains what Tampyo is made of and why. It stays at the level of problems and decisions on purpose: the source code is proprietary, and implementation details are not documented here.

## The parts

| Part | Role |
|---|---|
| Web app | Public site, merchant dashboard, till, customer pages |
| API | Every business rule, every access check, every read and write |
| Pass generator | Builds and updates the cards shown by Apple Wallet and Google Wallet |
| Data layer | Schema, migrations and types shared by the API and the pass generator |

They live in one Turborepo monorepo. One person maintains the whole product, so a change that touches the schema, the API and a screen should be one commit, checked by one pipeline.

## Decisions

### All data goes through the API

Supabase makes it easy to query the database from the browser. Tampyo does not do it. Access rules live in a single place, in TypeScript, where they can be read and tested like any other code. The cost is a little more code for simple reads.

### The database is the only source of truth for a card

A loyalty card exists in three places: the database, Apple Wallet and Google Wallet. The two wallets have different update models and neither can be trusted to remember everything. The full state of a card is therefore kept in the database, and passes are rebuilt from it. A missed update is corrected by the next one.

### Loyalty rules are data

A merchant can count purchases or euros, and choose what each is worth. The rule is stored with the shop, and the till, the poster and the customer page all read it. Switching from stamps to points is a setting, not a different product.

### Constants duplicated in the front end, guarded by tests

The web app does not import the server packages, which carry the database client. The few values both sides need, such as prices and thresholds, exist twice. Tests compare the two copies and fail when they diverge.

### Privacy as a product rule

- A merchant sees first and last names on screen, not emails or birth dates.
- Joining a loyalty programme and agreeing to receive announcements are two separate choices. The second is off by default.
- Cards left inactive for three years are deleted, after a notice by email.
- A merchant who closes their account has thirty days to change their mind, after which its customer data is deleted.

### Slow work never blocks the till

Crediting a purchase must feel instant with a queue at the counter. Wallet updates and emails run after the answer has been sent. If a wallet provider is slow, the till does not notice.

## Quality

- About 1,400 automated tests as of December 2026: business rules, API, React components.
- End-to-end journeys on Chromium and WebKit, from shop sign-up to the reward given at the till.
- Tests run on a disposable database and cannot reach live services.
- A test written for a fix is checked by removing the fix and watching the test fail.
- Every push goes through type checking, tests, a production build and a dependency audit.

[Back to the README](../README.md)
