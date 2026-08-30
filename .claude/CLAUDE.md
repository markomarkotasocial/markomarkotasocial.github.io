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
- Title: [npr. .NET / Azure Developer — 14 years of experience]
- CTA: link to contact section or LinkedIn

**About**
- 14 years in IT, focused on .NET, recently expanded into .NET MAUI
- Experience across Azure (App Service, SQL Server, query/index optimization), client-facing support
- Currently exploring GitHub AI agents / Claude Code in workflow
- Remote-first, flexible with hours, project-driven mindset

The site shows six project cards in this order. Backstore, Travel Orders Platform, and Warranty Contracts Platform are drawn from Marko's portfolio documentation PDF (self-employed backend work); Backstore MCP Server is from Marko's own spec (Aug 2026). Use the wording below and do not invent metrics, clients, or features beyond it. Only Fabrizio App has a shown repo link ([LINK] placeholder); Backstore MCP Server has a private org repo (github.com/Backstore-Solutions/backstore-mcp, not linked on the site); the rest have none.

**Project — Backstore**
- Backend Architect & Lead Developer, 5+ years (ongoing)
- Multi-tenant cloud SaaS for inventory and accounting, used daily by 500+ active business clients
- Backend architecture, business logic and integration points led from the ground up
- Multi-tenant architecture: per-tenant data isolation, security, high availability
- Inventory and stock: product movements, warehouse operations, valuations, reservations
- Structured product catalogue: custom attributes, barcode tracking, dynamic pricing
- Accounting: e-invoice processing, synchronization with national tax portals
- Sales contracts with automated scheduled (recurring) invoicing
- Integration layer: REST APIs and connectors for webshops, payment gateways, external accounting software
- Tech: C#, .NET, EF Core, MS SQL, Azure Functions, Azure WebJobs

**Project — Backstore MCP Server**
- Model Context Protocol server: a single unified gateway that lets LLM agents work with the Backstore platform
- ~40 MCP tools (tools only) over three separate Backstore backends — retail operations, accounting/payables, company code lists — behind one auth model
- Dual transport from one codebase: stdio (local dev, Claude Desktop, Copilot) and Streamable HTTP (Azure hosting); fail-safe env switch — only an exact PRODUCTION value picks production, everything else falls back to DEV
- Per-user auth over HTTP: no shared server-side credentials; each caller sends its own `Authorization: APIKEY` header, read per request, 401 gate before the MCP pipeline
- Contract-first connectors: response shapes verified against live data before deserialization; real API quirks modelled explicitly
- Reports aggregated in C# (group-by, period bucketing, measure summing) with regression tests, not raw passthrough
- Thin-tool pattern: tools validate, delegate to a connector, shape the response; ~294 tests; GitHub Actions runs the full suite before publish + deploy to Azure App Service (DEV)
- Tech: C#, .NET 8, official MCP C# SDK 2.2.0, ASP.NET Core 8 (Kestrel) for HTTP transport, MSTest; strictly layered six-project solution
- Internal tool for Backstore Solutions; private org repo github.com/Backstore-Solutions/backstore-mcp (not linked on the site). MCP server done and auto-deploying to DEV; Bicep infra and production rollout still pending

**Featured Project — Fabrizio App**
- Cross-platform travel planning app (.NET MAUI client + .NET 8 layered API)
- Layered architecture: API / BLL / DAL / Repository / Shared (DTOs) / MAUI client
- Azure App Service + Azure SQL Server, JWT authentication
- GitHub Actions CI/CD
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

**Skills** (trimmed to what the project cards actually back — dropped LINE Messaging API and GCP Secret Manager as too niche; merged the two GCP items; renamed "Azure SQL Server" to "SQL Server / Azure SQL"; added Multi-tenant SaaS Architecture and Systems / Third-Party API Integration from Backstore; added Model Context Protocol (MCP) from Backstore MCP Server)
- .NET 8, .NET MAUI, C#
- Entity Framework Core
- Azure (App Service, Functions, WebJobs)
- SQL Server / Azure SQL
- Query / index optimization
- JWT authentication, REST APIs
- Multi-tenant SaaS architecture
- Systems / third-party API integration
- GitHub Actions / CI-CD
- Client-facing support / communication
- Node.js, TypeScript
- Google Cloud (Cloud Run, Firestore)
- Model Context Protocol (MCP)
- LLM integration (Anthropic API / Vertex AI)

**Contact**
- [Email / LinkedIn / GitHub — po tvom izboru]
