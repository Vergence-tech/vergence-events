# Handover Notes

Everything you need to know to pick this project up.

---

## Context

This is the internal event dashboard for Vergence and its portfolio companies (Staffer, Marketer.com, Newbuilds, Homekey). It runs as a static single-page app — one HTML file that contains all HTML, CSS and JavaScript.

It was built to:
1. Display on a large screen behind reception
2. Let staff manage and sign up for events
3. Allow event managers to send email invitations directly from the dashboard

---

## The most important thing to know

**All data lives in memory.** When the page reloads, any sign-ups, edits or new events added through the UI are gone. The events list is hardcoded in the `events` array in the `<script>` section of `index.html`.

To add a permanent new event, either:
- Use the "+ New Event" button in the dashboard (session only), or
- Add it directly to the `events` array in `index.html` (permanent)

---

## How events are structured

Each event object in the `events` array looks like this:

```js
{
  id: 46,                        // Unique number — increment from the last one
  portfolio: 'VERGENCE',         // VERGENCE | STAFFER | MARKETER.COM | NEWBUILDS | HOMEKEY
  title: 'My Event',
  date: '2026-06-15',            // ISO format: YYYY-MM-DD
  location: 'Oslo',
  spots: 60,                     // 0 = no limit shown
  type: 'Social',                // Social | Learning | Customer | Product Launch
  attending: 0,
  avatars: ['AB', 'CD'],         // 2-letter initials shown on card
  info: '',                      // Optional: pre-fill the info field
  contactEmail: 'events@vergence.com'  // Where sign-up notifications go (future use)
}
```

---

## Colour system

Each portfolio has an accent colour used for badges, section lines and sign-up buttons:

| Portfolio | Accent |
|---|---|
| VERGENCE | `#c8d4c0` (sage) |
| STAFFER | `#4ade80` (green) |
| MARKETER.COM | `#93c5fd` (blue) |
| NEWBUILDS | `#f9a8d4` (pink) |
| HOMEKEY | `#fcd34d` (gold) |

---

## What's not built yet

- **Email sending** — the invite system opens your local mail client (mailto). To send directly from the browser, integrate EmailJS or a similar service (see `docs/INVITE.md`)
- **Persistent storage** — sign-ups are in-memory only. Next step: Supabase, Firebase or a Google Sheet API
- **Auth** — anyone with the URL can edit events. If this becomes public-facing, add a simple password or Vercel password protection
- **Sign-up confirmations** — guests currently get no email confirmation after signing up

---

## Contacts

| Role | Name |
|---|---|
| Event Manager | Lise Breder Wahl |
| Platform | Vergence AI Operating Platform |
