<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,100:1e3a8a&height=180&section=header&text=Marwan%20Fahmy&fontColor=ffffff&fontSize=46&fontAlignY=36&desc=Software%20Engineer%20%7C%20Backend%20and%20Multi-Tenant%20SaaS&descSize=17&descAlignY=58" alt="Marwan Fahmy" width="100%"/>

<a href="https://www.linkedin.com/in/marwan-fahmy-085093238/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
<a href="mailto:marwanmohamedfahmy1@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>

</div>

---

### About

<img align="right" width="300" src="assets/portrait.svg" alt="Marwan Fahmy, portrait drawn with code"/>

I'm a **software engineer** who turns business requirements into **production SaaS**. I've built ERP/POS, learning-management, e-commerce and website-as-a-service platforms, and the systems that onboard, bill and manage their customers.

I own the work end to end: data model, API design, permissions, background jobs, deployment, and the documentation other teams build on.

- **Multi-tenant architecture**: database-per-tenant isolation, tenants resolved from subdomains, and control planes that create a new customer in one API call
- **Large systems that stay organised**: Systego's backend has **568 endpoints**, **98 data models** and an **80-module permission system**
- **Reliability**: queues with retries, signed webhooks, offline sync for point-of-sale devices, and config that's checked before the app starts
- **Operations**: runs the software for **40–50 educational institutions**, and automates the workflows they depend on

<br clear="right"/>

---

### How I build

