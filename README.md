# Pathirana Gems — Website Guide

A responsive, luxury e-commerce website for **Pathirana Gems**, tailored for Australian customers (Melbourne & Australia-wide) with pricing in **AUD**.

## Business Details Configured
- **Name:** Pathirana Gems
- **Address:** 48 Hansel Ave, Officer VIC 3809, Australia
- **Phone & WhatsApp:** +61 426 771 709
- **Currency:** AUD (`en-AU`)

## File Structure
- `index.html` — Home page (Hero, Ceylon-to-Melbourne intro, Cut vs. Raw links, Featured Stones, Origin & Authenticity, Australian CTA)
- `cut-gemstones.html` — Cut & Polished Sri Lankan Gemstones shop with search, type/cut/price filters, sort, quick-view spec modal, Bag drawer, and WhatsApp enquiry
- `raw-gemstones.html` — Raw & Uncut Sri Lankan Gemstones gallery, lightbox preview, and HTML5 video showcase
- `about.html` — Pathirana family story (Sri Lanka sourcing + Melbourne operations)
- `contact.html` — Contact details, Google Maps embed, enquiry form, and WhatsApp integration
- `assets/media/cut/` — Real Cut & Polished gemstone photographs (`PG-CUT-001` to `PG-CUT-010`)
- `assets/media/raw/` — Real Raw & Uncut gemstone photographs and supplied `.mp4` video (`PG-RAW-001` to `PG-RAW-003`, `PG-VID-001`)
- `assets/js/catalog.js` — **Single file to manage all product listings, prices, images, and videos**
- `assets/js/app.js` — Cart/bag, filters, quick-view modal, lightbox, and form logic
- `assets/css/styles.css` — Dark navy, white/ivory, champagne gold, and earthy sandstone theme

## How to Add Your Supplied Raw Gemstone Images & Videos
1. Copy your raw gemstone `.jpg` / `.webp` / `.png` photos and `.mp4` videos into `assets/media/raw/`.
2. Open `assets/js/catalog.js` and edit `window.RAW_GEMSTONES`:
   - Set `image` and `gallery` to your photo paths (e.g., `'assets/media/raw/sapphire-rough-1.jpg'`).
   - Set `videoSrc` to your `.mp4` video path (e.g., `'assets/media/raw/raw-sapphire-01.mp4'`) and `videoPoster` to a still photo.

## How to Manage Cut & Polished Gemstones
Open `assets/js/catalog.js` and add, edit, or remove entries in `window.CUT_GEMSTONES`. Each stone automatically renders in `cut-gemstones.html` (and on `index.html` when `featured: true`), updates filter dropdowns, and supports AUD pricing and WhatsApp pre-filled enquiries.
