<img src="assets/banner.svg" alt="IMPERIUM — Know if a job makes money before it ends." width="100%"/>

Small construction and trade companies often find out a job lost money only after it ends. **IMPERIUM** brings jobs, quotes, costs, supplier invoices, the site diary and collections into one place, and warns the manager in time when a job is losing margin, and why.

> This repository publishes the presentation page only. The app's source code is private. All screens use fictional data.

<br/>

### Principles

**Every number has a source.** The AI cites the invoice or note behind each value; margin maths is deterministic.
**The AI proposes, a person decides.** Nothing is saved without confirmation, and the AI never sees another company's data.
**Made for the site.** One hand, bright sun, little time, and the vocabulary of construction, not of software.

<br/>

### Status

- [x] Companies with 4 roles, invitations and an audit log
- [x] Clients and suppliers with Portuguese tax ID (NIF) validation and CSV/Excel import
- [x] Jobs with statuses and team; site managers only see their own jobs
- [x] Quotes by chapter, price book, versions, extra works and PDF export
- [x] AI quotes with notes and site photos
- [x] Supplier invoices from a photo or PDF, read from the AT QR code and by AI, with confirmation
- [x] Hours per job and projected margin, with variance and forecast final cost
- [x] Progress billing (autos de medição) with retention, PDF and CSV
- [x] Site diary dictated by the foreman, organised by AI, confirmed by the foreman
- [ ] Diary photos and material requests for approval
- [ ] Offline, installable app for the phone
- [ ] Collections and export to certified invoicing software
- [ ] Assistant with sources, margin alerts and weekly summary

IMPERIUM does not issue invoices. That stays in the company's certified invoicing software.

<br/>

### Screens

<img src="assets/margem.jpg" alt="Job margin: projected final margin below the company target, by chapter" width="62%"/> <img src="assets/diario-movel.jpg" alt="Site diary on the phone" width="30%"/>

<img src="assets/fatura.jpg" alt="Validating a supplier invoice read by AI" width="49%"/> <img src="assets/hoje.jpg" alt="Today screen: what needs attention and each job against the margin target" width="49%"/>

<br/>

### Under the hood

| Layer | Choice |
|:--|:--|
| Interface | Next.js, React, TypeScript, Tailwind CSS |
| Data | Supabase (PostgreSQL) with Row Level Security, validated with Zod |
| AI | Anthropic API (Claude) |
| Tests | Vitest, plus pgTAP isolation tests with two companies |
| Security | Keys only on the server, environment-based config, gitleaks before each commit |
| Process | Vision, requirements, architecture, security policy and decision log written before the code |

Started from the foundation of [Assistente de Orçamentos](https://github.com/CarlosMendes67/assistente-orcamentos).

<br/>

### See it

- Presentation page (Portuguese): https://carlosmendes67.github.io/site-imperium

<br/>

<sub>Built by <a href="https://github.com/CarlosMendes67">Carlos Mendes</a> with Claude Code</sub>
