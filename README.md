# Meridian Help Center — Knowledge Base & Customer Email Kit

A front-end portfolio project: a self-service knowledge base homepage plus a
three-part customer support email sequence, built for a fictional telecom
support team ("Meridian Telecom"). Built to practice writing clear,
benefit-led customer-facing content and translating it into clean, responsive
HTML/CSS — the same skills used for chat and email support communication.

**Live preview:** open `index.html` in a browser, or publish this repo with
GitHub Pages (Settings → Pages → deploy from `main`).

## What's inside

```
meridian-helpcenter/
├── index.html              # Knowledge base homepage
├── styles.css               # Shared stylesheet
└── emails/
    ├── 01-ticket-confirmation.html   # Sent when a support ticket opens
    ├── 02-resolution-update.html     # Sent when an issue is resolved
    └── 03-csat-survey.html           # Post-resolution satisfaction survey
```

## Why these two pieces together

Customer support communication happens on two surfaces: a place customers go
to help themselves (the knowledge base), and messages that follow up when
they can't. This project pairs both:

- **Knowledge base homepage** — categorized articles, a ticket-style search,
  and a "recently updated" list, so a customer can self-serve before ever
  opening a ticket.
- **Email sequence** — three transactional emails that mirror a real support
  lifecycle: ticket opened → issue resolved → satisfaction check-in. Each one
  is written benefit-led (what changed for the customer, and what to expect
  next) rather than just a status update.

## Design notes

- **Signature device:** every article and email carries a monospaced
  ticket-style reference code (e.g. `KB-014`, `MT-10432`) — a small detail
  that mirrors how real support systems make conversations traceable across
  channels.
- **Palette:** paper-white background, deep navy text, a muted teal for
  "resolved" states and a warm amber for "open/escalated" states — chosen to
  read as calm and operational rather than decorative.
- **Type:** Space Grotesk for headings, IBM Plex Sans for body copy, IBM Plex
  Mono for reference codes and data — a technical-but-approachable pairing
  suited to a support tool.
- **Email markup:** the three templates use table-based layout with inline
  styles, following standard HTML-email practice for client compatibility
  (Outlook, Gmail, Apple Mail).

## Tech

Plain HTML5 and CSS3 — no build step, no framework. Fonts loaded from Google
Fonts; everything else is self-contained so the project runs by opening the
file directly.

## Note

This is a sample project built to demonstrate front-end and customer
communication skills. "Meridian Telecom," all names, ticket numbers, and
statistics shown are placeholders for demonstration purposes only.
