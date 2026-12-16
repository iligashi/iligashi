<h1 align="center">Ilaz Gashi</h1>

<p align="center">
  <b>Full-Stack Software Engineer</b> &nbsp;·&nbsp; Founder of <a href="https://nexoraagency.llc/">Nexora Agency</a> &nbsp;·&nbsp; Prishtina, Kosovo
</p>

<p align="center">
  <a href="https://ilazgashi.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-ilazgashi-111827?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio"></a>
  <a href="https://linkedin.com/in/ilaz-gashi-a2b868259/"><img src="https://img.shields.io/badge/LinkedIn-Ilaz_Gashi-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
 
</p>

---

I design, build and operate production web platforms end to end: data model, API, security, interface, CI/CD and deployment. Through Nexora Agency I deliver software for real businesses in Kosovo, including e-commerce, rentals, hospitality, healthcare and event venues, and I own each system after launch.

**How I work**

- **Correctness at the data layer.** Prices are recomputed on the server, stock and bookings change inside transactions, and overlapping reservations are rejected by the database, not just the UI.
- **Security by default.** Postgres row-level security, role-based access, httpOnly sessions with rotating refresh tokens, CSRF protection and TOTP 2FA for staff.
- **Tested and automated.** Unit, integration and end-to-end tests (Vitest, Jest, xUnit, Playwright, Testcontainers) run in GitHub Actions on every push.
- **Change without downtime.** Legacy systems are migrated incrementally behind parity tests rather than rewritten in one release.

**Currently:** building MultiRent, a multi-company car rental platform on Next.js and ASP.NET Core (.NET 10), after moving its backend from Express to .NET with no downtime. Open to mid-level full-stack roles and selected freelance work.

## Delivery workflow

```mermaid
flowchart LR
    A[Discovery<br/>requirements and scope] --> B[Architecture<br/>data model, API contract, ADRs]
    B --> C[Build<br/>typed frontend and backend]
    C --> D[Verify<br/>unit, integration, E2E tests]
    D --> E[CI pipeline<br/>lint, type-check, test, build]
    E -->|pass| F[Deploy<br/>Vercel, Docker, Railway]
    E -->|fail| C
    F --> G[Operate<br/>monitoring, Dependabot, iteration]
    G -->|feedback| A
```

## Technology

<p>
  <img src="https://skillicons.dev/icons?i=ts,js,nextjs,react,tailwind&theme=dark" alt="Frontend" height="44"><br/>
  <img src="https://skillicons.dev/icons?i=nodejs,express,cs,dotnet,laravel,php,python&theme=dark" alt="Backend" height="44"><br/>
  <img src="https://skillicons.dev/icons?i=postgres,mysql,mongodb,supabase,redis&theme=dark" alt="Data" height="44"><br/>
  <img src="https://skillicons.dev/icons?i=docker,githubactions,vercel,jest,vitest&theme=dark" alt="Infrastructure and testing" height="44">
</p>

| Area | Tools |
|---|---|
| Frontend | TypeScript, Next.js (App Router), React 19, Tailwind CSS, Framer Motion |
| Backend | Node.js, Express, ASP.NET Core (.NET 10), Dapper, Laravel, Socket.IO |
| Data | PostgreSQL / Supabase (RLS), MySQL, MongoDB, Redis |
| Mobile | React Native, Expo |
| Quality | Vitest, Jest, xUnit, Playwright, Testcontainers |
| Delivery | GitHub Actions, Docker, Vercel, Railway, Render |

## Featured work

### MultiRent

<p>
  <a href="https://github.com/iligashi/multirent/releases/download/walkthrough-video/MultiRent-highlights-1080p.mp4"><img src="https://img.shields.io/badge/Watch-3--minute_highlights-2563EB?style=flat-square&logo=youtube&logoColor=white" alt="Watch the 3-minute highlights"></a>
  <a href="https://github.com/iligashi/multirent/releases/download/walkthrough-video/MultiRent-walkthrough-4K.mp4"><img src="https://img.shields.io/badge/Full_walkthrough-15_min_4K-111827?style=flat-square&logo=youtube&logoColor=white" alt="Full 15-minute walkthrough in 4K"></a>
  <a href="https://github.com/iligashi/multirent"><img src="https://img.shields.io/badge/Source-multirent_(Next.js)-181717?style=flat-square&logo=github&logoColor=white" alt="Web app source"></a>
  <a href="https://github.com/iligashi/multirent-api"><img src="https://img.shields.io/badge/Source-multirent--api_(.NET)-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt=".NET API source"></a>
