# Invite System

## How it works

The invite button (✉ Inviter) on each event card opens a modal where you can:

1. Add one or more recipient email addresses (press Enter or comma between each)
2. Write an optional personal message
3. Add your own email address as the reply-to

When you click **Send invitasjoner**, your local mail client (Outlook, Apple Mail, Gmail) opens with one pre-filled email per recipient. Each email contains:

- Event title, date and location
- Your personal message
- A direct sign-up link that takes the recipient straight to the sign-up form for that specific event

---

## Limitations of the current approach

The current system uses `mailto:` links, which means:

- The email opens in whatever mail client is installed on the computer
- It only works if a mail client is configured (Outlook, Apple Mail, etc.)
- You need to manually click Send in the mail client for each email
- There is no tracking of who received invitations

---

## Upgrading to direct sending (EmailJS)

To send emails directly from the browser without opening a mail client:

1. Create a free account at [emailjs.com](https://emailjs.com)
2. Connect your email service (Gmail, Outlook, etc.) under **Email Services**
3. Create an **Email Template** using these variables:
   - `{{to_email}}` — recipient address
   - `{{event_title}}` — name of the event
   - `{{event_date}}` — formatted date
   - `{{event_location}}` — location
   - `{{personal_msg}}` — your message
4. Note your **Public Key**, **Service ID** and **Template ID**
5. In `index.html`, replace the `sendInviteEmails()` function with an EmailJS implementation

EmailJS free tier allows 200 emails/month. Paid plans start at $15/month.

---

## Sign-up link

Each invitation includes a link in the format:

```
https://your-vercel-url.vercel.app/?signup=EVENT_ID
```

When a recipient opens this link, the sign-up modal for that specific event opens automatically.
