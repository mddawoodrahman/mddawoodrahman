<p align="center">
  <img width="100%" src="./profile-art/dawood.png"
       alt="Md Dawood Rahman - AI Engineer">
</p>

<p align="center">
  <strong>MCA Candidate at IIT Patna</strong> · India
</p>

<p align="center">
  <img width="100%" src="https://readme-typing-svg.demolab.com?font=Fira+Code&amp;weight=500&amp;size=23&amp;duration=2800&amp;pause=1200&amp;color=22D3EE&amp;background=0D1117&amp;center=true&amp;vCenter=true&amp;width=850&amp;height=70&amp;lines=Applied+AI+Engineering;Large+Language+Models+%26+AI+Agents;Retrieval-Augmented+Generation;Building+AI-Powered+Products;Zeus+%E2%80%A2+OBSYRION+%E2%80%A2+VARKENZA" alt="AI Engineering and Product Development">
</p>

<p align="center">
  <a href="https://mddawoodrahman.vercel.app/">
    <img src="https://img.shields.io/badge/Portfolio-22D3EE?style=for-the-badge&logo=vercel&logoColor=black" alt="Portfolio">
  </a>
  <a href="https://www.linkedin.com/in/mddawoodrahman/">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn">
  </a>
  <a href="mailto:mddawoodrahman@gmail.com">
    <img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email">
  </a>
  <a href="https://x.com/mddawoodrahman">
    <img src="https://img.shields.io/badge/Twitter_X-111827?style=for-the-badge&logo=x&logoColor=white" alt="X">
  </a>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=mddawoodrahman&label=Profile%20Views&color=0891b2&style=flat-square" alt="Profile views">
  <img src="https://img.shields.io/github/followers/mddawoodrahman?label=Followers&style=flat-square&color=0891b2" alt="GitHub followers">
</p>

---

## 👨‍💻 About Me

I'm an **AI Engineer and MCA candidate at IIT Patna**, building AI-powered products across developer tooling, financial intelligence, and e-commerce.

My work combines **applied AI, full-stack engineering, backend architecture, and cloud infrastructure**.

I'm particularly interested in building reliable AI systems that can retrieve information, interact with external tools, and perform tasks with appropriate safeguards.

- ⚡ Creator of **Zeus**, an AI-powered prompt enhancement extension.
- 🧠 Building **OBSYRION**, an AI-powered equity research platform.
- 🚀 Building **VARKENZA**, my software and AI solutions startup.
- 🔬 Exploring LLM evaluation, agentic workflows, and AI observability.
- 🎯 Working towards a career in **Forward-Deployed AI Engineering**.
- 📈 Interested in financial markets, investing, and financial technology.

---

## 🚀 Featured Projects

### ⚡ Zeus — AI Prompt Engineering Extension

<p>
  <img src="https://img.shields.io/badge/Status-Published-10B981?style=flat-square" alt="Published">
  <img src="https://img.shields.io/badge/AI-Multi--Provider-22D3EE?style=flat-square" alt="Multi-provider AI">
  <img src="https://img.shields.io/badge/Platform-Chrome-4285F4?style=flat-square&logo=googlechrome&logoColor=white" alt="Chrome">
</p>

An AI-powered Chrome extension that transforms rough prompts into structured, context-aware instructions directly inside the browser.

<p>
  <a href="https://chromewebstore.google.com/detail/zeus/nejhojapbopmedoagaimcdmgekjnkoal">
    <img src="https://img.shields.io/badge/Chrome_Web_Store-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Chrome Web Store">
  </a>
  <a href="https://zeus-app.azurewebsites.net/">
    <img src="https://img.shields.io/badge/Live_Demo-0891B2?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Live demo">
  </a>
  <a href="https://github.com/mddawoodrahman/zeus">
    <img src="https://img.shields.io/badge/Source_Code-181717?style=for-the-badge&logo=github&logoColor=white" alt="Source code">
  </a>
</p>

<p align="center">
  <a href="https://chromewebstore.google.com/detail/zeus/nejhojapbopmedoagaimcdmgekjnkoal">
    <img width="85%" src="https://res.cloudinary.com/dykxwu4zd/image/upload/v1785530126/portfolio/zj311rywx0ntpjdcve9y.png" alt="Zeus AI Prompt Enhancer">
  </a>
</p>

#### Engineering Highlights

