# Meridian Dental Studio — Single-Page Demo Website

A responsive, zero-booking-form single-page landing website built as a modern dental clinic concept demo using **Midnight Navy (`#0B1F3A`)**, **Crisp White (`#FFFFFF`)**, and **Soft Teal (`#1FB2AA` / `#2DD4BF`)**.

> **Note:** All clinic names, doctor profiles, addresses, phone numbers, consultation fees, and images are fictional demo placeholders. Replace them with verified clinic data before going live.

## Included Files

- `index.html` — Complete self-contained landing page (HTML, inline CSS, inline JS, and compressed base64-embedded imagery). Ready to deploy directly with zero build step.
- `README.md` — Project overview, customization guide, and deployment instructions.

## Features

- **No booking form:** Direct Call, Copy-to-Clipboard, and pre-filled WhatsApp quick actions across the navbar, concern guide, modals, branch cards, and mobile sticky footer.
- **Live Branch Open/Closed Status:** Dynamic browser-time status badge for both Adyar and Anna Nagar demo branches.
- **Filterable Treatments + Detail Modal:** 8 clinical specialties filterable by category (`Cosmetic`, `Restorative`, `Surgical`, `Preventive`) with modal care steps and WhatsApp inquiry links.
- **Interactive Before / After Smile Comparison Slider:** Drag, touch, snap buttons, and keyboard arrow support with aligned demo imagery.
- **Interactive Tooth-Concern Guide:** Symptom/goal selector + urgency toggle that outputs a tailored starting pathway, home-care tip, and pre-filled WhatsApp message.
- **Clinic Tech & Sterilization Showcase:** Tabbed showcase for 3D Intraoral Scanning, Class-B Autoclave Sterilization (4-step cycle), and Low-Dose CBCT Imaging.
- **Smart Searchable FAQ:** Live keyword search, category pills, smooth accordion, and empty-state reset.

## Tech Stack

- HTML5, Vanilla JavaScript (ES6+), CSS3
- Tailwind CSS (`3.4.17` via CDN)
- Lucide Icons (`0.460.0` via CDN)
- Google Fonts (`Inter`)

## Customization Checklist Before Going Live

Open `index.html` and search for these constants inside the `<script>` tag and HTML markup:

1. **Brand & Copy:** Replace `Meridian Dental Studio` and demo notice text in the navbar, hero, and footer.
2. **Phone & WhatsApp Numbers:** Replace `+91 44 0000 1200`, `+91 44 0000 1400`, `919000012000`, and `919000014000` with verified clinic numbers.
3. **Branches & Hours (`BRANCHES` array):** Update exact NAP (Name, Address, Phone), landmarks, and `schedule` open/close minutes so live status badges match Google Business Profile.
4. **Team & Fees:** Replace placeholder doctors (`Dr. Ananya Raghavan`, etc.), consultation fee (`₹400`), and sample hero stats (`12+`, `2`, etc.).
5. **Images:** Replace the base64 data URIs with real clinic photography (recommended: WebP/JPEG compressed under 250 KB each) and remove the AI-demo disclaimers once real clinical photos are approved.
6. **Production Tailwind (Optional):** Swap the `cdn.tailwindcss.com` script for a compiled CSS build (PostCSS / Tailwind CLI) for best production performance and Lighthouse scores.

## Deployment

### Vercel (Recommended)
1. Push `index.html` and `README.md` to a GitHub repository (or upload via Vercel CLI: `npx vercel`).
2. Leave the **Build Command** and **Output Directory** blank (static HTML site).
3. Connect a custom `.com` domain via DNS `A` / `CNAME` records.

### Local Preview
Open `index.html` directly in any modern browser, or run:
```bash
python3 -m http.server 8000
```
Then visit `http://localhost:8000`.
