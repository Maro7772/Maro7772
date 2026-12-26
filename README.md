<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,100:1e3a8a&height=180&section=header&text=Marwan%20Fahmy&fontColor=ffffff&fontSize=46&fontAlignY=36&desc=Full-Stack%20Engineer%20%E2%80%A2%20Backend%20%26%20Multi-Tenant%20SaaS&descSize=17&descAlignY=58" alt="Marwan Fahmy" width="100%"/>

<a href="https://www.linkedin.com/in/marwan-fahmy-085093238/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
<a href="mailto:marwanmohamedfahmy1@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
<a href="https://systego.net"><img src="https://img.shields.io/badge/Live%20Product-Systego-111827?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Systego"/></a>

</div>

---

### 👋 About

I'm a **full-stack engineer** who builds **production SaaS platforms**: multi-tenant backends, ERP/POS systems, LMS platforms and the admin dashboards around them. I take products from the database schema to deployment on a live server, and I document them well enough for other teams to build on.

- 🏗️ **Designs multi-tenant architectures**: separate databases per tenant, tenants resolved from wildcard subdomains, and super-admin control planes that set up new customers automatically
- ⚙️ **Ships big, well-organised APIs**: Systego's backend has **568 endpoints**, **98 data models** and an **80-module role-based permission system**
- 🔁 **Builds reliable background work**: BullMQ + Redis queues, cron jobs, webhooks, real-time updates with Socket.IO, and offline sync for cashier devices
- 🚀 **Owns deployment end to end**: Linux, Nginx + SSL, PM2, Plesk, Docker, Vercel and Neon
- 🏢 Runs software and operations for **40–50 educational institutions**, and builds the tools that automate their workflows

---

### 🧩 Featured work

<table>
<tr>
<td width="50%" valign="top">

#### 🧾 [Systego](https://github.com/Maro7772/systego-back): ERP + POS + E-commerce
Multi-tenant, multi-warehouse ERP with **offline sync for point-of-sale devices**, installments, webhooks and payment gateways.
`568 endpoints` · `98 models` · `80-module permissions`
<br/>
<sub>TypeScript · Express 5 · MongoDB · Socket.IO · Firebase · node-cron</sub>
<br/>🔗 [systego.net](https://systego.net)

</td>
<td width="50%" valign="top">

#### ⚽ [Sportigo](https://github.com/Maro7772/Sportigo): Multi-Tenant Scouting Platform
Each club is a tenant with **its own database**, chosen from a wildcard subdomain (`club.domain.com`). Includes a super-admin API, per-tenant login tokens with roles (`admin` / `coach` / `viewer`), and OpenAPI specs.
<br/>
<sub>TypeScript · Express 5 · MongoDB · Zod · mongodb-memory-server</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 📐 [Math House](https://github.com/Maro7772/mathHouse_back): LMS Backend
Learning platform for admins, teachers, parents and students. Includes **AI question generation on a BullMQ queue** (with retries and back-off), **OCR question import**, exams, scheduling, payments and fine-grained permissions across 50+ relational tables.
<br/>
<sub>TypeScript · Drizzle ORM · MySQL · BullMQ · Redis · Tesseract.js · OpenTelemetry</sub>

</td>
<td width="50%" valign="top">

#### 🌐 [Wegz](https://github.com/Maro7772/wegz-super-backend): Website-as-a-Service Control Plane
Central super-admin backend that **creates client sites and databases on Plesk automatically**. Also covers sales, payments, financial reports, a permission matrix and an audit log.
<br/>
<sub>TypeScript · Express · MongoDB · Plesk API · OpenAPI · tsup</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 📖 [Warattil](https://github.com/Maro7772/quran-platform): Quran Learning Platform
Full-stack platform with live classes, smart attendance and a **protected video library**.
<br/>
<sub>React 19 · TanStack Router/Query · Zustand · Prisma · PostgreSQL (Neon) · Cloudinary</sub>
<br/>🔗 [Live](https://quran-platform-api.vercel.app)

</td>
<td width="50%" valign="top">

#### 🛒 [Northwind Store](https://github.com/Maro7772/Northwind-Store): E-commerce
Store that takes payments through **Polar checkout**, keeps users in sync with **verified Clerk and Polar webhooks**, and has customer/support/admin roles, Stream Chat support and Sentry monitoring. Built as a **multi-stage Docker** image.
<br/>
<sub>TypeScript · Drizzle · PostgreSQL · Clerk · Polar · Sentry · Docker</sub>

</td>
</tr>
</table>

<details>
<summary><b>More projects</b></summary>
<br/>

| Project | What it is | Stack |
|---|---|---|
| [Quick-AI](https://github.com/Maro7772/Quick-AI) | AI SaaS: article/title generation, image generation, background & object removal, résumé review | React · Express · OpenAI · Clerk · Neon · Cloudinary |
| [PINGUP](https://github.com/Maro7772/PINGUP) | Social network: posts, stories, connections, real-time messaging, background jobs | React · Redux Toolkit · Express · MongoDB · Inngest · ImageKit |
| [Student Complaints API](https://github.com/Maro7772/Back-end-Mega-project-Student-Complaints-) | Secure auth (access + refresh tokens in HttpOnly cookies, password reset by email), rate limiting | TypeScript · Express 5 · MongoDB · Yup |
| [SPYLT, GSAP Animation](https://github.com/Maro7772/Awwwards-SPYLT-GSAP-Animation) | Awwwards-style animated landing page that scrolls through scenes | React · GSAP · Tailwind |
| [EventX](https://github.com/Maro7772/EventX-FrontEnd) | Event management & ticketing | MERN |

</details>

---

### 🛠️ Tech stack

**Backend:** Node.js, Express, TypeScript, REST, OpenAPI, Socket.IO, BullMQ, JWT/OAuth, Zod/Joi
<br/>
**Databases:** PostgreSQL, MySQL, MongoDB, Redis · Prisma, Drizzle, Mongoose
<br/>
**Frontend:** React, Next.js, TanStack Query/Router, Redux Toolkit, Zustand, Tailwind CSS, GSAP
<br/>
**DevOps & Cloud:** Docker, Nginx, Linux, PM2, Plesk, Vercel, Neon, Cloudinary, Sentry, Firebase

<p>
  <img src="https://skillicons.dev/icons?i=ts,nodejs,express,react,nextjs,tailwind,postgres,mysql,mongodb,redis,prisma,docker,nginx,linux,vercel,firebase,git&perline=9" alt="Tech stack"/>
</p>

---

### 📈 GitHub activity

<div align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=Maro7772&show_icons=true&hide_border=true&include_all_commits=true&count_private=true&theme=tokyonight&bg_color=0d1117" alt="GitHub stats"/>
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Maro7772&layout=compact&hide_border=true&langs_count=8&theme=tokyonight&bg_color=0d1117" alt="Top languages"/>
  <br/>
  <img src="https://streak-stats.demolab.com?user=Maro7772&hide_border=true&theme=tokyonight&background=0d1117" alt="GitHub streak"/>
</div>

---

<div align="center">

**Open to backend / full-stack roles and freelance SaaS work.**
Let's build something reliable → [LinkedIn](https://www.linkedin.com/in/marwan-fahmy-085093238/) · [Email](mailto:marwanmohamedfahmy1@gmail.com)

</div>