- Multi-provider LLM integration with automatic fallback.
- Dynamic model selection and provider abstraction.
- One-click prompt enhancement.
- Browser context-menu integration.
- Local model support through Ollama.
- Dynamic DOM integration using `MutationObserver`.
- Chrome Extension Manifest V3 architecture.

#### Prompt Transformation Example

| Original Prompt | Illustrative Enhanced Prompt |
|---|---|
| Review my checkout code. | Review this checkout code for duplicate charges and inventory races. Show how to reproduce each issue, suggest a fix, and write a regression test. |

<details>
<summary><strong>🧠 Explore the AI architecture</strong></summary>

<br>

```mermaid
flowchart TD
    A[User Prompt] --> B[Chrome Extension]
    B --> C[Prompt Processing]
    C --> D[Model Router]
    D --> E[OpenAI]
    D --> F[Gemini]
    D --> G[Claude]
    D --> H[OpenRouter]
    D --> I[Local Ollama]
    E --> J[Enhanced Prompt]
    F --> J
    G --> J
    H --> J
    I --> J
    J --> K[Browser Interface]

    style A fill:#0f172a,stroke:#22d3ee,color:#ffffff
    style D fill:#164e63,stroke:#22d3ee,color:#ffffff
    style J fill:#064e3b,stroke:#10b981,color:#ffffff
    style K fill:#0f172a,stroke:#22d3ee,color:#ffffff
```

Zeus can switch providers when one is unavailable. Its browser integration detects changes to supported chat interfaces and reconnects its controls when necessary.

</details>

#### Technology Stack

`JavaScript` `Chrome Extensions API` `Manifest V3` `OpenAI`
`Gemini` `Claude` `OpenRouter` `Ollama` `GitHub Actions`

---

### 🧠 OBSYRION — AI-Powered Equity Intelligence

<p>
  <img src="https://img.shields.io/badge/Status-In_Development-F59E0B?style=flat-square" alt="In development">
  <img src="https://img.shields.io/badge/Industry-FinTech-0891B2?style=flat-square" alt="FinTech">
  <img src="https://img.shields.io/badge/Access-Private_Prototype-64748B?style=flat-square" alt="Private prototype">
</p>

An AI-powered equity due diligence platform designed to help investors research Indian listed companies through financial analysis, evidence-backed research, and investment thesis stress testing.

#### Core Capabilities

| Module | Functionality |
|---|---|
| 🔍 Financial Screening | Configurable screening using financial metrics |
| 📊 Company Analysis | Financial performance and business fundamentals |
| 🤖 AI Research | Research summaries linked to supporting evidence |
| ⚠️ Risk Intelligence | Financial and business risk indicators |
| ⚖️ Peer Comparison | Side-by-side company comparisons |
| 🧪 Thesis Stress Testing | Scenario-based analysis of investment assumptions |

#### Investment Thesis Stress Test

> What happens when revenue increases but operating margins decline?

| Financial Metric | Base Case | Stress Case | Change |
|---|---:|---:|---:|
| Revenue | ₹100 Cr | ₹110 Cr | 🟢 +10% |
| Operating Margin | 18% | 14% | 🔴 −4 pp |
| Operating Profit | ₹18 Cr | ₹15.4 Cr | 🔴 −14.4% |

> [!NOTE]
> These figures are illustrative and demonstrate the intended research workflow. They do not represent a real company or investment recommendation.

<details>
<summary><strong>📈 Explore the financial analysis</strong></summary>

<br>

Even with a 10% increase in revenue, operating profit declines by ₹2.6 crore because of margin compression.

At ₹110 crore in revenue, the business would need an operating margin of approximately **16.4%** to maintain its original operating profit.

The objective is to help investors understand which assumptions have the greatest effect on their investment thesis.

</details>

#### AI Engineering Focus

`Financial Intelligence` `RAG` `Evidence Retrieval`
`Document Processing` `AI Evaluation` `Risk Analysis`
`Scenario Modeling`

---

### 🖤 Osborne — AI-Powered Commerce Platform

<p>
  <img src="https://img.shields.io/badge/Architecture-Headless-0891B2?style=flat-square" alt="Headless commerce">
  <img src="https://img.shields.io/badge/AI-RAG_Enabled-8B5CF6?style=flat-square" alt="RAG enabled">
  <img src="https://img.shields.io/badge/Admin_Tools-42-10B981?style=flat-square" alt="42 admin tools">
</p>

