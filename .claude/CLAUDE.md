# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

This is a static, no-build site: no `package.json`, no test runner, no linter.

- Preview: open `index.html` directly in a browser, or serve the directory with any static file server.
- Deploy: pushing to `main` publishes automatically via GitHub Pages (this repo is the `markomarkotasocial.github.io` user site).
- Node.js/npm/npx and `chromium-cli` are **not installed** in this environment, so the Puppeteer screenshot step in [.claude/rules/workflow.md](.claude/rules/workflow.md) needs its documented manual fallback (open the file in a browser / ask the user for a screenshot) rather than being run directly.

## Architecture

- The entire site is one file, `index.html`. Styling is Tailwind CSS via CDN plus a small inline `tailwind.config` block that defines two custom color tokens, `accent` and `ink` — always restyle through these tokens (and Tailwind utilities) rather than hardcoding hex values or using Tailwind's default palette colors, so a global recolor stays a one-line change.
- Navigation is duplicated by design: the desktop `<nav>` and the JS-toggled `#mobileMenu` block each hardcode their own copy of the same anchor links (`#about`, `#projects`, `#skills`, `#contact`). Adding, renaming, or removing a section requires updating both.
- The only JavaScript on the page is the mobile menu toggle at the end of the file.

# Portfolio Website Build

@.claude/rules/workflow.md
@.claude/rules/technical-defaults.md
@.claude/rules/content-rules.md

## Portfolio Content

Use this content exactly — do not invent or embellish beyond what's provided:

**Hero**
- Name: Marko Markota
- Title: Software Engineer
- Subtitle: .NET / Azure · System Integrations · AI Tooling
- No "X years of experience" claim (the CV does not state one)
- CTA: link to contact section or LinkedIn

**About**
- The first three paragraphs are Marko's own wording (Dec 2026); keep them verbatim:
  - "I'm a .NET and Azure engineer experienced in turning messy business processes into software people can rely on. As an independent contractor, I make most of the backend decisions on an inventory and accounting SaaS used by 500+ business clients."
  - "Many of the features I've worked on started as a client's request or complaint. I take them from the first conversation to release, and stick around to make them better. Along the way, I've built integrations with webshops, e-invoicing and government services, and most recently an MCP server that lets AI agents work with the platform."
  - "AI agents are also part of how I work: they handle most of the implementation, testing and code review, while I set the direction and review the output."
- Most recent work in SaaS, open to other kinds of projects, especially where AI can be put to practical use
- Remote, based in Bangkok (UTC+7), flexible hours to overlap with teams in Europe and the US
- Languages: English (professional), Croatian (native), Thai (learning)

The site has no work history or education section, by Marko's choice (Dec 2026); do not add one unless asked.

The site shows six project cards in this order. Hero, About, Backstore, Fabrizio App and Skills were aligned with Marko's CV ("CV 2026" in Canva) in Dec 2026; projects missing from the CV stay on the site. Travel Orders Platform and Warranty Contracts Platform are drawn from Marko's portfolio documentation PDF (self-employed backend work), as are the Backstore details not in the CV; Backstore MCP Server is from Marko's own spec (Aug 2026), with its beta status from the CV. Use the wording below and do not invent metrics, clients, or features beyond it. Only Fabrizio App has a shown repo link ([LINK] placeholder); Backstore MCP Server has a private org repo (github.com/Backstore-Solutions/backstore-mcp, not linked on the site); the rest have none.

**Project — Backstore**
- Software Engineer (independent contractor), 2019 – present
- Multi-tenant inventory and accounting SaaS used by 500+ business clients: .NET APIs, WebJobs and Azure Functions, integrated with state services and webshops
- Multi-tenant architecture: per-tenant data isolation, security, high availability
- Inventory and product catalogue: stock movements, warehouse operations, valuations, reservations, custom attributes, barcode tracking, dynamic pricing
- Automated e-invoicing with FINA (Croatian Financial Agency): incoming invoices posted to accounting automatically, outgoing ones sent with tax fiscalization support
- Shopify integration: syncs the product catalogue and turns Shopify invoices into invoices in Backstore's inventory system
- Dedicated API server with API keys, plus Azure Storage Queues for heavily used operations; eliminated server congestion caused by one high-volume API client
- Application Insights across all APIs, WebJobs and Azure Functions, linking errors and usage to users and companies
- Unified CI/CD across all API repositories on GitHub, with production slot swaps that help avoid downtime
- Sales contracts with automated scheduled (recurring) invoicing
- Tech: C#, .NET, EF Core, MS SQL, Azure Functions, Azure WebJobs, Azure Storage Queues, Application Insights