</p>

<a href="https://github.com/iligashi/multirent/releases/download/walkthrough-video/MultiRent-highlights-1080p.mp4"><img src="./assets/multirent-highlights.jpg" alt="Watch the MultiRent 3-minute highlights" width="100%"></a>

Multi-company car rental platform (SaaS). Every rental company gets its own branded website where customers book, and a back office where 14 staff roles run bookings, the fleet, drivers' documents, pricing, money and the team. The platform team creates companies, bills them by subscription and gives support through audited, time-limited sessions.

- **Company data kept apart** in one shared MySQL schema, with the company resolved on the server, never taken from the client.
- **No double bookings:** a per-car lock and overlap check in one transaction, retry-safe booking requests, expiring holds and turnaround time.
- **Permissions on every route**, branch-scoped teams, staff two-factor sign-in, and a fresh sign-in for sensitive actions.
- **Private driver documents:** scans re-encoded, stored in a private bucket, audited on every read and deleted 90 days after the rental.
- **Express to .NET with no downtime:** the API was moved route by route behind parity tests that compared both backends' responses, then Express was retired.
- **Over 20 architecture decision records**, unit and Testcontainers integration tests, and Playwright browser tests in CI.

```mermaid
flowchart LR
    C[Customers] --> S[Company websites<br/>Next.js 16]
    T[Company staff<br/>14 roles] --> A[Back office<br/>Next.js 16]
    P[Platform team] --> PA[Platform admin<br/>2FA, audit log]
    S --> API[ASP.NET Core API<br/>.NET 10, Dapper]
    A --> API
    PA --> API
    API --> M[(MySQL<br/>shared schema)]
    API --> B[(S3 storage<br/>public images, private scans)]
```

`Next.js 16` `React 19` `TypeScript` `ASP.NET Core` `.NET 10` `Dapper` `MySQL` `Docker` `Playwright` `xUnit` `Testcontainers` `GitHub Actions`

### DiasporaConnect

<p>
  <a href="https://disaspora-connect.vercel.app"><img src="https://img.shields.io/badge/Live_pilot-disaspora--connect.vercel.app-111827?style=flat-square&logo=vercel&logoColor=white" alt="Live pilot"></a>
  <a href="https://github.com/iligashi/albanian-diaspora-app-ka"><img src="https://img.shields.io/badge/Source-albanian--diaspora--app--ka-181717?style=flat-square&logo=github&logoColor=white" alt="Source"></a>
  <a href="https://github.com/iligashi/albanian-diaspora-app-ka/actions/workflows/ci.yml"><img src="https://github.com/iligashi/albanian-diaspora-app-ka/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
</p>

<a href="https://disaspora-connect.vercel.app"><img src="./assets/diasporaconnect-home.png" alt="DiasporaConnect" width="100%"></a>

<table>
  <tr>
    <td width="33%"><img src="./assets/diasporaconnect-family.png" alt="Family dashboard"><br/><sub><b>Family dashboard:</b> orders, occasions and spend</sub></td>
    <td width="33%"><img src="./assets/diasporaconnect-order.png" alt="Gift order"><br/><sub><b>Gift order:</b> live progress and the full timeline</sub></td>
    <td width="33%"><img src="./assets/diasporaconnect-metrics.png" alt="Operations metrics"><br/><sub><b>Operations:</b> business metrics by Kosovo day</sub></td>
  </tr>
</table>

Three-sided marketplace for the Kosovo diaspora. Families abroad send gifts from local shops (the live pilot), pay household bills and book home services for relatives back home, share the cost in a family wallet and get photo proof of every order. Shops run their orders from a vendor workspace; operations has a back office with metrics, refunds and an audit log. Built to the standard of a system that moves other people's money.

**What's built**