| Principle | Where it shows |
|---|---|
| **Choose the tenancy model on purpose.** Use a separate database when customers' data must never mix; it's simpler to secure and to back up per customer. | [Sportigo](https://github.com/Maro7772/Sportigo): one database per club, resolved from the subdomain |
| **Keep slow or unreliable work off the request path.** Put it on a queue and retry it with back-off, so users never wait on it. | [Math House](https://github.com/Maro7772/mathHouse_back): AI question generation on BullMQ · [PINGUP](https://github.com/Maro7772/PINGUP): event-driven jobs |
| **Treat permissions as data, not code.** New roles shouldn't need a deploy. | [Systego](https://github.com/Maro7772/systego-back): 80 modules × 5 actions, configurable per role |
| **Fail fast on bad configuration.** The app refuses to start with a missing secret instead of failing at 2 a.m. | [Northwind Store](https://github.com/Maro7772/Northwind-Store): environment validated with Zod at boot |
| **Agree on the contract before building the UI.** Publish an OpenAPI spec and a frontend guide with every API. | [Wegz](https://github.com/Maro7772/wegz-super-backend) and [Sportigo](https://github.com/Maro7772/Sportigo): OpenAPI specs + per-screen guides |
| **Document for the next engineer.** If only I understand it, it isn't finished. | [Systego](https://github.com/Maro7772/systego-back): architecture guide, full endpoint reference, schema reference |

---

### Featured work

<table>
<tr>
<td width="50%" valign="top">

#### [Systego](https://github.com/Maro7772/systego-back): ERP + POS + E-commerce
**Problem:** retailers need stock, sales and online orders in one system, and cashiers must keep selling when the internet drops.
<br/>**Built:** a multi-tenant, multi-warehouse ERP with **offline POS sync**, installments, webhooks and payment gateways.
<br/>`568 endpoints` · `98 models` · `80-module RBAC`
<br/><sub>TypeScript · Express 5 · MongoDB · Socket.IO · Firebase</sub>

</td>
<td width="50%" valign="top">

#### [Sportigo](https://github.com/Maro7772/Sportigo): Multi-Tenant Scouting Platform
**Problem:** competing clubs share one platform but must never see each other's data.
<br/>**Built:** **a database per club**, chosen from the subdomain (`club.domain.com`), with per-club roles (`admin` / `coach` / `viewer`), a super-admin API, OpenAPI specs and integration tests.
<br/><sub>TypeScript · Express 5 · MongoDB · Zod · mongodb-memory-server</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### [Math House](https://github.com/Maro7772/mathHouse_back): Learning Platform Backend
**Problem:** teachers need large banks of practice questions, and AI generation is slow and sometimes fails.
<br/>**Built:** **AI question generation on a job queue** with retries, **OCR question import**, exams, scheduling, payments and portals for admins, teachers, parents and students.
<br/><sub>TypeScript · Drizzle · MySQL · BullMQ · Redis · OpenTelemetry</sub>

</td>
<td width="50%" valign="top">

#### [Wegz](https://github.com/Maro7772/wegz-super-backend): Website-as-a-Service Control Plane
**Problem:** setting up each new client site by hand doesn't scale.
<br/>**Built:** a control plane that **creates the client's site and database on the server automatically**, plus sales, payments, financial reports, a permission matrix and an audit log.
<br/><sub>TypeScript · Express · MongoDB · Plesk API · OpenAPI</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### [Warattil](https://github.com/Maro7772/quran-platform): Quran Learning Platform
**Problem:** an online Quran school for women needs live classes, attendance tracking and recordings only enrolled students can watch.
<br/>**Built:** a full-stack platform with a teacher dashboard, one-click attendance and a **protected video library**.
<br/><sub>React 19 · TanStack · Zustand · Prisma · PostgreSQL · Cloudinary</sub> · [Live](https://quran-platform-api.vercel.app)

</td>
<td width="50%" valign="top">

#### [Northwind Store](https://github.com/Maro7772/Northwind-Store): E-commerce
**Problem:** a store needs auth, billing and support without building each one from scratch.
<br/>**Built:** Clerk auth and **Polar checkout connected through signed webhooks**, customer/support/admin roles, live support chat, Sentry monitoring and a **multi-stage Docker** build.
<br/><sub>TypeScript · Drizzle · PostgreSQL · Clerk · Polar · Sentry · Docker</sub>

</td>
</tr>
</table>

<details>
<summary><b>More projects</b></summary>
<br/>

| Project | What it is | Stack |
|---|---|---|
| [Quick-AI](https://github.com/Maro7772/Quick-AI) | AI SaaS with free/premium plans: article and image generation, background and object removal, résumé review | React · Express · OpenAI · Clerk · Neon |
| [PINGUP](https://github.com/Maro7772/PINGUP) | Social network with stories, connections, messaging and event-driven background jobs | React · Redux Toolkit · Express · MongoDB · Inngest |
| [Student Complaints API](https://github.com/Maro7772/Back-end-Mega-project-Student-Complaints-) | Secure auth: access + refresh tokens in HttpOnly cookies, password reset by email, rate limiting | TypeScript · Express 5 · MongoDB |
| [SPYLT](https://github.com/Maro7772/Awwwards-SPYLT-GSAP-Animation) | Awwwards-style animated landing page | React · GSAP · Tailwind |

</details>

---

### Tech stack

**Backend:** Node.js, TypeScript, Express, REST + OpenAPI, Socket.IO, BullMQ, JWT/OAuth, Zod
<br/>**Data:** PostgreSQL, MySQL, MongoDB, Redis · Prisma, Drizzle, Mongoose
<br/>**Frontend:** React, Next.js, TanStack Query/Router, Redux Toolkit, Zustand, Tailwind CSS
<br/>**Infrastructure:** Linux, Docker, Nginx, PM2, Plesk, Vercel, Neon, Sentry, OpenTelemetry

<p>
  <img src="https://skillicons.dev/icons?i=ts,nodejs,express,react,nextjs,tailwind,postgres,mysql,mongodb,redis,prisma,docker,nginx,linux,vercel,git&perline=8" alt="Tech stack"/>
</p>

---

<div align="center">

**Open to software engineering roles and freelance SaaS work.**
<br/>[LinkedIn](https://www.linkedin.com/in/marwan-fahmy-085093238/) · [Email](mailto:marwanmohamedfahmy1@gmail.com)

</div>