**Project — Backstore MCP Server**
- Model Context Protocol server: a single unified gateway that lets LLM agents work with the Backstore platform
- ~40 MCP tools (tools only) over three separate Backstore backends — retail operations, accounting/payables, company code lists — behind one auth model
- Dual transport from one codebase: stdio (local dev, Claude Desktop, Copilot) and Streamable HTTP (Azure hosting); fail-safe env switch — only an exact PRODUCTION value picks production, everything else falls back to DEV
- Per-user auth over HTTP: no shared server-side credentials; each caller sends its own `Authorization: APIKEY` header, read per request, 401 gate before the MCP pipeline
- Contract-first connectors: response shapes verified against live data before deserialization; real API quirks modelled explicitly
- Reports aggregated in C# (group-by, period bucketing, measure summing) with regression tests, not raw passthrough
- Thin-tool pattern: tools validate, delegate to a connector, shape the response; ~294 tests; GitHub Actions runs the full suite before publish + deploy to Azure App Service (DEV)
- Tech: C#, .NET 8, official MCP C# SDK 2.2.0, ASP.NET Core 8 (Kestrel) for HTTP transport, MSTest; strictly layered six-project solution
- Internal tool for Backstore Solutions; private org repo github.com/Backstore-Solutions/backstore-mcp (not linked on the site). MCP server done and auto-deploying to DEV, now in beta with trusted test users (shown on the site); Bicep infra and production rollout still pending as of the Aug 2026 spec

**Featured Project — Fabrizio App**
- Mobile app for planning trips, built end to end from the .NET MAUI client to a .NET 8 API hosted on Azure
- Users can create and filter trips, add destinations and see their current or next trip at a glance
- Layered architecture (API / BLL / DAL / Repository / Shared DTOs / MAUI client) with clear boundaries, and shared contracts that keep the mobile app and API in sync
- JWT sign-in and consistent error handling from business logic to the mobile app
- Azure App Service + Azure SQL Server, automatic API deployment through GitHub Actions
- Separate AI agents for backend and mobile work, coordinated by an orchestrator agent; new packages and database migrations always require Marko's approval
- Status: core features complete as Phase 1; next is AI-assisted trip creation from booking documents
- Link to GitHub repo: [LINK]

**Project — Travel Orders Platform**
- Full-Stack Backend Developer, 2+ years (ongoing)
- Cloud-based solution for employee travel orders and LOCO (local mileage) drives, for accounting offices and small companies in Croatia
- Create, approve and archive travel orders in a single workflow
- Automated mileage reimbursement and daily-allowance calculations
- LOCO tracking of local drives for fair, compliant reimbursements
- Generates tax-compliant documentation for accountants, cutting manual paperwork
- Tech: .NET, MS SQL, REST APIs

**Project — Warranty Contracts Platform**
- Full-Stack Backend Developer, 2016–2019 plus ongoing support
- Dedicated backend for high-volume warranty contracts for a large enterprise client — thousands generated each month, fully automated
- Automated warranty generation from customer purchases and manufacturer promotions
- Promotion flows: end user registers a product, which generates a warranty and triggers an invoice
- Real-time warranty activation with email confirmations for transparency and compliance
- Connected to accounting and invoicing so records stay accurate without manual intervention
- Optimized for high-volume usage with no downtime during promotional peaks
- Tech: .NET, Entity Framework, MS SQL

**Featured Project — line-chatbot**
- Multi-tenant LINE Messaging API chatbot: answers user questions from a curated, per-client knowledge base using an LLM
- One codebase, deployed separately per client with its own configuration
- LLM-grounded answers via Anthropic API or Vertex AI
- Node.js / TypeScript, deployed to Google Cloud Run, Firestore (conversation history + handover state), GCP Secret Manager for credentials
- Human handover: "Talk to a person" quick reply button on every response; pauses the bot for that user and posts a notification to a Slack/Discord/generic webhook
- No GitHub repo link provided

**Skills** (grouped as in the CV; limited to what the CV or the project cards back. Node.js, Google Cloud and LLM integration are not in the CV but come from line-chatbot. LINE Messaging API and GCP Secret Manager are left out as too niche)
- Backend: C#, .NET 8, ASP.NET Core, Entity Framework Core, LINQ, REST APIs, JWT authentication, multi-tenant SaaS architecture, systems / third-party API integration, Node.js
- Data: SQL Server / Azure SQL, data modeling, query / index optimization
- Cloud & DevOps: Azure App Service, Azure Functions, Azure WebJobs, Azure Storage Queues, Application Insights, Log Analytics, GitHub Actions / CI-CD, Google Cloud (Cloud Run, Firestore)
- AI: Model Context Protocol (MCP), GitHub Copilot, Claude, agent workflows, LLM integration (Anthropic / Vertex AI)
- Frontend & Mobile: TypeScript, JavaScript, .NET MAUI
- Domain & Client Work: inventory, accounting, e-invoicing, e-commerce (Shopify), client-facing support

**Contact**
- Email: markota@gmail.com (also in the CV) and markomarkotasocial@gmail.com — show both
- LinkedIn: linkedin.com/in/marko-markota
- GitHub: github.com/markomarkotasocial
- Do not show the phone number from the CV
