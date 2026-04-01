# Managing Events

## Adding an event via the dashboard

1. Open the dashboard in your browser
2. Click **+ New Event** in the top right
3. Fill in the form — title, date, portfolio, location, spots, type and contact email
4. Click **Save Event**

Note: events added this way only last for the current browser session.

---

## Adding a permanent event (editing the code)

Open `index.html` in a text editor. Find the `let events = [` array (around line 400). Add a new object at the correct date position:

```js
{ id:46, portfolio:'VERGENCE', title:'My New Event', date:'2026-07-10', location:'Oslo', spots:80, type:'Social', attending:0, avatars:['LB'], contactEmail:'events@vergence.com' },
```

Rules:
- `id` must be unique — use the next number after the last one in the list
- `date` must be `YYYY-MM-DD` format
- `portfolio` must be one of: `VERGENCE`, `STAFFER`, `MARKETER.COM`, `NEWBUILDS`, `HOMEKEY`
- `type` must be one of: `Social`, `Learning`, `Customer`, `Product Launch`
- `avatars` is an array of 2-letter initials — shown as stacked circles on the card

---

## Editing an event

Hover over any event card — edit (✎) and delete (✕) icons appear in the top right corner.

---

## Adding info to an event

Click the **ℹ︎** button on any event card. A modal opens where you can type free-form notes: time, dresscode, parking info, agenda, etc. A small green dot appears on the button when info has been added.

---

## Past events

Events move to the **Past Events** section automatically when their date passes. This happens in real time — the dashboard re-evaluates dates every minute.

---

## Event types and colours

| Type | Colour |
|---|---|
| Social | Pink `#f9a8d4` |
| Learning | Blue `#93c5fd` |
| Customer | Gold `#fcd34d` |
| Product Launch | Green `#6ee7b7` |
