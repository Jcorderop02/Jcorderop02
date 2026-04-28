<h1 align="center">Juan Cordero</h1>
<p align="center">
  <b>Full-Stack Engineer · Next.js · React Native · AI</b><br/>
  Building production SaaS from Madrid, Spain
</p>

<p align="center">
  <a href="mailto:jcorderop@hotmail.es">
    <img src="https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white" alt="Email"/>
  </a>
  <a href="https://www.linkedin.com/in/juancorderopascual/">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <img src="https://img.shields.io/badge/Open_to_opportunities-2EA44F?style=flat-square&logo=github&logoColor=white" alt="Open to opportunities"/>
</p>

---

### About me

I have spent the last couple of years building SaaS products end to end — database, backend, web, mobile, deployment. Most of them are multi-tenant with payments and real-time features, so a lot of my time goes into Stripe webhooks, migrations, role-based permissions and the kind of stuff that decides whether a product actually holds up in production. Most of them do, with paying customers using them today.

Right now most of my curiosity goes into applied AI, mostly vision-language models and voice agents. Looking for a team where what gets shipped reaches real users and where people actually care about quality.

I got into programming through gaming. I have been coding Java for Minecraft servers since I was fifteen — SurvivalCore (the gameplay core), VelocityCore (the network layer on top of the proxy), VP-API (the internal API shared across every plugin), VP-Sentinel (anti-cheat), VP-DupeGuard (anti-dupe), VP-Staff (moderation tooling). That is where I first learned to build and maintain real software, before this was my job.

---

### What I build

- **AI-powered WordPress editor** — a SaaS where users edit their WordPress sites by chatting with an AI agent. It speaks both Elementor and Gutenberg natively, can create, duplicate and reorganise pages, edit posts/CPTs/WooCommerce/menus, manage SEO meta (Yoast and Rank Math) and the Media Library. The agent runs on the Vercel AI SDK with multi-provider routing across Claude, GPT-5 and Gemini, and exposes around forty tools against a hardened WordPress REST layer. It ships a custom MCP server, an autoparser that learns template patterns from existing pages so the AI can replicate them on new ones, AI image generation with automatic replacement, before/after screenshot diffs for visual verification, a per-page change timeline with grouped undo, and agent evals to catch regressions across Elementor, Gutenberg, FSE and global-style flows.

- **Multi-LLM SEO content SaaS** — generates SEO-optimised articles by routing across OpenAI, GPT-5, Gemini, DeepSeek and OpenRouter, with DALL-E 3 image generation and one-click publishing to WordPress through Rank Math. Multi-tenant with TOTP 2FA, Stripe credit packs, CSV bulk import for batch generation, role-based access and a PWA front-end.

- **3D artist-discovery platform** — an A&R-style platform for emerging artists built around four themed 3D zones with React Three Fiber, Three.js and Drei, animated GLB scenes with Framer Motion, an identity quiz that produces a 12-month strategic plan, and an Express 5 + Better Auth + PostgreSQL/Drizzle backend. pnpm monorepo deployed on Dokploy.

