<div align="center">

# DEV SHAH

### `FULL-STACK ENGINEER // BOOKINGS // PAYMENTS // SECURITY // SEO // ADS`

<img
src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=18&pause=1000&color=888888&center=true&vCenter=true&width=700&lines=running+the+tech+behind+businesses+and+events;640+people+ticketed+at+one+festival;open+to+full-stack+engineering+roles"
alt="Typing SVG"
/>

<br/>

[![Portfolio](https://img.shields.io/badge/SHAHDEV.COM-000000?style=for-the-badge\&logo=vercel\&logoColor=white)](https://shahdev.com/work?utm_source=github&utm_medium=social&utm_campaign=profile&utm_content=readme_badge)
[![Hire me for a project](https://img.shields.io/badge/HIRE_ME_FOR_A_PROJECT-C0392B?style=for-the-badge)](https://shahdev.com/contact?utm_source=github&utm_medium=social&utm_campaign=profile&utm_content=readme_badge)
[![LinkedIn](https://img.shields.io/badge/LINKEDIN-0A66C2?style=for-the-badge\&logo=linkedin\&logoColor=white)](https://www.linkedin.com/in/devshah1583/)
[![GitHub](https://img.shields.io/badge/GITHUB-181717?style=for-the-badge\&logo=github\&logoColor=white)](https://github.com/ddevv15)
[![X](https://img.shields.io/badge/X-000000?style=for-the-badge\&logo=x\&logoColor=white)](https://x.com/Dev1583)
[![Instagram](https://img.shields.io/badge/INSTAGRAM-E4405F?style=for-the-badge\&logo=instagram\&logoColor=white)](https://www.instagram.com/ddevv15/)
[![Crunchbase](https://img.shields.io/badge/CRUNCHBASE-0288D1?style=for-the-badge\&logo=crunchbase\&logoColor=white)](https://www.crunchbase.com/person/dev-shah-d7e1)

</div>

---

```txt
dev@github:~$ whoami

> Full-Stack Engineer — Gandhinagar, India
> B.S. Computer Science — University of Illinois Chicago
> Concentration in Software Engineering
> Minor in Mathematics
> Lead Software Developer @ KRYD Collabs
> Director of Engineering & Founding Partner @ DevBrows
> Running the tech behind businesses and events
> Open to engineering roles
```

AI has made building a website easy. Making the business behind it run is still hard. That's the part I take on:

* **Bookings and payments** that hold up on the busiest day
* **Security**, so one bad login or fake invoice doesn't stop you
* **SEO and ads** that bring in enquiries
* **One person** who answers when something breaks

**How I work:** I write a spec before the code, test what matters (251 automated tests on the festival build), and run AI coding agents under review. The model that reviews is never the one that wrote the code.

---

# `01 // FOR BUSINESSES`

Have a business? I build **websites people can find on Google** and **booking or ticketing systems customers can pay through**.

<table>
<tr>

<td width="50%" valign="top">

## 🎟️ Maa Shakti Navratri 2026

### Ticketing for a 10-night Garba festival

Bilingual booking (English and Gujarati), UPI payments and QR gate entry, from first commit to opening night in 30 days.

* **640** ticket holders
* **₹1.9 lakh** in tickets
* **94.6%** show-up rate

[**READ THE CASE STUDY →**](https://shahdev.com/work/maa-shakti-navratri-2026?utm_source=github&utm_medium=social&utm_campaign=profile&utm_content=readme_business)

</td>

<td width="50%" valign="top">

## 🏗️ Local business websites

### From a WhatsApp PDF to a site that shows up in search

[Sakman Buildcon](https://sakmanbuildcon.com) and [The King Group](https://thekinggroup.in) used to share a PDF on WhatsApp. Now customers find them on Google.

I've also built sites for construction companies, an exporter, a clinic, a motel and a creative studio.

[**SEE CLIENT WORK →**](https://shahdev.com/work?utm_source=github&utm_medium=social&utm_campaign=profile&utm_content=readme_business&type=client)

</td>

</tr>
</table>

Not sure what you need? [Tell me the problem](https://shahdev.com/contact?utm_source=github&utm_medium=social&utm_campaign=profile&utm_content=readme_business), and I'll tell you honestly whether a website will fix it.

---

# `02 // CURRENTLY BUILDING`

<table>
<tr>

<td width="50%" valign="top">

## ✈️ JetCrew

### Staffing Agency Website

A new site for an Amsterdam staffing agency that is moving from event staffing to running clients' flexible workforce. The goal is for a Dutch operations or HR manager to find their sector, trust the compliance story, and send a staffing request.

**Engineering focus**

* Bilingual routes (Dutch / English) with next-intl
* Contact form through a server action and Resend
* Shared contracts first: design tokens, route map, messages
* Built by parallel AI agents through [JSM HQ](https://github.com/ddevv15/jsm-hq), each change reviewed as a PR

`Next.js 16` `React` `TypeScript` `Tailwind CSS v4` `next-intl` `Resend`

<br/>

[**VIEW PREVIEW →**](https://jetcrew-kappa.vercel.app)

</td>

<td width="50%" valign="top">

## 💬 Askwell

### AI Support Chat Widget

A chat widget for any website. A business adds its product info as text or a PDF, pastes one `<script>` tag, and visitors get answers from that info.

Early build: I'm laying down the monorepo and shared contracts before the features.

**Engineering focus**

* Widget loader in vanilla TypeScript, held under 5 KB
* Iframe panel served from the Next.js app
* Shared types and API shapes across packages
* Planned and tracked through [JSM HQ](https://github.com/ddevv15/jsm-hq)

`Next.js` `TypeScript` `Supabase` `pnpm workspaces` `Vitest`

<br/>

[**VIEW REPOSITORY →**](https://github.com/ddevv15/askwell)

</td>

</tr>
</table>

---

# `03 // SELECTED SYSTEMS`

## 🛡️ Exposure IQ

### Human Exposure Management Platform

Event-driven B2B security platform that ingests identity and access telemetry, models human exposure as attack paths through a deterministic scoring engine, and triggers automated step-up authentication when risk thresholds are crossed.

```txt
Identity Telemetry
        ↓
   EventBridge
        ↓
      Lambda
        ↓
   Risk Engine
        ↓
    DynamoDB
        ↓
Automated Remediation
```

`AWS EventBridge` `Lambda` `DynamoDB` `S3` `Amazon Bedrock` `Microsoft Entra ID` `AWS IAM`

---

## 🏟️ RAMAT

### Real-Time Sports Booking Marketplace

Hyperlocal marketplace built around real-time venue availability and transactional booking flows.

```txt
Discovery → Live Availability → Checkout → Verification → Booking
                         ↓
                 Owner / Admin System
```

**Built around**

* Supabase Realtime availability
* Razorpay-verified payments
* Waitlist management
* Authentication
* Owner dashboards
* Administrative workflows
* Audit logging

`Next.js` `Supabase` `Razorpay` `Firebase Auth` `TanStack Query` `TypeScript`

---

## 🗣️ LinguaAI

### Real-Time AI Voice Language Learning

Mobile language-learning application designed around conversational AI rather than traditional static exercises.

**Features**

* Real-time AI voice lessons
* Live transcription & captions
* Structured vocabulary
* XP progression
* Six supported languages

`React Native` `Expo` `OpenAI Realtime API` `Stream` `Clerk` `TypeScript`

[**VIEW REPOSITORY →**](https://github.com/ddevv15)

---

## 💸 FinTrack

### Personal Finance Platform

A personal finance platform for tracking and organizing financial activity in one place, built to practise production engineering: testing, security and infrastructure from the start.

**Built around**

* Database architecture & migrations
* Authentication & application security
* Unit, integration & end-to-end testing
* CI/CD workflows

`Next.js` `TypeScript` `PostgreSQL` `Vitest` `Playwright`

[**VIEW REPOSITORY →**](https://github.com/ddevv15/fintrack)

---

## ⚔️ LLM Arena

### Multi-Model AI Evaluation Platform

Sends the same prompt to several language models and compares their responses side by side, measuring how each model actually performs.

**Built around**

* Parallel LLM execution with streaming (SSE)
* Time-to-first-token, output tokens & throughput
* Provider-independent comparison

`Next.js` `TypeScript` `LLMs` `Streaming` `SSE`

[**VIEW REPOSITORY →**](https://github.com/ddevv15/llm-arena)

---

# `04 // ENGINEERING STACK`

<div align="center">

### `LANGUAGES`

<img src="https://skillicons.dev/icons?i=ts,js,python,java,cpp" alt="Languages" />

<br/><br/>

### `WEB + MOBILE`

<img src="https://skillicons.dev/icons?i=nextjs,react,tailwind,nodejs,express" alt="Web and Mobile" />

<br/><br/>

### `DATA + INFRASTRUCTURE`

<img src="https://skillicons.dev/icons?i=postgres,mongodb,supabase,firebase,aws,docker" alt="Data and Infrastructure" />

<br/><br/>

### `TOOLS`

<img src="https://skillicons.dev/icons?i=git,github,vscode,vercel" alt="Tools" />

</div>

---

# `05 // EXPERIENCE`

```txt
2025 → NOW
│
├── KRYD COLLABS
│   └── Lead Software Developer
│
│       Architecture
│       Full-stack development
│       CMS infrastructure
│       Production deployment
│       Analytics & growth systems
│
├── DEVBROWS
│   └── Director of Engineering & Founding Partner
│
│       B2B security products
│       Enterprise security systems
│       Product architecture
│       Engineering ownership
│
└── ARGUSOFT
    └── Software Engineer Intern

        AngularJS → React migration
        Production healthcare platform
        Cross-functional engineering
```

---

# `06 // CERTIFICATIONS`

```txt
2026
├── Anthropic — Claude Academy
│   ├── Claude Code in Action
│   ├── Claude Code 101
│   ├── Claude Platform 101
│   ├── AI Fluency for Builders
│   ├── Introduction to Claude Cowork
│   ├── Introduction to Claude Tag
│   └── Claude 101
├── BroncoCTF 2026 — Santa Clara University
│   └── Team DEVBROWS: 40 of 45 challenges, 2,169 points
└── Cisco Networking Academy Learn-A-Thon 2025 & 2026

2025 and earlier
├── Google — Gemini & Imagen, Prompt Design in Vertex AI
├── HackerRank — Software Engineer, JavaScript
└── Argusoft — Software Engineer Intern
```

[**VIEW ALL WITH VERIFICATION LINKS →**](https://shahdev.com/about?utm_source=github&utm_medium=social&utm_campaign=profile&utm_content=readme_certs)

---

# `07 // HOW I LIKE TO BUILD`

```ts
while (building) {
  understandTheProblem();
  designForFailure();
  build();
  test();
  ship();
  measure();
  breakSomething();
  understandWhy();
  improve();
}
```

I'm especially interested in engineering problems involving:

`AI Systems` · `Cloud Infrastructure` · `Security` · `Distributed Systems` · `Developer Tools` · `Product Engineering`

---

# `08 // GITHUB`

<div align="center">

<img
src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=ddevv15&theme=github_dark"
alt="Dev Shah's GitHub Activity"
/>

<br/>

<img
src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=ddevv15&theme=github_dark"
alt="Dev Shah's GitHub Stats"
/>

<img
src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=ddevv15&theme=github_dark"
alt="Dev Shah's Top Languages"
/>

</div>


---

<div align="center">

```txt
BUILD.
BREAK.
UNDERSTAND.
BUILD BETTER.
```

### Let's build something interesting.

[**PORTFOLIO**](https://shahdev.com/work?utm_source=github&utm_medium=social&utm_campaign=profile&utm_content=readme_footer)
 · 
[**CONTACT**](https://shahdev.com/contact?utm_source=github&utm_medium=social&utm_campaign=profile&utm_content=readme_footer)
 · 
[**LINKEDIN**](https://www.linkedin.com/in/devshah1583/)
 · 
[**GITHUB**](https://github.com/ddevv15)
 · 
[**X**](https://x.com/Dev1583)
 · 
[**INSTAGRAM**](https://www.instagram.com/ddevv15/)
 · 
[**CRUNCHBASE**](https://www.crunchbase.com/person/dev-shah-d7e1)

</div>