A headless streetwear commerce platform combining a server-first storefront, transactional checkout, editorial publishing, and AI-powered shopping assistance.

<p>
  <a href="https://osborne.vercel.app/">
    <img src="https://img.shields.io/badge/Live_Storefront-0891B2?style=for-the-badge&logo=vercel&logoColor=white" alt="Live storefront">
  </a>
  <a href="https://github.com/mddawoodrahman/osborne">
    <img src="https://img.shields.io/badge/Source_Code-181717?style=for-the-badge&logo=github&logoColor=white" alt="Source code">
  </a>
  <a href="https://osborne-backend.onrender.com/api/v1/docs">
    <img src="https://img.shields.io/badge/API_Documentation-16A34A?style=for-the-badge&logo=swagger&logoColor=white" alt="API documentation">
  </a>
</p>

#### AI Engineering

| Capability | Implementation |
|---|---|
| AI Shopping Assistant | Product recommendations grounded in catalog data |
| Semantic Search | PostgreSQL and pgvector similarity search |
| Admin AI Copilot | 42 documented administrative tools |
| AI Authorization | Customer ownership and permission checks |
| Action Confirmation | Dry-run previews and two-step confirmation |
| Provider Reliability | Multiple LLM provider fallbacks |

#### Backend Engineering

- PostgreSQL row-level inventory locking.
- Backend-authoritative pricing and discount validation.
- Stripe-hosted checkout and signed webhook reconciliation.
- Transactional outbox architecture.
- Asynchronous processing with Celery and Redis.
- Wagtail-powered headless CMS.
- Meilisearch with PostgreSQL fallback.
- Health monitoring and dependency checks.

<details>
<summary><strong>🏗️ Explore the checkout architecture</strong></summary>

<br>

```mermaid
flowchart TD
    A[Next.js Storefront] --> B[Django Checkout API]
    B -->|Validate and lock inventory| C[(PostgreSQL)]
    B --> D[Stripe Checkout]
    D -->|Signed webhook| E[Payment Handler]
    E -->|Save payment and order event| C
    C -->|Transactional outbox| F[Event Relay]
    F --> G[Celery Workers]
    G --> H[Customer Notifications]
    G --> I[Fulfillment Updates]

    style A fill:#0f172a,stroke:#22d3ee,color:#ffffff
    style B fill:#164e63,stroke:#22d3ee,color:#ffffff
    style C fill:#1e3a5f,stroke:#60a5fa,color:#ffffff
    style D fill:#312e81,stroke:#a78bfa,color:#ffffff
    style G fill:#064e3b,stroke:#10b981,color:#ffffff
```

The backend recalculates prices and discounts. Inventory locks help prevent concurrent orders from purchasing the same remaining item.

Payment events are verified before updating order status. A transactional outbox records events for asynchronous processing.

</details>

#### Technology Stack

`Next.js 16` `React 19` `TypeScript` `Tailwind CSS`
`Django` `Django Ninja` `Wagtail` `PostgreSQL`
`pgvector` `Redis` `Celery` `Meilisearch`
`Stripe` `Clerk` `Docker` `Cloudflare R2`

---

## 🏢 VARKENZA — Software & AI Solutions

<p>
  <img src="https://img.shields.io/badge/Startup-VARKENZA-0891B2?style=flat-square" alt="VARKENZA">
  <img src="https://img.shields.io/badge/Focus-Business_Automation-10B981?style=flat-square" alt="Business automation">
</p>

I'm building **VARKENZA**, a software startup focused on helping businesses improve their operations through custom software, automation, and applied AI.

<a href="https://varkenza.vercel.app/">
  <img src="https://img.shields.io/badge/Visit_VARKENZA-22D3EE?style=for-the-badge&logo=vercel&logoColor=black" alt="Visit VARKENZA">
</a>

### Core Focus

- 🛒 Custom e-commerce platforms
- 💻 Business web applications
- ⚙️ Workflow automation
- 🔗 API integrations
- 📄 AI-powered document processing

### Illustrative AI Document Processing Workflow

| Source Document | Extracted Value |
|---|---|
| Invoice Date | `2026-03-03` |
| Payment Due Date | `2026-03-31` |
| Invoice Total | `₹8,250.00` |

```json
{
  "invoice_date": "2026-03-03",
  "due_date": "2026-03-31",
  "currency": "INR",
  "total": 8250
}
```

This is what interests me about **Forward-Deployed AI Engineering**. An AI system can correctly recognize both dates while assigning them to the wrong fields.

