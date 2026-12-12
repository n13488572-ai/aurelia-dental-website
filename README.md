# Aurelia Dental Studio — Website Project

A responsive, multi-page dental clinic website concept built with **HTML, CSS and vanilla JavaScript**. It is suitable for static hosting with GitHub Pages.

## Pages included

- `index.html` — homepage and service overview
- `about.html` — clinic story, values and FAQs
- `services.html` — six dental service categories
- `team.html` — team profile layout with fictional sample profiles
- `contact.html` — sample location, contact details and opening hours (no contact form)
- `404.html` — custom not-found page

## Features

- Responsive desktop, tablet and mobile layouts
- Sticky navigation and mobile menu
- Current-page navigation state
- Scroll reveal effects with reduced-motion support
- FAQ accordions using native HTML details elements
- Click-to-call, email and map-area links
- Custom SVG brand mark and original illustration assets
- No backend, database, booking system or contact form

## Preview locally

You can open `index.html` directly in a browser. For a local server, open a terminal in this folder and run:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Publish with GitHub Pages

1. Create a new GitHub repository.
2. Extract this ZIP and upload the contents of the `aurelia-dental` folder to the repository root (the `index.html` file should be at the root, not inside another nested folder).
3. Open the repository's **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)` folder, then save.
6. After GitHub Pages publishes the site, open the URL shown in the Pages settings.

All page links are relative, so the site works from a GitHub Pages project URL as well as a custom domain.

## Replace before using for a real clinic

This is a demonstration website. **Aurelia Dental Studio**, the team names, roles, sample address, telephone number, email address and opening hours are placeholders. Update them with the clinic's real, verified and approved information before publishing as a real clinic website. In particular:

- Replace the sample clinic brand and logo if needed.
- Replace sample contact details in the footer and `contact.html`.
- Replace fictional staff profiles with verified biographies and approved photos.
- Confirm the actual services, hours and location.
- Review all clinical wording with a qualified dental professional.

The site uses Google Fonts when an internet connection is available; system sans-serif fallbacks are included. There are no remote stock-photo dependencies: the decorative clinic scenes and logo are local SVG assets.

## Visual refresh

The interface includes a glass-style sticky header that becomes more opaque and softly shadowed while scrolling, pill-shaped primary buttons, refined spacing, rounded content cards, and updated hover/focus states. These refinements are in `assets/css/refresh.css`, which is loaded after the base stylesheet on every page.
