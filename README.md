# Shafry Yusuf Al Juni

**AI Automation & Transformation Specialist** in Jakarta, Indonesia. I turn business problems into working AI systems and help teams use them.

[LinkedIn](https://www.linkedin.com/in/shafryyusuf) | [shafryyusuf@gmail.com](mailto:shafryyusuf@gmail.com)

I build with AI-assisted development (Claude Code). Some of the projects below are private because they contain client or internal data, so I describe the architecture here and can walk through them in a call.

## Selected AI projects

### 1. Tool-using AI assistant for a growth team (private)

An internal workspace where the model can request web research, TikTok trends and Meta Ads insights. The model never runs a tool itself: the backend validates each request first.

~~~mermaid
flowchart LR
  U[Team member] --> W[Cloudflare Worker<br/>login and proxy]
  W --> A[FastAPI backend]
  A <--> L[LLM gateway<br/>with model fallback]
  A --> G{Validate request}
  G -->|allowed| T[Read-only tools]
  T --> A
  A --> D[(SQLite)]
~~~

- **Guardrails:** read-only tools, allowlists, at most 4 tool calls per question, hourly user limits
- **Human control:** AI output is saved only after the user approves it
- **Stack:** Python, FastAPI, SQLite, Server-Sent Events, Cloudflare Workers and Tunnel, Meta Graph API

### 2. Hybrid AI customer service for WhatsApp (private)

AI answers first from a business knowledge base and collects orders. Complaints and complex cases go to a human agent.

~~~mermaid
flowchart LR
  C[Customer on WhatsApp] <--> K[Node.js worker]
  K <--> P[API on Cloudflare Workers]
  P <--> M[LLM API]
  P --> B[(D1 and KV)]
  P <--> R[React dashboard]
  R <--> H[Human agent]
~~~

- **Reliability:** duplicate webhook messages are discarded, and handoffs are clearly marked
- **Security:** role-based access, hashed passwords, login rate limiting
- **Result:** response time fell from more than 10 minutes to under 1 minute in internal testing
- **Stack:** TypeScript, React, Hono, Cloudflare Workers, D1, KV, Node.js, Express

### 3. Remote MCP server for learning support (private)

A custom Claude connector that lets bootcamp participants search course material, past Q&A and troubleshooting guides from inside Claude.

~~~mermaid
flowchart LR
  S[Participant in Claude] -->|OAuth with PKCE| M[MCP server<br/>Cloudflare Workers]
  M --> F[Search and read tools]
  F --> X[(Anonymised course data)]
~~~

- **Access:** stateless signed tokens that expire after 30 days, plus rate limiting
- **Quality:** 39 tests over the MCP protocol
- **Known limit:** search matches keywords, not meaning
- **Stack:** Model Context Protocol, Cloudflare Workers, Node.js, OAuth 2.0

### 4. LLM assessment tool (private)

Extracts text from PDF, DOCX and PPTX submissions, scores it against a weighted rubric using evidence from the submission, and exports feedback to DOCX. Built for bootcamp teaching assistants.

- **Stack:** React, Tailwind CSS, Express, Docker, two LLM providers with fallback

## Open source

- [digital-ads-ultimate-skill-2026](https://github.com/shafry00/digital-ads-ultimate-skill-2026): an agent skill for planning, auditing and reporting ads, with Python calculators
- [web-unslop](https://github.com/shafry00/web-unslop): an agent skill and dependency-free linter for web interfaces
- [check-instruction-eval](https://github.com/shafry00/check-instruction-eval): a framework for testing whether an AI instruction improves output
- [rab-indonesia-skill](https://github.com/shafry00/rab-indonesia-skill): an agent skill for Indonesian construction cost estimates
- [tokusatsu-brawler](https://github.com/shafry00/tokusatsu-brawler): a three.js game engine and asset pipeline

## Tools I work with

Python, TypeScript, JavaScript, FastAPI, Node.js, React, SQL, Docker, Cloudflare, MCP, Claude, OpenAI GPT, Gemini, n8n, Composio, Apify
