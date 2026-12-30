# SkillBridge OS

**The Autonomous Career & Learning Gap Operating System**

> Stop Guessing What to Learn. Build the Exact Skills — and Resume — Your Career Demands.

SkillBridge OS is a complete, production-grade, **single-file interactive web app**. It analyzes the gap between your current skills and a target role, builds an adaptive week-by-week roadmap, maintains a live resume that updates itself as you learn, simulates ATS matching against real job descriptions, and coaches you with proof-of-work projects.

**No build step. No dependencies to install. Just open `index.html`.**

🌐 **GitHub:** https://github.com/shivathota1323/skillbridge-os

---

## 🚀 Run it locally

Open `index.html` in any modern browser — it works from `file://` with zero console errors. Everything (React, styling, icons, logic) is bundled inline in the single file, so it also works fully offline.

Optional local server:

```bash
npx serve .
# or
python3 -m http.server 8000
```

## ✨ What's inside

**Landing experience**
- Swiss-Editorial design system (charcoal / emerald / amber), dark & light themes
- Interactive Skill-Gap → Resume preview, sticky navbar, Start Here intent navigator, full About section
- Career Domains explorer, Competency Domain guide, transparent Scoring Model, 5-step Journey, FAQ

**Account flow**
- Register / Login (stored locally in your browser) with target-role selection:
  Full-Stack AI Engineer · Product Designer · Data Scientist · Cloud Security Architect
- Existing-resume parser **or** a 4-step Zero-to-Resume Builder
- Payoff screen with a live resume preview and print-ready PDF export
- One-click **Instant Demo Student Account** (Priya Sharma, Anurag University)

**Career Workspace — 5 modules**
1. **Readiness Command Center** — readiness gauge, skill-gap matrix, radar, competency domains
2. **Adaptive Roadmap** — week-by-week plan; completing skills updates readiness in real time
3. **Live Resume Studio** — resume rewrites itself as you learn, with version history
4. **ATS Match Simulator** — paste/import job descriptions and see exact missing keywords
5. **AI Coach & Proof Lab** — capstone generator, interview practice, self-rating

Plus: **Cmd+K command palette**, toasts, `prefers-reduced-motion` support, fully responsive, zero horizontal overflow.

## 📐 Scoring model (deterministic & verifiable)

Skill credit: Beginner = 0.4 · Intermediate = 0.75 · Advanced = 1.0

```
readiness = Σ( min(user ÷ target, 1) × priorityWeight ) ÷ Σ(priorityWeight) × 100
priorityWeight: Critical = 3 · Differentiator = 2.5 · High = 2
```

Change any skill or mark any roadmap item complete and every number in the app updates with exact mathematical consistency. Progress persists in `localStorage` (key `sb_os_v1`).

## 🌐 Deploy to Vercel

1. Go to **https://vercel.com/new** → **Import Git Repository** → select **`skillbridge-os`**.
2. Framework Preset: **Other**. Build Command: *(leave empty)*. Output Directory: *(leave empty)* — `vercel.json` is already configured.
3. Click **Deploy**.

One-click: https://vercel.com/new/clone?repository-url=https://github.com/shivathota1323/skillbridge-os&project-name=skillbridge-os

Or use the CLI:

```bash
npm i -g vercel
vercel --prod
```

## 📁 Project structure

```
skillbridge-os/
├── index.html    # The entire app — one self-contained file (HTML + CSS + JS inline)
├── vercel.json   # Vercel deployment config
└── README.md
```

## 🛠 Tech

Single-file HTML · React (inlined) · Inline SVG charts (gauge/radar) · localStorage persistence · No external requests at runtime.

---

Built with SkillBridge OS — The Autonomous Career & Learning Gap Operating System.