- **Orders as state machines.** One definition of who may move an order where, and whether that refunds; the UI draws its buttons from it. Every (from, to, actor) combination is tested, and each change is an atomic compare-and-set, so two people acting at once can't both win and a refund can't happen twice.
- **Payments that survive crashes.** Every charge is recorded with its own idempotency key before the provider is called, then written to a ledger; checkout is idempotent end to end. Signed provider webhooks land in an inbox, are processed once under a lease, retried with backoff and dead-lettered to support.
- **Money that always adds up.** Integer minor units through a currency-checked `Money` type, prices recomputed on the server, the fee rule snapshotted on each order, and family wallets on a numbered, append-only ledger that can't be overdrawn by siblings paying at the same moment. A scheduled job reconciles every balance.
- **Admin security.** Revocable server-side sessions, mandatory TOTP two-step sign-in with a fresh code for every change, and a hash-chained, append-only audit log written *before* each change runs and checked by the scheduled job.
- **Operable from day one.** Structured, scrubbed JSON logs with a reference people can quote to support, health checks for the site and the scheduled job, missed-deadline alerts, a post-deploy smoke check, backup and restore tooling, and a business metrics dashboard.
- **About 330 integration tests** against a real MongoDB, covering concurrent writers, interrupted payments, overlapping job runs and a permission matrix of every action against every role, in GitHub Actions. New tests are checked by deliberately breaking the code they guard.

**Engineering decisions**

| Decision | Why |
|---|---|
| **Modular monolith**, not microservices | One team and pilot volumes. Domain logic stays pure (`lib/domain`), services own their data, and modules talk through a **transactional outbox**, so a module can be split out later without rewriting it. |
| **Transactional outbox** instead of a message broker | Each event is written in the same database update as the change it describes, so neither can exist without the other; a leased worker delivers it at least once to idempotent consumers. |
| **Provider-neutral payments**, chosen after a feasibility study | Stripe can't pay Kosovo merchants, so the design is an adapter plus signed webhooks, with local gateways shortlisted. The test provider is refused in production with no override. |
| **Gift-only pilot behind feature flags** | Bills, bookings, plans and wallets are built and tested but switched off until gift delivery proves out: one slice to operate, not five. |
| **Leases and compare-and-set** over locks | Serverless instances come and go: work is claimed under a renewable lease, and a worker that stops part way has its try counted and retried instead of holding anything forever. |
| **Snapshots on every order** | The recipient, items, prices, shop name and fee rule are frozen when the order is placed, so editing a product or renaming a shop never rewrites history. |

```mermaid
flowchart LR
    F[Families abroad] --> W[Next.js 15<br/>server actions, zod]
    S[Local shops] --> W
    O[Operations<br/>2FA, step-up, audit log] --> W
    W --> D[Domain<br/>state machines, pricing, Money]
    W --> Q[Outbox + scheduled job<br/>retries, reconciliation]
    PP[Payment provider] -->|signed webhooks| W
    D --> M[(MongoDB<br/>ledgers, GridFS)]
    Q --> M
```

`Next.js 15` `React 19` `TypeScript` `MongoDB` `Mongoose` `zod` `node:test` `GitHub Actions` `Vercel`

### oneposters

<p>
  <a href="https://oneposters.vercel.app"><img src="https://img.shields.io/badge/Live-oneposters.vercel.app-111827?style=flat-square&logo=vercel&logoColor=white" alt="Live site"></a>
  <a href="https://github.com/iligashi/oneposters"><img src="https://img.shields.io/badge/Source-oneposters-181717?style=flat-square&logo=github&logoColor=white" alt="Source"></a>
</p>

<a href="https://oneposters.vercel.app"><img src="https://raw.githubusercontent.com/iligashi/oneposters/main/docs/screenshots/home.webp" alt="oneposters" width="100%"></a>

Poster shop with a custom-print studio: customers upload artwork, style it, preview it in a room mockup and order it as a print. Prices are recomputed on the server and each order is written in a single database transaction. The staff admin covers products, orders with CSV export, a studio production queue, discounts and an audit log, protected by Postgres row-level security, staff roles and mandatory TOTP 2FA.

