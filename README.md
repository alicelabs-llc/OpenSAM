# OpenSAM — Autonomous Federal AI Agent

OpenSAM is a professional, B2B SaaS platform built by [AliceLabs](https://alicelabs.site) designed to automate the discovery, analysis, and proposal drafting for government contracts from **SAM.gov**.

Built for speed, reliability, and technical advantage in the federal contracting space.

## See how a solicitation is evaluated

Try the local demo without a SAM.gov, Gemini, or Supabase key. From a fresh checkout without a `.env.local` file:

```bash
npm ci
npm run dev
```

Open the local URL printed by Vite and select **AI-Powered Data Processing Services for Federal Agency**. The seeded example shows **89/100**, NAICS **541512** and a **Small Business** set-aside. The score is prefilled in this demo; it is not a live assessment or an eligibility decision. Inspect the notice details and analysis panel to see what you would review before deciding whether to bid.

Demo notices and analysis are illustrative, not open solicitations. For real work, verify the source notice, terms, deadlines and eligibility on [SAM.gov](https://sam.gov/); review any generated analysis or draft before use. This repo does not submit proposals for you.

If bid triage is useful to you, star the repo to revisit it, or [report a reproducible improvement](https://github.com/alicelabs-llc/OpenSAM/issues).

## 🚀 Key Features

- **Automated Discovery**: Real-time integration with the SAM.gov Public API.
- **AI-Powered Analysis**: Leverages **Gemini 1.5 Pro** (2M token window) to read full RFP/Solicitation documents.
- **Smart Scoring**: Automated viability assessment (0-100) based on company capabilities and NAICS alignment.
- **Proposal Drafting**: Generates professional technical proposal openings in seconds.
- **Engagement CRM**: Save and track opportunities within a high-performance database.

## 🛠️ Tech Stack

- **Frontend**: React + TypeScript + Vite
- **Styling**: Tailwind CSS (Professional HubSpot-inspired UI)
- **Database / Auth**: Supabase (PostgreSQL)
- **AI Core**: Google Gemini 1.5 Pro API
- **Data Source**: GSA SAM.gov API

## 🏁 Getting Started

### 1. Prerequisites for live integrations
- Node.js (v18+)
- Supabase Project
- SAM.gov API Key
- Google AI Studio API Key (Gemini)

### 2. Configuration
For local testing with your own integrations, create a `.env.local` file. Vite exposes `VITE_*` values to the browser: do not put production credentials or Supabase service-role keys in a hosted client build. Keep protected provider credentials behind a server-side integration for deployment.

```env
VITE_SUPABASE_URL=your-supabase-url
VITE_SUPABASE_ANON_KEY=your-supabase-anon-key
VITE_GEMINI_API_KEY=your-gemini-api-key
VITE_SAM_GOV_API_KEY=your-sam-gov-api-key
```

### 3. Database Setup
Execute the SQL migration located in `supabase/migrations/001_schema.sql` within your Supabase SQL Editor.

### 4. Installation & Run
```bash
npm install
npm run dev
```

## 📜 License
This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---
Built with ❤️ by AliceLabs LLC.
