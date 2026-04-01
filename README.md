# Vergence Events 2026

Internal event dashboard for Vergence and portfolio companies. Built as a single HTML file — no build step, no dependencies, no backend required.

**Live URL:** *(add your Vercel URL here after deploy)*

---

## What it does

- **Event feed** — all upcoming events in one chronological list, grouped by date
- **Live clock** — real-time clock and date, auto-refreshes countdowns every minute
- **Filtering** — filter by portfolio (Vergence, Staffer, Marketer.com, Newbuilds, Homekey) and event type (Social, Product Launch, Customer, Learning)
- **Add / Edit / Delete events** — via modal form, changes persist for the session
- **Info field** — each event has an info modal for notes, dresscode, parking, etc.
- **Sign Up** — guests fill in name, email, company and comment; stored in session memory
- **Registrations** — click the Registrations badge to see all sign-ups grouped by event, with search
- **Invite** — send email invitations via your mail client (Outlook/Gmail) with a direct sign-up link pre-filled
- **Past events** — automatically moved to a dimmed "Past Events" section based on today's date

---

## Project structure

```
vergence-events/
├── index.html          # The entire app — HTML, CSS and JS in one file
├── README.md           # This file
├── HANDOVER.md         # Notes for whoever picks this up
├── docs/
│   ├── EVENTS.md       # How to add and manage events
│   ├── DEPLOY.md       # How to deploy to Vercel
│   └── INVITE.md       # How the invite/email system works
└── .github/
    └── CODEOWNERS      # Optional: assign code ownership
```

---

## Quick start

1. Open `index.html` in any browser — it works immediately with no setup
2. To deploy, push to GitHub and connect the repo to Vercel (see `docs/DEPLOY.md`)

---

## Tech stack

| Layer | Choice | Why |
|---|---|---|
| Framework | None | Single HTML file, zero dependencies |
| Fonts | Google Fonts (DM Mono, DM Sans, Syne) | Loaded via CDN |
| Hosting | Vercel | Free, instant deploys from GitHub |
| Data | In-memory JS | No backend needed for now |

---

## Limitations

- **Data does not persist** between sessions — sign-ups and edits are lost on page reload
- If persistence is needed, the next step is connecting a simple backend (e.g. Supabase) or replacing the in-memory arrays with localStorage or a Google Sheet via API

---

## Owner

Event Manager: **Lise Breder Wahl**  
Platform: Vergence AI Operating Platform
