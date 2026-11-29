# Ops Command Desk: brief for "Site design from command center"

This file is a handoff from the Ops Command Desk build chat. It says what the app is, how it looks and where everything lives, so a website can match it and later connect to it.

## What it is

Ops Command Desk is the command center Koen uses to run operations (Jersey Mike's stores) and to consult on business operations. It is one app with three versions:

- **Desktop app** (Windows, Mac and Linux), built with Electron.
- **Phone/web version:** a PWA set up for iPhone 14, at https://kgamboe107.github.io/Kgamboe107/
- **Code:** GitHub `Kgamboe107/Kgamboe107`, branch `master`, version **1.27.0** as of this brief. Releases are at https://github.com/Kgamboe107/Kgamboe107/releases

It uses vanilla JavaScript with no framework, so it opens without a build step.

## What it covers

**Business units**
- Dashboard with clickable KPIs.
- Financials, purchases and food cost, operations and labor %, marketing, and SMG guest scores and audits.
- Personnel, trading risk, research, compliance and legal risk.

**Personal units**
- Spending, with receipt photos read by OCR.
- Net worth, charitable giving and 1099 work.
- Work & Pay: pay per labor hour, labor %, burnout checks and the 168-hour week.
- Taxes and the CPA packet.

**Shared across both**
- Reporting periods: day, week, month, quarter, year, fiscal year.
- Targets and a printable weekly KPI review.
- A calendar, in the Everything view.
- Bank and payments imports: Cash App, Venmo, PayPal, banks, Plaid, Square, Stripe.
- An AI assistant and a help tour.

Business and personal P&L are linked: the owner's share of business profit flows into their personal P&L.

**Accounts**
- Sign-up requires the admin to approve it with a 6-digit code.
- Data syncs across devices through Supabase and is encrypted on the device before it leaves.

## Look and feel (match this on the site)

**Overall style:** liquid glass. That means frosted, translucent cards with soft edge highlights over a slowly moving, blurred color backdrop, with light and dark themes. The newest pieces, from 1.27:
- an animated "liquid" backdrop of drifting color blobs and thin light streaks;
- a gliding neon-purple highlight in the sidebar;
- micro-interactions: glowing field icons, a shake on errors, a spinner on buttons.

**Font:** Inter. Monospace text uses ui-monospace / SF Mono.

**Colors**

| Token | Light | Dark |
|---|---|---|
| Background | `#f5f6fa` (glass theme `#ece7e1`) | `#07090f` |
| Panel | `#ffffff` | `#0f131d` |
| Accent | `#4f46e5` | `#8183ff` |
| Accent 2 | `#8b5cf6` | `#a78bfa` |
| Brand gradient | `linear-gradient(135deg, #6366f1, #8b5cf6 55%, #d946ef)` | same |
| Liquid backdrop blobs | indigo `#6366f1`, violet `#a855f7`, cyan `#22d3ee`, pink `#ec4899` | same |

**Glass surfaces:**
- light: `rgba(255,255,255,.5–.82)` with a `rgba(30,41,59,.08)` hairline;
- dark: `rgba(255,255,255,.03–.10)` with a `rgba(255,255,255,.12)` edge;
- both: `backdrop-filter: blur(30px) saturate(1.8)`.

**Shape:** cards use a 14–28 px radius, buttons and inputs 12–14 px, and the logo mark is a gradient "OC" tile with an 11 px radius.

**Motion:** a spring easing, `cubic-bezier(.34,1.56,.64,1)`, for little bounces, and `cubic-bezier(.2,.8,.2,1)` for slides. Always honor `prefers-reduced-motion`.

The reference CSS is in `css/app.css`. The sections to read are "Opening page v2" and "Neon sidebar", near the end of the file.

## Plan connecting the site to the command center (2.0 idea, not built yet)

Website contact form → ticket in the Ops Command Desk dashboard → AI summary, urgency and draft reply → pipeline board (New → Triaged → Replied → Proposal → Won / Resolved) → reply-time stats for case studies.

Suggested route:
1. The contact form posts to a Supabase Edge Function. It needs spam protection: a honeypot field, a rate limit and an optional captcha.
2. The function stores the message, encrypted, in a tickets table, and the app shows it as a ticket.
3. Alternatively, n8n can be the go-between (form → n8n → dashboard and an email alert).

Design the site's contact form so it's ready for this: name, email, business, what they need, urgency, and a consent line.

## Other references

`skills-library/design/` in the repo holds five design skills that aren't switched on: UI/UX Pro Max, Impeccable, Taste Skill, Frontend Slides and Diagram Design. Copy one into `.claude/skills/` to use it.
