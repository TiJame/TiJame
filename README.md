# Jaime Oliveira

**Industrial Engineer & AI-Native Product Builder** · Lean Six Sigma Black Belt · Juiz de Fora, Brazil

I lead industrial engineering and digital transformation projects end to end: opportunity analysis, as-is, to-be, process improvement, then digitalization with user interfaces, structured databases, RPA and automation.

To keep up with how AI is changing internal development, I keep a hands-on lab: I design, build and run complete software products, with AI coding agents (Claude Code) writing the code under my specs, architecture decisions and reviews. I act as the product's own tester: every feature goes through hands-on usability and functional testing before it ships.

> Source code is private. Below is what each product does and how it is built.

---

## Products

### 🔎 Boofoll — AI job-search platform
[boofoll.com](https://boofoll.com) · [Google Play](https://play.google.com/store/apps/details?id=com.boofoll.app)

Daily collection of job listings, CV-to-job matching with vector embeddings, AI-tailored CVs (incl. German Lebenslauf) and cover letters, application kanban and subscriptions. Web, Android app and admin portal.

`Next.js` `Expo / React Native` `PostgreSQL` `Drizzle` `Claude API` `Voyage AI` `Playwright` `Turborepo`

### 🚗 Zelauto — vehicle care & fleet maintenance
[zelauto.com.br](https://zelauto.com.br) · [Google Play](https://play.google.com/store/apps/details?id=com.zelauto.app)

Customer app, field-staff app with GPS tracking and an operations portal: service-order kanban, quoting, scheduling, digital checklists with photos and PDF reports, chat, push notifications, a 24/7 AI assistant and Stripe payments.

`NestJS` `Prisma` `PostgreSQL` `Next.js` `Expo / React Native` `Clerk` `Stripe` `Claude API` `Cloudflare R2`

### 🏠 DevolveCerto — rental property return management
[devolvecerto.com.br](https://devolvecerto.com.br)

Online quote requests and order tracking, internal ERP (budgets, scheduling, teams, finance), PWA for field technicians, partner portal and a WhatsApp bot with AI triage.

`Next.js` `Prisma` `PostgreSQL` `Auth.js` `Node.js` `Claude API`

### 🌐 tobePro — websites, digital menus & chatbots for small businesses
[tobepro.com.br](https://tobepro.com.br)

Websites delivered in 24 hours, a multi-tenant digital menu SaaS for restaurants and WhatsApp service bots.

`Next.js` `PostgreSQL` `Cloudflare`

### 💰 OpenA — personal finance with an AI mentor *(in development)*

Open Finance Brasil integration and AI behavioral coaching, designed with regulatory guardrails.

`Expo` `Next.js` `PostgreSQL` `Drizzle` `Claude API`

---

## How I build

```mermaid
flowchart LR
    A[Discovery with real users] --> B[Lean process mapping]
    B --> C[Spec & sprint plan]
    C --> D[Monorepo architecture]
    D --> E[Incremental delivery]
    E --> T[Hands-on testing<br/>usability · functional · edge cases]
    T -- finds issues --> E
    T -- explores a better way --> C
    T --> F[Production<br/>automated deploys, monitoring, backups]
```

### Testing is part of the design, not the end of it

- **Usability testing:** I use every screen on real devices (Android emulator and phones, desktop and mobile web) the way a customer or field technician would, and redesign what feels slow or confusing.
- **Functional testing:** each flow is tested end to end against acceptance criteria, including permissions, payments, notifications and error paths.
- **Exploratory testing:** I try alternative ways to solve the same problem before settling on one, and keep the lessons in each project's documentation.
- **Production feedback loop:** errors from apps and portals are captured in an internal error page, triaged and fixed in the next release.

## Background

Mercedes-Benz (assembly, industrial engineering, paint shop, strategic sourcing, powertrain R&D) · MRS Logística (industrial engineering & digital transformation) · Projects in Brazil, Germany, France, Hungary, China, India and Mexico.

## Contact

[LinkedIn](https://www.linkedin.com/in/jaime-dias-oliveira)
