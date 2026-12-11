<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=200&section=header&text=Md.%20Habibur%20Rahman%20Shohel&fontSize=40&fontColor=fff&fontAlignY=36&desc=Full-stack%20engineer%20building%20AI%20features%20that%20are%20safe%20to%20ship&descAlignY=56&descSize=16" alt="Md. Habibur Rahman Shohel, full-stack engineer" />

<p align="center">
  <a href="https://shohel.bro.bd"><img src="https://img.shields.io/badge/Portfolio-shohel.bro.bd-2340D8?style=for-the-badge" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/MdHRShohel/"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:md.hrshohel@engineer.com"><img src="https://img.shields.io/badge/Email-md.hrshohel%40engineer.com-D14836?style=for-the-badge&logo=maildotru&logoColor=white" alt="Email" /></a>
</p>

**Full-stack engineer (TypeScript and Python) building AI features that are safe to ship.** Dhaka, Bangladesh (GMT+6).

I'm a Software Engineer at [Serviq](https://github.com/Serviq-Limited), where I build and run **[Paylio](https://mypaylio.com)**, a multi-tenant HR and payroll SaaS for Bangladesh. It has been in production since September 2026, with Serviq and 5+ client companies running payroll on it. Its AI assistant works through the product's own tools: it proposes a change, a person confirms it, and permissions are checked again before anything runs.

Over 40 delivered projects since 2022, at Serviq, at Core Devs and for freelance clients. Open to remote full-time and contract opportunities.

## Selected work