- **Local-discovery web app** — a personal product I am building so that small businesses near me can get visibility online: a directory in the spirit of Yelp or TripAdvisor but focused on proximity economy. Next.js 16 with App Router, TypeScript, Tailwind v4 + shadcn/ui, PostgreSQL with PostGIS for geosearch, Drizzle ORM, Better Auth with organisations, tRPC v11 and TanStack Query, Leaflet/OpenStreetMap for the interactive maps, and ISR-rendered pages for SEO. Live at [localizate.online](https://localizate.online).

- **Time-tracking SaaS with a voice assistant** — built around Spain's mandatory workforce time-tracking law (RD-ley 8/2019): clock-in/out with optional geolocation, absences, configurable schedules, role hierarchy (employee, manager, admin, superadmin), correction-request workflows, four-year legal retention and AES-256-GCM encryption of sensitive data. Turborepo monorepo with a NestJS + Prisma + PostgreSQL API, a Next.js 15 + Better Auth web app and an Expo mobile app. A separate FastAPI microservice plugs into Siri Shortcuts and uses OpenAI function calling so employees can clock in or check their hours by voice.

- **Multi-tenant SaaS for hospitality** — table management, reservations, dynamic floor plans, push notifications and a customer-facing iframe widget. Stripe subscriptions with feature gating per plan, dual auth for staff (web + Expo mobile) and customer accounts, and an admin panel that handles billing, dunning and access blocking when a subscription lapses.

- **Custom Odoo modules** — production modules for Odoo 18 (with structured migrations from earlier versions) covering specialised inventory and sales flows for mobile-device retail: brand, model and range catalogue, capacity/colour/condition matrices, automatic product naming with duplicate prevention, integration with the standard purchase, sale and stock pipeline, plus its own migration scripts and test suite.

- **Real-estate, rental and B2B platforms** — listing portals, lead pipelines, a real-estate marketplace, lightweight CRMs, quoting engines, talent hubs, ZPL label generators and customer-portal automations integrated with email and document workflows.

- **Computer vision with vision-language models** — an anomaly-detection pipeline over video using Qwen2.5-VL on Ollama. Sampled frame-by-frame analysis, severity classification, JSON exports and a Streamlit UI so non-technical operators can run jobs and review results.

---

### Tech stack

**Frontend**
![Next.js](https://img.shields.io/badge/Next.js_16-000?style=flat-square&logo=nextdotjs)
![React](https://img.shields.io/badge/React_19-149ECA?style=flat-square&logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind_v4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![React Hook Form](https://img.shields.io/badge/React_Hook_Form-EC5990?style=flat-square&logo=reacthookform&logoColor=white)
![shadcn/ui](https://img.shields.io/badge/shadcn%2Fui-000?style=flat-square&logo=shadcnui&logoColor=white)
![TanStack Query](https://img.shields.io/badge/TanStack_Query-FF4154?style=flat-square&logo=reactquery&logoColor=white)
![Zod](https://img.shields.io/badge/Zod-3E67B1?style=flat-square&logo=zod&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000?style=flat-square&logo=threedotjs&logoColor=white)
![React Three Fiber](https://img.shields.io/badge/React_Three_Fiber-000?style=flat-square&logo=react&logoColor=white)

**Backend / Data**
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Odoo](https://img.shields.io/badge/Odoo_18-714B67?style=flat-square&logo=odoo&logoColor=white)
![Express](https://img.shields.io/badge/Express-000?style=flat-square&logo=express)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)
![Drizzle](https://img.shields.io/badge/Drizzle_ORM-C5F74F?style=flat-square&logo=drizzle&logoColor=000)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![BullMQ](https://img.shields.io/badge/BullMQ-FF4438?style=flat-square)
![Better Auth](https://img.shields.io/badge/Better_Auth-000?style=flat-square)
![NextAuth](https://img.shields.io/badge/NextAuth-000?style=flat-square&logo=nextdotjs)
![Stripe](https://img.shields.io/badge/Stripe-635BFF?style=flat-square&logo=stripe&logoColor=white)

**Mobile**
![Expo](https://img.shields.io/badge/Expo-000020?style=flat-square&logo=expo)
![React Native](https://img.shields.io/badge/React_Native-149ECA?style=flat-square&logo=react&logoColor=white)
![Swift](https://img.shields.io/badge/Swift-F05138?style=flat-square&logo=swift&logoColor=white)

**AI / Python**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Vercel AI SDK](https://img.shields.io/badge/Vercel_AI_SDK-000?style=flat-square&logo=vercel&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-6A1B9A?style=flat-square)
![Ollama](https://img.shields.io/badge/Ollama-000?style=flat-square&logo=ollama&logoColor=white)
![llama.cpp](https://img.shields.io/badge/llama.cpp-000?style=flat-square)
![GPT-OSS 120B](https://img.shields.io/badge/GPT--OSS_120B-412991?style=flat-square)
![Qwen2.5-VL](https://img.shields.io/badge/Qwen2.5--VL-6A1B9A?style=flat-square)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![PySide6](https://img.shields.io/badge/PySide6-41CD52?style=flat-square&logo=qt&logoColor=white)
![Langfuse](https://img.shields.io/badge/Langfuse-1B1B1B?style=flat-square)

**DevOps & Observability**
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Turborepo](https://img.shields.io/badge/Turborepo-EF4444?style=flat-square&logo=turborepo&logoColor=white)
![Gitea](https://img.shields.io/badge/Gitea-609926?style=flat-square&logo=gitea&logoColor=white)
![Gitea Actions](https://img.shields.io/badge/Gitea_Actions-609926?style=flat-square&logo=gitea&logoColor=white)
![Dokploy](https://img.shields.io/badge/Dokploy-0F1117?style=flat-square)
![GlitchTip](https://img.shields.io/badge/GlitchTip-7C3AED?style=flat-square)
![Sentry](https://img.shields.io/badge/Sentry-362D59?style=flat-square&logo=sentry&logoColor=white)

---

### How I work

I am opinionated about a few things: one implementation per feature, errors that surface instead of getting swallowed, and the unglamorous parts — auth, billing, webhooks, migrations — deserving as much care as the visible features. I work in English and Spanish.

---

### GitHub stats

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=Jcorderop02&show_icons=true&theme=tokyonight&hide_border=true&include_all_commits=true" alt="stats" height="165"/>
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Jcorderop02&layout=compact&theme=tokyonight&hide_border=true&langs_count=8" alt="top langs" height="165"/>
</p>

<p align="center">
  <i>Most of what I build is private client work. I want to give more back to the open-source community over time, sharing the things I learn that I think can actually help others.</i>
</p>

<p align="center">
  <sub><a href="README.es.md">Versión en español</a></sub>
</p>
