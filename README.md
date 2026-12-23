# Syed Junaid Jaffery

**Full-Stack AI Engineer.** I build and run production software end to end: APIs, web apps, mobile apps, Shopify stores and LLM features, from the data model to the deploy.

Based in Faisalabad, Pakistan. Open to remote roles and freelance work.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/syed-junaid-jaffery/)
[![Email](https://img.shields.io/badge/Email-junaidjaffery1%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:junaidjaffery1@gmail.com)

---

## At a glance

| | |
|---|---|
| **PKR 10.2M** (about USD 36K) | in orders through the Horti Club Shop Shopify store in its first 3 months, after I led its move off WooCommerce |
| **455 orders** from 57,700 visits | on the Horti Club Nurseries store in its first 3 months of launch (since Sep 2026) |
| **1 backend, 4 web apps, 3 mobile apps** | in Nursery Panda, the plant marketplace I lead, with a shared design system published on npm |
| **99.6 average mobile PageSpeed** | across 286 runs on the 383-page Quran Academy site |
| **100 mobile PageSpeed** | on horticlub.com.pk after rebuilding it from WordPress in Next.js |
| **6 Shopify stores** | built end to end, for my employer and for clients |
| **96.3% test accuracy** | on a MobileNetV2 food image classifier |

---

## What I'm working on now

**Leading engineering at [Horti Club](https://horticlub.com.pk)** (Jul 2026 to now), a landscaping and plant retail company in Faisalabad and Lahore. I report to the CEO and own the Nursery Panda marketplace, the company website and two Shopify stores. I took over the Nursery Panda codebase and servers from the previous developer, and shipped its customer site, API, admin and vendor portals to production in December 2026.

---

## Flagship: Nursery Panda

**[nurserypanda.com](https://nurserypanda.com)**, a hyperlocal plant marketplace (think Foodpanda, for plants). It connects plant buyers, nurseries and delivery riders, with Horti Club as the platform operator.

**What it is made of**

- **Backend API:** Node.js 22, Express, TypeScript, PostgreSQL 16 with PostGIS, Prisma, Redis/Valkey, BullMQ, Socket.IO, Zod, JWT (`jose`), Argon2id, Pino, OpenAPI 3.1 with Swagger UI
- **4 web apps:** customer, vendor, admin and rider, in Next.js and React with TanStack Query and Zustand
- **3 mobile apps:** customer, vendor and rider, in React Native with Expo
- **Design system:** design tokens in the W3C format that generate CSS variables, a Tailwind v4 theme and a React Native theme, published to npm as `@nurserypanda/tokens`, `@nurserypanda/web` and `@nurserypanda/native` through GitHub trusted publishing
- **Infrastructure:** Linux VPS with Coolify, separate staging and production, Docker, Nginx, Cloudflare R2 for uploads, CI on every repo and pull-request-gated merges

**What it does**

- Customer ordering with stock checks, cash on delivery and order tracking
- Vendor commerce: tenant-scoped catalog and variants, order workflows, support tickets, configurable commissions, append-only vendor ledgers, payout requests and admin approval
- Rider dispatch with timed offers, automatic radius widening and admin escalation
- Rider app: self sign-up with document upload, online/offline status, pickup and delivery steps, map hand-off, live GPS, earnings and cash-on-delivery remittance
- Weekly rider payouts, failed-delivery returns, push notifications and live updates over Socket.IO
- Customer web auth through a backend-for-frontend, so access and rotated refresh tokens stay in HTTP-only cookies and never reach browser storage
- 131 backend integration tests (Vitest and Supertest)

**Status:** customer site live since Dec 13, 2026. Rider app in Google Play testing. The repositories are private.

---

## Production websites

### Horti Club company website ([horticlub.com.pk](https://horticlub.com.pk))

`Next.js` `TypeScript` `Tailwind CSS` `Sanity CMS` `Cloudflare` `GitHub Actions`

- Rebuilt the company's lead-generation site from WordPress to Next.js: 48 pages, 63 project entries and 33 blog posts, managed through 18 Sanity content types
- Kept the existing Google rankings through the move with 54 redirect rules
- Reached a mobile PageSpeed score of 100
- Automated content delivery with GitHub Actions, localizing about 460 CMS images at build time
- Before the rebuild, recovered the company's hacked WordPress sites (malware and spam pages removed) and moved DNS to Cloudflare

### Quran Academy website ([khuddam-ul-quran.com](https://khuddam-ul-quran.com))

`Next.js` `Astro` `TypeScript` `Cloudflare Workers` `GitHub Pages` `GitHub Actions` `Google Apps Script`

Volunteer work for the Quran Academy of Anjuman Khuddam-ul-Quran, Faisalabad (Sep 2026 to now).

- Replaced the Academy's WordPress site with a 383-page static site built from Next.js code, including all 114 surahs and a word-by-word Quran grammar tool covering 77,429 words
- Averaged 99.6 mobile PageSpeed over 286 runs, with 100 for accessibility, best practices and SEO on every page
- Built course registration forms with Cloudflare Turnstile and rate limiting that feed the admissions team's Google Sheet
- GitHub Actions build, test and deploy every push
- Moved hosting from Cloudflare Pages to GitHub Pages after measuring that 50 to 80% of page loads failed on major Pakistani mobile networks

---

## AI and LLM work

### CareSync, AI customer support platform (Final Year Project)

`React` `TypeScript` `TanStack` `Zustand` `Django/DRF` `FastAPI` `LangGraph` `Celery` `Redis` `WebSockets` &nbsp; [Frontend repo](https://github.com/CareSync-Organization/CareSync-Frontend-V2)

- An AI support desk that answers shoppers on WhatsApp, Shopify and Daraz
- A LangGraph agent in FastAPI drafts replies, decides when to escalate to a human, retrieves from a knowledge base (RAG) and answers from live inventory, with a fallback when the LLM provider fails
- Django/DRF control plane with cookie-based JWT auth, CSRF protection, store-scoped permissions, Celery and Redis background jobs and real-time chat over Django Channels
- React dashboard with TanStack Router, Query, Table and Form, Zod validation and optimistic updates synced over WebSockets
- WhatsApp (Meta), Shopify (custom app and theme extension) and Daraz connectors with OAuth, webhooks and inventory sync, monitored with Sentry

### Long-form transcription tool

`Next.js 16` `React 19` `TypeScript` `Groq Whisper` `Gemini` `ffmpeg`

- Transcribes hour-plus Urdu lectures from audio or video uploads: splits media into 10-minute chunks, transcribes with Groq Whisper and refines the text with Gemini
- Rotates across API keys and waits out rate limits instead of losing finished work
- Uses a local Quran text to improve accuracy on Islamic lectures

### PDF RAG ETL pipeline ([rag-etl-playground](https://github.com/Junaid7200/rag-etl-playground))

`Python` `Docling` `Unstructured` `LlamaParse` `PyMuPDF` `Tesseract OCR` `Qdrant`

- Turns scanned and digital PDFs into clean, semantically chunked text in Qdrant for retrieval
- Compares 9 extraction and OCR libraries on the same documents, including tables and images

### Local document RAG agent with memory

`Python` `OpenAI Agents SDK` `Gemini` `Chroma` `Nomic embeddings`

- Command-line assistant that answers questions over local documents, with conversation memory and a local embedding model

### n8n lead research pipelines (BrandSparc)

- Built n8n pipelines combining Firecrawl, Tavily, Pinecone, Groq, Google tools, Notion, Telegram and WhatsApp
- Led live AI automation training for 15+ interns over an 8-week curriculum (n8n, LLM integration, Lovable, Replit, Bolt)

### Food image classifier ([repo](https://github.com/Junaid7200/TransferLearning-MobileNetV2-GradCam-5Foods))

`Python` `TensorFlow` `Keras` `NumPy`

- MobileNetV2 transfer learning on 5 Pakistani dishes, reaching 96.3% test accuracy with heavy data augmentation, checked with Grad-CAM heatmaps

---

## Shopify stores

Six stores built end to end, from custom Liquid theme to launch.

| Store | What I built | Result |
|---|---|---|
| **[Horti Club Shop](https://shop.horticlub.com.pk)** | Led the migration from WooCommerce; rebuilt the theme over 6 released versions with light and dark modes; 535 products in 16 collections | **155 orders worth PKR 10.2M** in the first 3 months |
| **[Horti Club Nurseries](https://nurseries.horticlub.com.pk)** | Store stocked from two nurseries, with stock checks by city at cart and checkout, value-based delivery fees, and a bundle builder with tiered discounts (5 to 20%) using Shopify Functions and metafields | **455 orders from 57,700 visits** since Sep 2026 |
| **[Zareen Jewels](https://zareenjewels.com)** | Custom theme for a 497-product catalog; launched in 5 countries (UAE, Saudi Arabia, Qatar, UK, US) with a country gate and per-country currency | Home page mobile PageSpeed **64 to 96+** |
| **[Supra](https://suprafinds.com)** | Everyday-finds store in about 2 weeks, theme-only features, no paid apps, plus Meta ad tests | **2.1% conversion rate** (7-day), 1.5% (30-day) |
| **[Sefra Fragrances](https://sefrafragrances.com)** | Perfume store in 2 days with a shoppable video wall, light and dark modes and stacked offers | **100** accessibility and SEO |
| **[CCTV Center](https://cctvcenterofficial.com)** | Security products store in 5 days: 39 products, 55 variants, 9 smart collections, 24 pages and a build-your-system compatibility tool | Launched in 5 days |

At Horti Club I release store changes as versioned themes (draft, preview, publish) and use conversion funnels to decide each release. I also built a custom Shopify app with three Shopify Functions that sets delivery rates and options by city and blocks checkout for addresses outside the delivery area.

---

## More web and mobile projects

### Delícias à Mesa, recipe platform ([live](https://del-cias-mesa-recipes-discovery-app.vercel.app), [repo](https://github.com/Junaid7200/DelightsAtTheTable-Recipes-Discovery-App-Next-Prismic-Jest-Cypress-Tailwind))

`Next.js` `TypeScript` `Tailwind CSS` `Prismic` `Jest` `Cypress`

- Built during the TechloSet full-stack bootcamp; scored **98/100 on Lighthouse**, 100/100 on SEO and 0 Cumulative Layout Shift under mentor review
- Server Components, static content in Prismic (Slice Machine), and a local 150-recipe database with its own API after the paid Spoonacular plan ended, tested with Jest and Cypress

### FolkLane, fashion aggregator ([live](https://folklane.netlify.app), [repo](https://github.com/Junaid7200/FolkLane))

`TanStack Start` `TypeScript` `Tailwind CSS` `SQLite`

- Pulls **676 products from 11 Pakistani fashion brand sites** into one catalog
- SQLite in development and JSON snapshots in production, behind a repository pattern

### Quiver, notes and flashcards ([repo](https://github.com/Junaid7200/Quiver))

`Next.js` `Supabase` `Groq (Llama 3)` `TinyMCE` `Twilio`

- Notes app that turns your notes into flashcards and summaries with an LLM on Groq
- Full Supabase auth (email, Google and GitHub sign-in, password reset), rich-text notes, and a Pomodoro timer with WhatsApp alerts through Twilio

### Campus Grid, academic resource sharing ([repo](https://github.com/Junaid7200/CampusGrid-Flutter-Firebase-goRouter))

`Flutter` `Firebase` `Cloudinary` `GoRouter`

- Google sign-in, uploads, saves, likes and downloads, with search by degree, department and subject
- Atomic counters in Firestore to prevent race conditions on likes and downloads

### ConnectHub, social app ([repo](https://github.com/Junaid7200/ConnectHub))

`React Native` `Expo Router` `Supabase` `Redux`

- A Twitter-style mobile app: timeline, replies, likes, retweets, bookmarks, compose and profile editing on Supabase

### Vanlife ([repo](https://github.com/Junaid7200/vanlife-scrimba))

`React` `React Router 7` `Tailwind CSS` `MirageJS`

- Van rental frontend with nested routes, loaders and a mocked API

### Portfolio site ([repo](https://github.com/Junaid7200/junaid-s-digital-showcase))

`TanStack Start` `Tailwind CSS 4` `shadcn/ui` `Framer Motion` `Cloudflare Workers`

### Pharmacy app, DevOps project ([repo](https://github.com/Junaid7200/Pharmacy-App))

`Django` `React` `PostgreSQL` `Docker Compose` `Kubernetes` `Nginx`

- A pharmacy app shipped as containers: Docker Compose locally, and Kubernetes with replicated backend and frontend Deployments, Postgres with a persistent volume and an Nginx LoadBalancer

### Shipment API ([repo](https://github.com/Junaid7200/FastAPI-Packt))

`FastAPI` `SQLModel` `async SQLAlchemy` `PostgreSQL` `uv`

- A shipment-tracking API that grows commit by commit from dict-backed routes into a layered app with a service layer and dependency injection

---

## Data and systems

### AFL performance analytics (Netixsol)

`Python` `Pandas` `PostgreSQL` `SQLAlchemy` `Seaborn`

- Cleaned and merged multi-table AFL sports data (missing values, duplicates, inconsistent IDs, composite keys) and built fantasy-point trend, consistency, improvement and recruitment scores
- Built a PostgreSQL analytics layer with 10+ reusable views (joins, CTEs, window functions)

### EngC compiler ([repo](https://github.com/Junaid7200/EngC---Compiler))

`Python` `C++` `Assembly`

- A compiler for an English-like language (`integer x equals to 5 semicolon`) that runs the full pipeline from lexing and parsing to generated assembly and C++

### Parallel K-Means ([repo](https://github.com/Junaid7200/PDC-K-Means-Parallelized-C-OMP))

`C` `OpenMP`

- K-Means clustering parallelized with OpenMP

### EdTech school management system ([repo](https://github.com/Junaid7200/EdTech))

`C#` `.NET 6` `Windows Forms` `SQL Server` `ADO.NET`

- Desktop school management system with SQL Server and printed reports

---

## Experience

| Role | Where | When |
|---|---|---|
| **Lead Engineer** | Horti Club, Faisalabad | Jul 2026 to now |
| **Software Engineer** (part-time, volunteer) | Quran Academy, Anjuman Khuddam-ul-Quran | Sep 2026 to now |
| **Freelance Shopify Developer** | Self-employed, remote | Sep 2026 to now |
| **AI & Data Science Intern** | Netixsol, Faisalabad | Jun 2026 to Jul 2026 |
| **AI Automation Intern Lead** | BrandSparc, remote | Mar 2026 to May 2026 |
| **Full-Stack Bootcamp Participant** | TechloSet Solutions, Faisalabad | Nov 2025 to Dec 2025 |
| **Object-Oriented Programming Teaching Assistant** | National Textile University | Feb 2025 to Aug 2025 |

As a TA I ran weekly OOP labs for 40+ students, wrote 10+ lab exercises and made a Git and GitHub video series used as official course material.

---

## Tech I use

- **Languages:** TypeScript, JavaScript, Python, SQL, Dart, C#
- **Frontend:** React, Next.js, React Native, Expo, TanStack (Query, Router, Table, Form, Start), Tailwind CSS, Zustand, shadcn/ui, Flutter
- **Backend:** Node.js, Express, FastAPI, Django/DRF, REST, WebSockets, Socket.IO, Celery, BullMQ
- **Databases:** PostgreSQL, PostGIS, Prisma, Drizzle, Redis, Supabase, Firebase, SQLite, SQL Server
- **AI and data:** LLM apps, RAG, LangGraph, AI agents, OpenAI API and Agents SDK, Gemini, Groq, n8n, Pinecone, Qdrant, Chroma, Docling, Pandas, TensorFlow, Keras
- **Shopify:** Liquid, theme development, metafields, metaobjects, Shopify Functions, Shopify Flow, Shopify Markets, Shopify CLI
- **DevOps:** Git, Docker, GitHub Actions, CircleCI, Coolify, Linux, Nginx, Cloudflare, Sentry
- **Testing:** Vitest, Jest, Supertest, Cypress
- **CMS:** Sanity, Prismic, WordPress

---

## Education

**BS Computer Science**, National Textile University, Faisalabad. CGPA 3.73. Oct 2022 to Jun 2026.

## Certifications

- DeepLearning.AI and Stanford University: Supervised Machine Learning Specialization
- University of Michigan: Django for Everybody Specialization
- Scrimba: Advanced React Skills Specialization
- IBM: Generative AI, Introduction and Applications
- Harvard University: Introduction to Artificial Intelligence
- Microsoft: Career Essentials in Software Development

<details>
<summary><b>Coursework and practice repos</b></summary>

- [ML-Labs](https://github.com/Junaid7200/ML-Labs): scikit-learn, TensorFlow, Transformers, Flask and Streamlit notebooks
- [DjangoForEverybody](https://github.com/Junaid7200/DjangoForEverybody): University of Michigan specialization projects
- [100DaysOfPython](https://github.com/Junaid7200/100DaysOfPython-Dr.AngelaYu): 100 days of Python projects
- [Python-Git-Revision](https://github.com/Junaid7200/Python-Git-Revision): Python, OOP, databases and web fundamentals
- [University-Labs](https://github.com/Junaid7200/University-Labs): university lab work across C++, web and more
- [React-Mini-Projects](https://github.com/Junaid7200/React-Mini-Projects): small React exercises
- [Netixsol-Internship-Tasks](https://github.com/Junaid7200/Netixsol-Internship-Tasks), [IT-Club-AI-ML](https://github.com/Junaid7200/IT-Club-AI-ML), [CosmiCode-DeepLearning](https://github.com/Junaid7200/CosmiCode-DeepLearning), [CosmiCode-DataScience](https://github.com/Junaid7200/CosmiCode-DataScience), [GreenVision-Python](https://github.com/Junaid7200/GreenVision-Python): internship notebooks
- [Data-Structures-Jovians](https://github.com/Junaid7200/Data-Structures-Jovians), [Introduction-to-AI-Harvard](https://github.com/Junaid7200/Introduction-to-AI-Harvard), [DevOps---2025](https://github.com/Junaid7200/DevOps---2025), [Marimo-Demo](https://github.com/Junaid7200/Marimo-Demo), [Python-Documentation](https://github.com/Junaid7200/Python-Documentation)

</details>

---

## Get in touch

The fastest way to reach me is [LinkedIn](https://www.linkedin.com/in/syed-junaid-jaffery/) or [email](mailto:junaidjaffery1@gmail.com).
