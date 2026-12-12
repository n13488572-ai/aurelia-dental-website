# Aurelia Dental Studio — Redesigned Website

A complete multi-page dental clinic website concept built with plain HTML, CSS and vanilla JavaScript. It is ready for GitHub Pages and does not require a backend, build tool or database.

## Pages

- `index.html` — editorial homepage
- `about.html` — studio story and values
- `services.html` — service categories and treatment information
- `team.html` — people and example team roles
- `contact.html` — sample location, contact details and hours (no form)
- `404.html` — custom not-found page

## Features

- Responsive layouts for desktop, tablet and mobile
- Glass-effect sticky header that becomes more defined while scrolling
- Rounded pill buttons and understated hover states
- Mobile navigation with keyboard Escape support
- Accessible skip link, focus states and reduced-motion support
- Scroll reveal effects that respect reduced-motion preferences
- Custom local SVG brand mark and favicon
- No appointment booking, contact forms, backend or database
- Relative internal links; suitable for GitHub Pages project sites

## Preview locally

Open `index.html` directly in a browser, or run a simple local server from this folder:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Publish / update on GitHub Pages

1. Download and extract the ZIP.
2. Open the extracted project folder.
3. Upload the **contents** of this folder to the root of your existing `aurelia-dental-website` repository. Do not upload only the ZIP.
4. Keep the existing `.github/workflows` folder in your GitHub repository if you already created the Static HTML Pages workflow. This ZIP does not replace that workflow.
5. Commit the changes to the `main` branch. The existing GitHub Actions workflow should publish the updated site automatically.

The homepage file `index.html` must remain at the repository root.

## Photography and external assets

The photographs are loaded from Pexels image URLs, so they require an internet connection. The site code, styles, scripts and logo assets are included in this ZIP. Google Fonts are also loaded online, with system font fallbacks.

Photo sources used in the design (free Pexels photo pages):

- Marc Chemla — [Dental office reception](https://www.pexels.com/photo/modern-dental-office-in-beverly-hills-reception-area-38055772/)
- Andrea Piacquadio — [Dental professionals treating a patient](https://www.pexels.com/photo/dentists-treating-teeth-of-patient-in-modern-clinic-3881290/)
- Andrea Piacquadio — [Female dentist and patient](https://www.pexels.com/photo/female-dentist-treating-her-patient-3881325/)
- Gustavo Fring — [Dentist discussing a tooth model with a patient](https://www.pexels.com/photo/dentist-and-patient-4971498/)
- Emeric Kalil — [Dental office interior](https://www.pexels.com/photo/interior-of-a-dentist-office-7422520/)
- Tima Miroshnichenko — [Dentist consulting with a patient](https://www.pexels.com/photo/a-dentist-talking-to-her-patient-5355703/)
- Pavel Danilyuk — [Dental professionals discussing patient images](https://www.pexels.com/photo/dentist-sitting-and-working-6812510/)
- Kampus Production — [Smiling portrait](https://www.pexels.com/photo/portrait-of-a-woman-smiling-8171191/)

Photographs are illustrative stock photography and do not depict actual Aurelia employees or patients.

## Replace before real-world use

Aurelia Dental Studio is a fictional demonstration brand. Replace all sample address, telephone, email and opening-hour details with verified clinic information. The team page intentionally uses roles rather than invented employee names or qualifications. Replace these with approved biographies and real staff photographs. Review all clinical wording and service descriptions with a qualified dental professional.

The content is for website demonstration only, not medical advice.
