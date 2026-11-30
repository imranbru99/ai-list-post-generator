# AiPalm Dock

Ship a branded AI List Post Generator product with a visual operator screen, premium admin overview, and install-ready Laravel stack.

**Tool:** AI List Post Generator  
**Stack:** Laravel 13 · Filament 3 · Livewire · Alpine.js · Tailwind  
**Repo focus:** visual AI List Post Generator workspace + premium admin overview + install guide

## Features

- Dedicated AI List Post Generator visual workspace (not just a landing page)
- Premium Filament admin overview with usage KPIs
- Install guide with SQLite demo path
- Knowledge base + troubleshooting articles
- Public AI chatbot trained on tool FAQs
- Lead capture contact form wired to CRM customers
- Role-based admin (Admin / Manager / Staff)
- Seeded demo jobs, invoices, and appointments
- Prompt studio with tone, audience, and length controls
- One-click regenerate and refine chips
- Draft versions with side-by-side compare
- Prompt history with favorites
- Safety filters and PII redaction toggles
- Export to Markdown, DOCX, or clipboard
- Export / download tray tailored to AI List Post Generator
- Mobile layout tuned for AI List Post Generator controls

### Public surfaces
- Marketing home with hero + live tool preview
- Full `/workspace` visual tools screen for AI List Post Generator
- Module pages (workspace, batch, presets, export, analytics, support)
- Blog / journal with seeded posts
- Knowledge base (issues, guides, admin, troubleshooting)
- Contact form → database leads
- Floating WhatsApp + FAQ-trained AI chatbot

### Premium admin dashboard (`/admin`)
- Overview KPIs (runs, pipeline, tickets)
- Customers / clients
- AI List Post Generator jobs / projects
- Inventory & products
- Invoices & payments
- Appointments / scheduling
- Roles: Admin, Manager, Staff (Spatie Permission)
- Company settings
- AI Studio for drafts & ops help
- Seeded demo data for a complete walkthrough

## Technology

| Layer | Stack |
|-------|--------|
| Backend | Laravel 13, PHP 8.3+ |
| Admin | Filament 3 |
| Tool UI | Alpine.js visual workspace |
| Auth / roles | Spatie Laravel Permission |
| Database | MySQL or SQLite (local demo) |
| AI | OpenAI / Gemini REST (`App\Services\AiService`) |

## Install guide

```bash
git clone https://github.com/imranbru99/ai-list-post-generator.git
cd ai-list-post-generator
composer install
cp .env.example .env
php artisan key:generate
# SQLite demo: create database/database.sqlite if needed
php artisan migrate --seed
php artisan storage:link
php artisan serve
```

| Surface | URL |
|---------|-----|
| Home | http://localhost:8000 |
| Visual tool workspace | http://localhost:8000/workspace |
| Admin overview | http://localhost:8000/admin |

**Demo login:** `admin@example.com` / `password`

Optional AI keys in `.env`:

```
OPENAI_API_KEY=
OPENAI_MODEL=gpt-4o-mini
GEMINI_API_KEY=
GEMINI_MODEL=gemini-1.5-flash
```

## Screenshots

![AiPalm hero](https://images.unsplash.com/photo-1454165804606-c3d57bc86b40?auto=format&fit=crop&w=1800&q=80)

![AiPalm tool screen](https://images.unsplash.com/photo-1526374965328-7f61d4dc18c5?auto=format&fit=crop&w=1600&q=80)

![AiPalm admin overview](https://images.unsplash.com/photo-1432888498266-38ffec0f36d5?auto=format&fit=crop&w=1400&q=80)

![AiPalm modules](https://images.unsplash.com/photo-1526374965328-7f61d4dc18c5?auto=format&fit=crop&w=1200&q=80)

## Why this repo is unique

- Branded specifically for **AI List Post Generator** (ai category)
- UI kind: `ai_prompt` with tailored controls
- Distinct copy, colors (`#212529` / `#F77F00`), and fonts (Outfit + Karla)
- README, repo description, and feature list written for this tool — not a generic template swap

## Live demo

Deploy to Forge, Vapor, or any PHP 8.3+ host, then replace this section with your public URL.

---

## 🤝 Let's Connect & Collaborate
I am open to Senior Remote Full-Stack Roles, AI Platform Architecture Contracts, and Enterprise Technical Advisory.
Timezone: UTC+6 (Dhaka / Rangpur, Bangladesh) — Flexible overlap with US, UK, and European business hours.
Delivery Mode: Async-ready, Slack, Discord, Jira, GitHub, and production-first accountability.

| Channel | Address / Handle | Quick Action |
|---------|------------------|--------------|
| 🌐 Primary Portfolio | imrandev.bd | Visit Site ↗ |
| 📦 Packagist Packages | packagist.org/packages/imrandevbd/ | View Packages ↗ |
| 💼 LinkedIn Profile | linkedin.com/in/imranbru99 | Connect ↗ |
| 🐙 GitHub Profile | github.com/imranbru99 | Follow ↗ |
| 💬 WhatsApp Direct | +880 1576-918420 | Chat Now ↗ |
| 📧 Direct Email | me@imrandev.bd | Send Email ↗ |
| 🐦 X (Twitter) | @imrandev_bd | Follow ↗ |
| 📺 YouTube Tech | @ImranDevBD | Subscribe ↗ |

