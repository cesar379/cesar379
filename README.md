# César Blesa

Co-founder of [Volkra](https://volkra.es), where I build AI agents, process automation and data tools for SMEs. My background is in finance (Business Administration, Deloitte, Deutsche Bank) and I hold an MSc in Big Data Science & AI from the University of Navarra.

I like working next to the business: mapping how a company really works, connecting its systems and shipping something that runs in production.

## Projects

- **[volkra-reception](https://github.com/cesar379/volkra-reception)**: AI receptionist (voice, web chat and WhatsApp) that books, reschedules and cancels appointments in a real calendar. Multi-tenant SaaS with Postgres exclusion constraints, idempotent webhooks, row-level security and 117 tests. Next.js, TypeScript, Supabase, Claude.
- **[automatizaciones-ia](https://github.com/cesar379/automatizaciones-ia)**: AI automations for SME back-office. Includes a purchase review on the Holded ERP API that flags duplicate invoices, missing credit notes, price increases and wrong supplier records before month-end close and VAT filing. Python, 147 tests.
- **[Nethrion](https://nethrion.cesmar.workers.dev)** (formerly Cesmar Advisor): multi-tenant agtech SaaS for fertilizer distributors, agronomists and farmers. AI assistant grounded in 211 technical data sheets, where the server checks every quoted passage against the source before showing it; satellite and weather data per plot, connected probes, offline field visits, a digital field notebook, quotes and orders. Separate areas for farmers, technicians and companies, isolated with row-level security. React, TanStack Start, TypeScript, Supabase, Cloudflare Workers.
- **[PFS website](https://www.fertilizantesostenible.com)**: full redesign of a sustainable fertiliser company's site in Spanish, English and French. Technical catalogue of 55 products, blog, technical SEO (structured data, preserved URLs with redirects), lead capture forms and a private CRM. React, TanStack Start, TypeScript, Supabase.

### Other work (private repositories)

Some projects run on real company data, so their code stays private. Happy to walk through them in an interview.

- **Volkra Hub** ([app.volkra.es](https://app.volkra.es)): the SaaS behind volkra-reception, now with a second product, Data: dashboards on a business's ERP data (sales, margin, cash, collections) with an AI monthly summary. 188 tests.
- **CESMAR PTC**: factory-floor terminal integrated with the Holded ERP. Production orders, approved formulas, lot traceability, quality release, palletizing and shipping, multi-company on Cloudflare Workers, D1 and Access.
- **Financial Control Center**: finance app for a family business group, used by the team inside Microsoft 365 (SharePoint, Teams). Profitability by company, cash by bank account, receivables aging and a 13-week cash forecast with a what-if simulator, fed by a nightly sync from the Holded ERP.
- **Market-intelligence bulletin**: weekly bilingual report on fertilizer prices, energy, freight and FX. Claude researches and writes it, then it is rendered to PDF and delivered through Outlook and SharePoint (Microsoft Graph).
- **Content agents**: a social media agent and a multi-client LinkedIn autopilot. Claude drafts posts and branded visuals, a human approves them on Telegram, and they publish on schedule with GitHub Actions.
- **Company websites**: the Volkra site (ES/EN, blog, AI automation diagnostic), a WordPress/WooCommerce catalogue for Verdant deployed with GitHub Actions and automatic rollback, and a redesign for Innotech, a waste-valorization company.
- **Prediction-market research bot**: news-driven signals with Claude, fair-value estimates, Kelly sizing, backtesting with fees and slippage, and paper trading only.

## Stack

Python · TypeScript · SQL · Next.js · Supabase/Postgres · Cloudflare Workers · Claude API · Microsoft 365 / SharePoint · Microsoft Fabric · Power BI

Madrid, Spain · Spanish (native) · English (C1)