| Project | What it is | Proof |
|---|---|---|
| [**Paylio**](https://shohel.bro.bd/projects/paylio-hr) | HR and payroll SaaS: FastAPI, Next.js, PostgreSQL, Redis | 5,000+ backend tests; p95 at 50 users cut from 1.9 s to 207 ms |
| [**SAAFRIX**](https://shohel.bro.bd/projects/saafrix-travel-visa-platform) | Travel and visa platform, built alone with a team of AI coding agents | 214 merged PRs; 849 unit and 379 end-to-end tests |
| [**Hotel D'more**](https://shohel.bro.bd/projects/hotel-dmore) | Took over a live seven-hotel booking platform | A ten-app deploy where checksums show not one booking or payment changed |
| [**DailyTaka**](https://shohel.bro.bd/projects/dailytaka) | My own household money app, installable on any phone | Live since November 2026; nearly 800 tests against real PostgreSQL |
| [**Airport sites**](https://shohel.bro.bd/projects/airport-transfer-multisite) | Fifteen airport-taxi brands on one Laravel app (on staging) | 2,805 tests; duplicate content between brands cut from 100% to 0–3% |
| [**BD Bank Routing**](https://shohel.bro.bd/projects/bd-bank-routing) | Open dataset and validator for Bangladeshi bank routing numbers | 11,426 branches from 63 banks, on PyPI and npm |
| [**Serviq Mail**](https://shohel.bro.bd/projects/serviq-mail-platform) | Self-hosted company email for about 150 staff | Built in a day; SPF, DKIM and DMARC passing; backups restored to prove them |
| [**TrueTerra AI chatbot**](https://shohel.bro.bd/projects/trueterra-oils-ai-chatbot) | Product assistant answering from the brand's own data | Live; answers from 2,446 articles and the catalogue in compliant wording |
| [**Trading bot dashboards**](https://shohel.bro.bd/projects/trading-bot-dashboards) | Operator panels for three crypto trading bots | Three dashboards on one React stack; one live as ALGO SAND |

Each has a full write-up on [shohel.bro.bd](https://shohel.bro.bd): the problem, what I built, and what it still doesn't do.

## Open source

**[bd-bank-routing](https://github.com/MdHRShohel/bd-bank-routing)**: Bangladeshi bank, branch and BEFTN routing numbers with a validator for Python and JavaScript. Every row traces to its source. Data under CC0, code under MIT.

```bash
pip install bd-bank-routing
npm install bd-bank-routing
```

**[bd-bank-routing-mcp](https://github.com/MdHRShohel/bd-bank-routing-mcp)**: an MCP server that lets an AI assistant check, explain and find routing numbers, with an eval suite of 32 English and Banglish questions. Across Claude Opus, Sonnet and Haiku the model called the right tool every time and never stated a routing number no tool returned. On npm and in the official MCP Registry.

**[react-bd-routing](https://github.com/MdHRShohel/react-bd-routing)**: a React input for routing numbers. It names the bank, branch and district as you type, and catches a stored bank name that doesn't match the number. The dataset loads only on first use, so it adds 2.1 KB to your app. Accessible, tested on React 18 and 19.

```bash
npm install react-bd-routing
```

<details>
<summary><b>All 41 delivered projects</b> (role on each)</summary>

| Project | What it is | For | My role | Year |
|---|---|---|---|---|
| [Paylio](https://shohel.bro.bd/projects/paylio-hr) | Multi-tenant HR and payroll SaaS for Bangladesh | Serviq (employer) | Founding engineer | 2026 |
| Paylio PayGate | Payment-receiving service for Paylio over PayStation | Serviq (employer) | Sole engineer | 2026 |
| [Serviq Mail](https://shohel.bro.bd/projects/serviq-mail-platform) | Self-hosted company email for about 150 staff | Serviq (employer) | Lead engineer | 2026 |
| Serviq website | Company website | Serviq (employer) | Sole developer | 2026 |
| [SAAFRIX](https://shohel.bro.bd/projects/saafrix-travel-visa-platform) | Travel and visa platform with an admin-run back office | Freelance clients | Sole engineer | 2026 |
| [Hotel D'more](https://shohel.bro.bd/projects/hotel-dmore) | Direct booking for a seven-hotel chain | Freelance clients | Full-stack developer | 2026 |
| [Airport sites](https://shohel.bro.bd/projects/airport-transfer-multisite) | Fifteen airport-taxi brands on one Laravel app | Freelance clients | Sole engineer | 2026 |
| Airport-taxi booking sites | Fixes and features on a UK operator's live booking sites | Freelance clients | Maintainer | 2026 |
| [Posh Celebration](https://shohel.bro.bd/projects/posh-celebration) | Event-planning marketplace | Freelance clients | Frontend developer | 2025 |
| [Opseek](https://shohel.bro.bd/projects/opseek-agency-website) | Agency website from Figma to Webflow | Freelance clients | Webflow developer | 2026 |
| [SMS Home](https://shohel.bro.bd/projects/sms-home-booking) | Home-services booking site and admin, UAE | Freelance clients | Frontend developer | 2025 |
| UntieAI website | Company website | Freelance clients | Frontend developer | 2024 |
| [DailyTaka](https://shohel.bro.bd/projects/dailytaka) | Shared household money app (PWA) | My own products | Designer and engineer | 2026 |
| [shohel.bro.bd](https://shohel.bro.bd) | This portfolio | My own products | Designer and developer | 2025–2026 |
| [BD Bank Routing MCP](https://shohel.bro.bd/projects/bd-bank-routing-mcp) | MCP server for routing numbers, with an eval for invented numbers | Open source | Creator | 2026 |
| [BD Bank Routing](https://shohel.bro.bd/projects/bd-bank-routing) | Open dataset and validator for Bangladeshi routing numbers | Open source | Creator | 2026 |
| [ZEEOX ERP](https://shohel.bro.bd/projects/zeeox-erp) | Inventory ERP from purchase orders to invoices | Open source | Sole developer | 2026 |
| [Pay360](https://shohel.bro.bd/projects/pay360) | Compact HR and payroll system | Open source | Sole developer | 2026 |
| [Insurance agency CRM](https://shohel.bro.bd/projects/insurance-agency-task-crm-system) | Accounts, policy documents and alerts for an insurance agency | Core Devs (client work) | Full-stack developer | 2024–2025 |
| [Crypto gift card shop](https://shohel.bro.bd/projects/gift-card-shop) | Gift cards paid in USDT on BSC and TRON | Core Devs (client work) | Full-stack developer | 2025 |
| [Meana Raptor](https://shohel.bro.bd/projects/meana-raptor-web3-ecosystem) | Token site, merch store and admin with a Telegram bot | Core Devs (client work) | Full-stack developer | 2023–2025 |
| [Support AI Bot](https://shohel.bro.bd/projects/support-ai-bot) | Telegram support bot answering from company documents | Core Devs (client work) | Full-stack developer | 2025 |
| [TrueTerra AI chatbot](https://shohel.bro.bd/projects/trueterra-oils-ai-chatbot) | Product assistant on 2,446 articles and a catalogue | Core Devs (client work) | Backend developer | 2026 |
| [ETHOS](https://shohel.bro.bd/projects/ethos-defi-protocol) | DeFi app on Base with Uniswap V4 pricing | Core Devs (client work) | Frontend developer | 2025–2026 |
| [BYTE](https://shohel.bro.bd/projects/byte-telegram-social) | Telegram Mini App for crypto communities, and its landing page | Core Devs (client work) | Frontend developer | 2024–2025 |
| [House Finder](https://shohel.bro.bd/projects/house-finder) | UAE property platform front end | Core Devs (client work) | Frontend developer | 2024 |
| [AnalyticsX](https://shohel.bro.bd/projects/analyticsx) | Privacy-friendly analytics front end | Core Devs (client work) | Frontend developer | 2024 |
| [Sauron](https://shohel.bro.bd/projects/sauron-whale-alerts) | Subscriptions site for a whale-alert Telegram bot | Core Devs (client work) | Frontend developer | 2024 |
| [Face attendance HRMS](https://shohel.bro.bd/projects/face-attendance-hrms) | Attendance API and employee app with face check | Core Devs (client work) | Backend and mobile developer | 2025 |
| [Cross Distance](https://shohel.bro.bd/projects/cross-distance-tutoring) | Tutoring marketplace dashboards | Core Devs (client work) | Frontend developer (UI fixes) | 2024 |
| [Kvants mobile app](https://shohel.bro.bd/projects/kvants-mobile-app) | Mobile app for an AI quant-trading platform | Core Devs (client work) | React Native developer | 2025–2026 |
| [Athlify](https://shohel.bro.bd/projects/mobile-apps) | Sports app sign-up, onboarding and notifications | Core Devs (client work) | React Native lead | 2026 |
| [ALGO SAND strategy bot dashboard](https://shohel.bro.bd/projects/trading-bot-dashboards) | Strategy builder and backtests for a trading bot | Core Devs (client work) | Frontend lead | 2026 |
| [EVM arbitrage bot admin](https://shohel.bro.bd/projects/trading-bot-dashboards) | Operator panel for a flash-loan arbitrage bot | Core Devs (client work) | Frontend lead | 2025–2026 |
| [Pump.fun bot dashboard](https://shohel.bro.bd/projects/trading-bot-dashboards) | Operator panel for a Solana trading bot | Core Devs (client work) | Frontend developer | 2026 |
| Clickdown | Team collaboration app | Core Devs (client work) | Frontend contributor | 2023–2024 |
| Core Devs website | Company website | Core Devs (client work) | Contributor | 2023–2025 |
| [PPMIS](https://shohel.bro.bd/projects/mobile-apps) | Survey app for a Bangladesh government project | Urban IT Solution (client apps) | React Native developer | 2024 |
| DSMS | Client app | Urban IT Solution (client apps) | React Native developer | 2024 |
| [EdTech learning app](https://shohel.bro.bd/projects/mobile-apps) | Learning app for students | Urban IT Solution (client apps) | React Native developer | 2023–2024 |
| ESASTHO | Patient modules for an eHealth platform | ESASTHO | Frontend developer (part-time) | 2022–2023 |

</details>

## Experience

- **Serviq BPO Limited**, Software Engineer (Jun 2026 – now): Paylio, Serviq Mail and the company website
- **Freelance** full-stack engineer (2023 – now): booking platforms, a travel platform and business websites
- **Core Devs Ltd**, Junior Developer to Software Developer (Mar 2024 – Jun 2026): client work in fintech, Web3, AI chatbots and mobile
- **Urban IT Solution**, Junior Software Engineer (Oct 2023 – Mar 2024): React Native client apps
- **ESASTHO**, Frontend Developer, part-time (Dec 2022 – Jul 2023)

## Stack

TypeScript, Python, React, Next.js, React Native and Expo, Node.js, NestJS, FastAPI, Laravel, PostgreSQL, MySQL, MongoDB, Redis, Docker, Linux servers, LLM APIs (OpenAI, Gemini, Claude), pytest, Vitest, Playwright.

## Credentials

- B.Sc. in Computer Science and Engineering, Bangladesh University of Business and Technology (2019–2023)
- [Vehicle Routing Problem Solving Using Reinforcement Learning](https://doi.org/10.1109/ICCIT60459.2023.10441644), IEEE ICCIT 2023
- AI Engineering Hackathon 2025, Brain Station 23
- ICPC Asia Dhaka Regional, Online Preliminary, 2022

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=90&section=footer" alt="" />