`Next.js 16` `React 19` `TypeScript` `Supabase` `Postgres RLS` `Vercel Blob` `Vitest` `GitHub Actions`

### Flux Dekor

<p>
  <a href="https://flux-dekor.com"><img src="https://img.shields.io/badge/Production-flux--dekor.com-111827?style=flat-square&logo=googlechrome&logoColor=white" alt="Production site"></a>
  <a href="https://github.com/iligashi/flux-dekor"><img src="https://img.shields.io/badge/Source-flux--dekor-181717?style=flat-square&logo=github&logoColor=white" alt="Source"></a>
</p>

Production e-commerce platform for a furniture and home-goods retailer in Kosovo. Storefront and checkout with server-side pricing and atomic stock updates, plus an admin back office with a revenue dashboard. Access control is enforced in the database through Supabase row-level security.

`Next.js 16` `TypeScript` `Supabase` `Postgres RLS` `GitHub Actions`

### RealEstate Marketplace

<p>
  <a href="https://realestate-orpin-eight-16.vercel.app"><img src="https://img.shields.io/badge/Live_demo-realestate-111827?style=flat-square&logo=vercel&logoColor=white" alt="Live demo"></a>
  <a href="https://github.com/iligashi/realestate"><img src="https://img.shields.io/badge/Source-realestate-181717?style=flat-square&logo=github&logoColor=white" alt="Source"></a>
</p>

<a href="https://realestate-orpin-eight-16.vercel.app"><img src="https://raw.githubusercontent.com/iligashi/realestate/main/docs/screenshots/home.png" alt="RealEstate Marketplace" width="100%"></a>

Property marketplace for buyers, sellers, renters, agents and admins: listing search, real-time chat, viewing bookings, wishlists, seller analytics and admin moderation. httpOnly-cookie sessions, CSRF protection, input sanitization and participant-checked real-time rooms, with a Jest suite covering the API and Socket.IO in CI. Deployed across Vercel, Render and MongoDB Atlas.

`React` `Vite` `Tailwind` `Express` `MongoDB` `Socket.IO` `Jest` `Docker` `GitHub Actions`

## Other projects

| Project | Summary | Stack |
|---|---|---|
| [Services Marketplace](https://github.com/iligashi/Services-Marketplace) | Local services marketplace with job bidding, Stripe escrow (manual capture, retry-safe release), an admin dashboard and a mobile app | Express, MySQL, Redis, Stripe, React Native / Expo |
| [Task Manager](https://github.com/iligashi/Task-Manager) | Collaborative task manager with teams, Kanban boards, comments, attachments and role-based permissions | Next.js 16, MongoDB, Vercel Blob |
| [Programuesi i Veturave](https://github.com/iligashi/programuesi-i-veturave) · [live](https://programuesiiveturave.netlify.app) | Bilingual site for a car-coding business with type-checked translations, URL-based filters, SEO structured data and accessibility linting | React, TypeScript, Vite, Tailwind |
| [EduCore](https://github.com/iligashi/EduCore) | Learning and document management system with live updates and analytics | React, TypeScript, Express, MySQL, MongoDB |

## Client delivery · Nexora Agency

| Client | Delivered | Stack |
|---|---|---|
| [Nobel Venues](https://github.com/iligashi/Nobel) · [hotelnobel-ks.com](https://hotelnobel-ks.com/) | Bilingual website for a luxury event venue | React, Tailwind, Framer Motion |
| [Edi Kuliqi](https://github.com/iligashi/edi-kuliqi-portfolio) · [live](https://edikuliqi.vercel.app) | Animated portfolio for a graphic designer | Next.js 15, TypeScript, Motion |
| [74 Lounge Bar](https://github.com/iligashi/74-lounge-bar) | Restaurant website and menu-management API | Next.js, Express, MySQL |
| [Poli Klinika Drenas](https://github.com/iligashi/Poliklinika) | Clinic website with services, doctor profiles and appointment requests | React, Tailwind |

---

<p align="center">
  Have a project or a role in mind? Reach me on <a href="https://linkedin.com/in/ilaz-gashi-a2b868259/">LinkedIn</a> or through <a href="https://nexoraagency.llc/">nexoraagency.llc</a>.
</p>
