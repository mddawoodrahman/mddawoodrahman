<h1 align="center">Hi, I'm Md Dawood Rahman 👋</h1>

<p align="center">
  <strong>AI Engineer</strong><br>
  MCA candidate at IIT Patna · India
</p>>

<p align="center">
  <img width="760" src="https://readme-typing-svg.demolab.com?font=Fira+Code&amp;weight=500&amp;size=22&amp;duration=2800&amp;pause=1400&amp;color=22D3EE&amp;background=0D1117&amp;center=true&amp;vCenter=true&amp;width=760&amp;height=64&amp;lines=Zeus+%2F+LLM+routing+in+the+browser;OBSYRION+%2F+Evidence-based+equity+research;VARKENZA+%2F+Software+for+businesses" alt="Zeus, OBSYRION and VARKENZA">
</p>

<p align="center">
  <a href="https://mddawoodrahman.vercel.app/">Portfolio</a> ·
  <a href="https://www.linkedin.com/in/mddawoodrahman/">LinkedIn</a> ·
  <a href="mailto:mddawoodrahman@gmail.com">Email</a> ·
  <a href="https://x.com/mddawoodrahman">X</a>
</p>

I build AI tools for browsers, online stores, and equity research. I work on model routing, retrieval-augmented generation (RAG), and the permissions that govern what an AI assistant can do.

## Featured AI projects

### ⚡ Zeus · AI prompt editor for Chrome

[Chrome Web Store](https://chromewebstore.google.com/detail/zeus/nejhojapbopmedoagaimcdmgekjnkoal) · [Web app](https://zeus-app.azurewebsites.net/) · [Source code](https://github.com/mddawoodrahman/zeus)

With Zeus, you can rewrite a rough prompt without leaving the page. Right-click selected text or use the one-click control inside a supported chat.

- I built a **model router** that can switch providers if one is unavailable. Zeus supports OpenAI, Gemini, Claude, OpenRouter, and local models through Ollama.
- I used `MutationObserver` to keep the extension working when a single-page app replaces its chat input.

<details>
<summary><strong>See Zeus and an example prompt rewrite</strong></summary>

<p align="center">
  <a href="https://chromewebstore.google.com/detail/zeus/nejhojapbopmedoagaimcdmgekjnkoal">
    <img width="560" src="https://res.cloudinary.com/dykxwu4zd/image/upload/v1785530126/portfolio/zj311rywx0ntpjdcve9y.png" alt="Zeus landing page with options to open Prompt Studio or get the Chrome extension">
  </a>
</p>

**Original prompt**

> Review my checkout code.

**Illustrative rewrite**

> Review this checkout code for duplicate charges and inventory races. For each issue, show the sequence of events that triggers it, suggest the smallest fix, and write a regression test. Flag any assumptions about the database.

`JavaScript` · `Chrome Extensions API` · `Manifest V3` · `GitHub Actions`

</details>

### OBSYRION · AI equity research

**Private prototype in development · Illustrative data**

I'm building a workspace for researching Indian listed companies. It combines financial screening, peer comparisons, risk flags, and AI summaries that link claims to supporting evidence.

**Thesis stress test** · What happens if sales grow but margins shrink?

| Illustrative scenario | Revenue | Operating margin | Operating profit |
| --- | ---: | ---: | ---: |
| Base case | ₹100 crore | 18% | ₹18 crore |
| Higher sales, lower margin | ₹110 crore | 14% | ₹15.4 crore |

Sales rise 10%, yet operating profit falls by ₹2.6 crore. At that revenue, the company would need a margin of about 16.4% to maintain its original profit.

### Osborne · AI-assisted streetwear shopping

[Storefront](https://osborne.vercel.app/) · [Source code](https://github.com/mddawoodrahman/osborne) · [API docs](https://osborne-backend.onrender.com/api/v1/docs)

I built a shopping assistant for customers and a copilot for store admins. The copilot has **42 documented tools**.

| Request | How Osborne handles it |
| --- | --- |
| “Which jackets match this style?” | Uses pgvector to find similar products and grounds the answer in the catalog. |
| “Where's my order?” | Checks that the signed-in customer owns the order before returning its details. |
| “What would this change?” | Shows the admin a dry run and requires two-step confirmation before applying changes. |

<details>
<summary><strong>How checkout and fulfillment work</strong></summary>

Django recalculates prices and discounts on the server. PostgreSQL row locks help prevent two shoppers from buying the last item at the same time.

```mermaid
flowchart TD
    A[Next.js storefront] --> B[Django checkout API]
    B -->|Check and lock inventory| C[(PostgreSQL)]
    B --> D[Stripe Checkout]
    D -->|Signed webhook| E[Payment handler]
    E -->|Save payment and order event| C
    C -->|Transactional outbox| F[Event relay]
    F --> G[Celery workers]
    G --> H[Customer notifications]
    G --> I[Fulfillment updates]
```

`Next.js` · `TypeScript` · `Django Ninja` · `Wagtail` · `PostgreSQL` · `Redis` · `Celery` · `Stripe`

</details>

## VARKENZA · My software startup

At [VARKENZA](https://varkenza.vercel.app/), I build online stores, connect business tools, and use AI to extract key details from PDFs.

What draws me to **forward-deployed AI engineering** is working alongside the people who use the software. For a document workflow, I'd start by watching someone process a PDF and measure how much manual review remains after automation.

## Other projects

- **[Wixon Gym](https://wixongym.vercel.app/)** · A fitness platform with AI workout and nutrition assistance, class bookings, memberships, and PayPal payments. [Source code](https://github.com/mddawoodrahman/wixongym)
- **[Medusa](https://welovemedusa.vercel.app/)** · A cloud storage app with permission checks and short-lived credentials for file sharing. I used Redis caching to reduce database reads by **40%**. [Source code](https://github.com/mddawoodrahman/medusa)

## AI engineering experiments I'm planning

- **Zeus** · Compare answers to original and rewritten prompts in a blind review. Track response time and token use alongside quality.
- **OBSYRION** · Check whether each citation supports its claim and whether the figures match the source.

I'm also exploring **LangChain**, **LangGraph**, and **LLM tracing** to diagnose failures in multi-step workflows.

## Tools I use

| Area | Stack |
| --- | --- |
| Languages | Python, TypeScript, JavaScript, SQL |
| Applied AI | OpenAI, Gemini, Claude, OpenRouter, Ollama, pgvector |
| Web & APIs | React, Next.js, Tailwind CSS, Django, Django Ninja, Node.js, Express |
| Data & background jobs | PostgreSQL, Redis, Celery, Appwrite, Meilisearch |
| Testing & deployment | Playwright, Vitest, Docker, GitHub Actions, Azure, Vercel |

<details>
<summary><strong>GitHub activity</strong></summary>

<p align="center">
  <a href="https://github.com/mddawoodrahman?tab=repositories">
    <img width="680" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=mddawoodrahman&amp;theme=github_dark" alt="Md Dawood Rahman's GitHub contribution history">
  </a>
</p>

</details>

## Let's connect

Working on an AI developer tool, an evaluation problem, or a research product? I'd love to hear what you're building.

[Email me](mailto:mddawoodrahman@gmail.com) · [LinkedIn](https://www.linkedin.com/in/mddawoodrahman/) · [Instagram](https://instagram.com/dawoodvibe) · [Buy me a coffee](https://buymeacoffee.com/mddawoodrahman)
