<img src="assets/banner.svg" alt="IMPERIUM — Know if a job makes money before it ends." width="100%"/>

Small construction and trade companies often find out a job lost money only after it ends. **IMPERIUM** brings jobs, quotes, costs, supplier invoices, the site diary and collections into one place, and warns the manager in time when a job is losing margin, and why.

> This repository publishes the presentation page only. The app's source code is private. All screens use fictional data.

<br/>

### Try it

A free demo with a made-up company, no account needed: **[open it in the browser](https://imperium-obras.vercel.app)** or download it for [Windows](https://github.com/CarlosMendes67/site-imperium/releases/latest/download/IMPERIUM-Windows.exe), [Linux](https://github.com/CarlosMendes67/site-imperium/releases/latest/download/IMPERIUM-Linux.AppImage) or [Android](https://github.com/CarlosMendes67/site-imperium/releases/latest/download/IMPERIUM-Android.apk). On iPhone, open it in Safari and choose Share, then Add to Home Screen.

The programs open the online demo in their own window, so they need internet. They are not signed, so Windows and Android ask before running them. Use made-up data only: each demo lasts 7 days and is then deleted. Photo and invoice uploads are off, and so is the AI.

<br/>

### See it in 28 seconds

<a href="https://carlosmendes67.github.io/site-imperium/#video"><img src="assets/demo-animada.webp" alt="IMPERIUM demo: confirming an invoice lowers the job's projected margin from 4.0% to 0.7%" width="300"/></a>

Confirming a supplier invoice lowers the job's projected margin from 4.0% to 0.7%. [Watch the video](https://carlosmendes67.github.io/site-imperium/#video) (in Portuguese, no sound, made-up data).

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
- [x] Diary photos and material requests for approval
- [x] Installable app; the site diary works offline
- [x] Margin, deadline and missing-progress-bill alerts, plus a weekly summary
- [x] Two-step sign-in for administrators
- [ ] Weekly summary by email
- [ ] Export to certified invoicing software
- [ ] Assistant that answers questions, with sources

IMPERIUM does not issue invoices. That stays in the company's certified invoicing software.

<br/>

### Screens

<img src="assets/margem.webp" alt="Job margin: projected final margin below the company target, by chapter" width="49%"/> <img src="assets/orcamento.webp" alt="Quote by chapter, with cost and margin per line" width="49%"/>

<img src="assets/fatura.webp" alt="Validating a supplier invoice read by AI" width="49%"/> <img src="assets/hoje.webp" alt="Today screen: what needs attention and each job against the margin target" width="49%"/>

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

### Try the idea

The page has a margin simulator: tick what went wrong on a job and see the final margin move.

- Presentation page (Portuguese): https://carlosmendes67.github.io/site-imperium

<br/>

<sub>Built by <a href="https://github.com/CarlosMendes67">Carlos Mendes</a> with Claude Code</sub>
