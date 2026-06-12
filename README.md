# JL Bakery — Website

Production implementation of the JL Bakery design (claude.ai/design handoff).

## Run it
Open `index.html` in any browser. For best results (the Google Maps embeds and
fonts need internet), serve the folder:

    npx serve .        # or: python3 -m http.server

Then visit http://localhost:3000 (or :8000).

## Structure
- `index.html` — the entire site: 9 pages switched by URL hash
  (#home #menu #custom-cakes #order #catering #our-story #visit #blog #contact),
  all CSS, and all JS in one clean, commented file.
- `assets/` — logo, product photos, cake photos, and the background video.

## What's inside
- Shared muted, looping video background on every page with warm cream overlay
- Cart with live nav badge, persisted in localStorage across reloads/tabs
- Menu category tabs with dietary tags
- Order page: pickup/delivery toggle, running total, WhatsApp checkout
  to (+233) 20 261 9086
- Custom cake request, catering inquiry, and contact forms — all via WhatsApp
- Count-up stats, steam animation, auto-rotating testimonials (7s),
  mobile slide-in menu, sticky mobile order bar, floating WhatsApp button
- Responsive to mobile, keyboard focus styles, prefers-reduced-motion respected

Cake photos are openly licensed from Wikimedia Commons (CC BY-SA, credited in the footer).