I want to work directly with businesses to identify these problems, evaluate solutions, and measure how much manual effort remains after deployment.

---

## 🛠️ Additional Projects

### 🏋️ Wixon Gym — AI Fitness SaaS

A fitness management platform combining membership administration with AI-powered workout and nutrition assistance.

- AI workout and nutrition assistance
- Membership and user management
- Class scheduling and bookings
- PayPal payment integration
- Role-based dashboards

**[Live Demo](https://wixongym.vercel.app/)** · **[Source Code](https://github.com/mddawoodrahman/wixongym)**

`React` `TypeScript` `PostgreSQL` `OpenAI` `PayPal`

---

### ☁️ Medusa — Cloud Storage Platform

A cloud storage and file-sharing platform designed around authorization, controlled access, and efficient file management.

- Secure file uploads and sharing
- Short-lived access credentials
- Global file search
- Redis-based caching
- Storage and activity dashboard
- **40% reduction in database reads** through caching

**[Live Demo](https://welovemedusa.vercel.app/)** · **[Source Code](https://github.com/mddawoodrahman/medusa)**

`Next.js` `React` `TypeScript` `Appwrite` `Redis` `Clerk`

---

## 🧠 AI Engineering

My primary interest is designing AI systems that combine language models, external knowledge, software tools, and reliable application infrastructure.

### Areas of Focus

| Domain | Technologies & Concepts |
|---|---|
| 🧠 LLM Applications | OpenAI, Gemini, Claude, OpenRouter |
| 🔍 Retrieval Systems | RAG, embeddings, semantic search, pgvector |
| 🤖 AI Agents | Tool calling, agentic workflows, orchestration |
| 🛡️ AI Safety | Authorization, data isolation, action confirmation |
| ⚡ AI Infrastructure | Model routing, provider fallback, caching |
| 📊 Evaluation | Prompt quality, retrieval accuracy, latency |
| 🔬 Observability | Tracing, monitoring, failure analysis |

### Currently Exploring

<p>
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangChain">
  <img src="https://img.shields.io/badge/LangGraph-164E63?style=for-the-badge" alt="LangGraph">
  <img src="https://img.shields.io/badge/AI_Agents-7C3AED?style=for-the-badge" alt="AI Agents">
  <img src="https://img.shields.io/badge/LLM_Evaluation-0891B2?style=for-the-badge" alt="LLM evaluation">
  <img src="https://img.shields.io/badge/AI_Observability-059669?style=for-the-badge" alt="AI observability">
</p>

### 🔬 Planned Engineering Experiments

| Project | Evaluation Objective |
|---|---|
| Zeus | Prompt quality, latency, token consumption and routing reliability |
| OBSYRION | Citation accuracy, financial evidence verification and retrieval quality |
| Osborne | Recommendation relevance and AI tool authorization |
| VARKENZA | Document extraction accuracy and manual processing time |

---

## ⚙️ Technical Stack

### Programming Languages

<p align="left">
  <img src="https://skillicons.dev/icons?i=python,js,ts,html,css&theme=dark" alt="Programming languages">
</p>

### Frontend Development

<p align="left">
  <img src="https://skillicons.dev/icons?i=react,nextjs,tailwind&theme=dark" alt="Frontend development">
</p>

### Backend Development

<p align="left">
  <img src="https://skillicons.dev/icons?i=django,nodejs,express&theme=dark" alt="Backend development">
</p>

### Databases & Storage

<p align="left">
  <img src="https://skillicons.dev/icons?i=postgres,mysql,mongodb,redis,appwrite&theme=dark" alt="Databases and storage">
</p>

### Cloud & DevOps

<p align="left">
  <img src="https://skillicons.dev/icons?i=docker,kubernetes,azure,githubactions,vercel,linux&theme=dark" alt="Cloud and DevOps">
</p>

### Developer Tools

<p align="left">
  <img src="https://skillicons.dev/icons?i=git,github,postman,prisma,vscode&theme=dark" alt="Developer tools">
</p>

### AI & LLM Ecosystem

<p align="left">
  <img src="https://img.shields.io/badge/OpenAI-111827?style=for-the-badge&logo=openai&logoColor=white" alt="OpenAI">
  <img src="https://img.shields.io/badge/Gemini-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Gemini">
  <img src="https://img.shields.io/badge/Claude-D97757?style=for-the-badge&logo=claude&logoColor=white" alt="Claude">
  <img src="https://img.shields.io/badge/Ollama-18181B?style=for-the-badge&logo=ollama&logoColor=white" alt="Ollama">
  <img src="https://img.shields.io/badge/OpenRouter-334155?style=for-the-badge" alt="OpenRouter">
  <img src="https://img.shields.io/badge/pgvector-336791?style=for-the-badge&logo=postgresql&logoColor=white" alt="pgvector">
</p>

<details>
<summary><strong>View complete technology breakdown</strong></summary>

<br>

| Category | Technologies |
|---|---|
| Languages | Python, JavaScript, TypeScript, SQL |
| Frontend | React, Next.js, Tailwind CSS, shadcn/ui |
| Backend | Django, Django Ninja, Node.js, Express |
| AI & LLMs | OpenAI, Gemini, Claude, OpenRouter, Ollama |
| Vector Search | PostgreSQL, pgvector, embeddings |
| Databases | PostgreSQL, MySQL, MongoDB, Redis |
| Background Jobs | Celery, Redis |
| Search | Meilisearch, PostgreSQL |
| Testing | Playwright, Jest, Vitest, React Testing Library |
| Authentication | Clerk, JWT, role-based access control |
| DevOps | Docker, Kubernetes, GitHub Actions |
| Cloud | Azure, DigitalOcean, Vercel, Render |
| Payments | Stripe, PayPal |
| Storage | Cloudflare R2, Appwrite |

</details>

---

## 📊 GitHub Activity

<p align="center">
  <a href="https://github.com/mddawoodrahman">
    <img width="95%" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=mddawoodrahman&theme=github_dark" alt="GitHub contribution history">
  </a>
</p>

<p align="center">
  <img width="47%" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=mddawoodrahman&theme=github_dark" alt="GitHub statistics">
  <img width="47%" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=mddawoodrahman&theme=github_dark" alt="Repositories by language">
</p>

<p align="center">
  <img width="70%" src="https://streak-stats.demolab.com?user=mddawoodrahman&theme=github-dark-blue&hide_border=true&ring=22D3EE&fire=22D3EE&currStreakLabel=22D3EE" alt="GitHub contribution streak">
</p>

---

## 🎯 Engineering Goals — 2027

- [ ] Build and deploy production AI applications.
- [ ] Develop advanced RAG and agentic AI systems.
- [ ] Implement automated LLM evaluation pipelines.
- [ ] Improve AI observability and inference efficiency.
- [ ] Expand Zeus with measurable prompt quality improvements.
- [ ] Develop OBSYRION into an evidence-backed financial research platform.
- [ ] Grow VARKENZA through real-world business solutions.
- [ ] Contribute to open-source AI engineering projects.
- [ ] Become job-ready for Forward-Deployed AI Engineering roles.

---

## 💡 Engineering Philosophy

> **Build software that solves real problems. Measure its impact. Keep improving it.**

I believe great engineering starts with understanding the people who will use the product.

My goal is to combine AI engineering, software architecture, and product thinking to build reliable systems that deliver measurable value.

---

## 🤝 Let's Connect

I'm interested in collaborating on AI applications, developer tools, financial technology, and intelligent automation.

<p align="center">
  <a href="https://www.linkedin.com/in/mddawoodrahman/">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn">
  </a>
  <a href="https://github.com/mddawoodrahman">
    <img src="https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub">
  </a>
  <a href="mailto:mddawoodrahman@gmail.com">
    <img src="https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email">
  </a>
  <a href="https://x.com/mddawoodrahman">
    <img src="https://img.shields.io/badge/X-Follow-111827?style=for-the-badge&logo=x&logoColor=white" alt="X">
  </a>
  <a href="https://instagram.com/dawoodvibe">
    <img src="https://img.shields.io/badge/Instagram-Follow-E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram">
  </a>
</p>

---

<p align="center">
  <a href="https://buymeacoffee.com/mddawoodrahman">
    <img src="https://img.shields.io/badge/Buy_Me_A_Coffee-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black" alt="Buy me a coffee">
  </a>
</p>

<p align="center">
  ⭐ <strong>If you find my projects useful, consider starring them.</strong>
</p>

<p align="center">
  <i>Building intelligent software. Exploring AI. Shipping products.</i>
</p>

<p align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,50:164E63,100:22D3EE&height=100&section=footer" alt="Footer">
</p>
