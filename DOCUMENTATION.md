# Portfolio Documentation

## Overview

This repository contains a static personal portfolio website. It is built with plain HTML, CSS, and JavaScript and uses several vendor libraries (Bootstrap, AOS, GLightbox, Swiper, Isotope, etc.) for layout, animations and interactive features.

Purpose: Provide a simple, responsive, and easily-customizable portfolio site you can host on any static hosting service (GitHub Pages, Netlify, Vercel, S3, etc.).

## Quick preview

- Open `index.html` in a browser to view the site locally, or run a lightweight HTTP server (see "Run locally").
- Primary pages: `index.html`, `portfolio-details.html`, `service-details.html`, `starter-page.html`.

## Project structure (important files)

Root files
- `index.html` — main landing / portfolio page.
- `portfolio-details.html` — detail page template for portfolio items.
- `service-details.html` — a service details page.
- `starter-page.html` — sample starter layout.
- `Readme.md` / `Readme.txt` — existing notes.
- `DOCUMENTATION.md` — this file (project documentation).

Assets
- `assets/css/main.css` — primary stylesheet for the site.
- `assets/js/main.js` — primary JavaScript file where site behaviour (menu, lightbox init, AOS init, etc.) is implemented.
- `assets/scss/` — (optional) SCSS/notes if you prefer to author styles in SCSS first.
- `assets/img/portfolio/`, `assets/img/masonry-portfolio/`, `assets/img/testimonials/` — images used on the site.

Vendor libraries (pre-bundled under `assets/vendor/`)
- Bootstrap — grid & utilities
- AOS — scroll animations
- GLightbox — image lightbox
- Isotope & imagesLoaded — filtering and layout for portfolio
- Swiper — sliders (if used)

Forms
- `forms/contact.php` — server-side script for contact form (if you host on a PHP-capable server).

## How to run locally

Option A — Open directly
- Double-click `index.html` or open it in your browser. This works for static pages but some features (AJAX, fetch, or PHP contact form) may require a web server.

Option B — Start a simple HTTP server (recommended)

Use Python (works if you have Python installed):

```powershell
cd 'C:\Users\pc\Desktop\Websites\Portfolio'
python -m http.server 8000
# Open http://localhost:8000 in your browser
```

Or use Node's http-server (if you have Node installed):

```powershell
npm install -g http-server
cd 'C:\Users\pc\Desktop\Websites\Portfolio'
http-server -p 8000
# Open http://localhost:8000
```

If you use the contact form (`forms/contact.php`), host the site on a PHP-compatible server (Apache, Nginx + PHP-FPM, or use a platform that supports PHP). The contact form will not work when opened as a file:// page.

## How to customize

1. Text content & pages
- Edit `index.html` and the other `.html` pages to change section content, headings, and structure. Replace placeholder text (name, bio, skills) with your own information.

2. Portfolio items
- Images: add your images into `assets/img/portfolio/` (or `masonry-portfolio/` depending on layout).
- HTML: Update the portfolio item blocks in `index.html` (or the page that lists projects). Each item often links to `portfolio-details.html` — copy/duplicate `portfolio-details.html` for multiple projects and adjust the content per project.
- Filters: if the project uses Isotope, category/filter classes and data attributes control filtering. Keep those consistent when adding new items.

3. Styles
- Edit `assets/css/main.css` for style changes. If you prefer SCSS, edit files under `assets/scss/` (if present) and compile them into `main.css` using your preferred toolchain.

4. Scripts & behavior
- `assets/js/main.js` contains initialization code for vendor libraries (AOS.init(), GLightbox, Swiper, Isotope). Modify this file to change animation timings, lightbox selectors, etc.

5. Header / Navigation
- Update navigation links in the header of `index.html`. Make sure link hrefs point to correct pages or anchors.

6. Favicons / meta
- Update `<head>` elements in `index.html` for title, meta description, and link to any favicons you want to use.

## Deployment

This is a static site (except the optional PHP contact backend). You can deploy it easily:

- GitHub Pages: Commit repository to a GitHub repo and enable Pages from the `main` branch (or `/docs` folder). If your site requires `forms/contact.php`, GitHub Pages does not support PHP — use Netlify Functions or another backend.
- Netlify / Vercel: Drag-and-drop the site folder or connect the repository. Both support redirects, headers, and functions if needed.
- Generic static host: Upload all files to your host or bucket (S3 + CloudFront). Ensure correct MIME types and that `index.html` is served as the root index.

## Contact form notes

- `forms/contact.php` expects a PHP environment. If you want to use a serverless contact endpoint instead, replace the form action with an API endpoint (Netlify Forms, Formspree, or a custom function) and update the frontend validation in `assets/js/main.js` if needed.

## Troubleshooting & common issues

- Missing images: ensure paths in HTML point to `assets/img/...` and that filenames (case) match exactly. On Windows case-insensitive may hide issues that appear on Linux hosts.
- Vendor scripts not loading: ensure the `<script>` tags in the HTML point to the correct `assets/vendor/...` files and load in the right order (for example, load Isotope after imagesLoaded when needed).
- Contact form not working locally: PHP scripts require a server. Use a local PHP server: `php -S localhost:8000` from the project directory.
- CSS changes not visible: clear browser cache or disable caching while developing (DevTools -> Network -> Disable cache).

## Small technical contract

- Inputs: plain HTML/CSS/JS files and assets located in the repository.
- Outputs: a static, responsive portfolio website served by any static webserver.
- Error modes: missing assets, incorrect paths, or running PHP forms without a PHP server.
- Success criteria: site loads locally, pages render responsively, images and vendor behaviors (animations, lightbox) work.

## Edge cases and recommendations

- If you plan to add many projects, consider creating a small JSON data file (e.g., `data/projects.json`) and load items via JavaScript to reduce HTML duplication.
- Use optimized images (WebP or compressed JPEG) to improve load times.
- Test on multiple devices and browsers (Chrome, Firefox, Edge, Safari mobile) for compatibility.

## Credits & licenses

- Vendor libraries included in `assets/vendor/` are third-party. Check each library's license for compliance (Bootstrap - MIT, AOS - MIT, GLightbox - MIT, Swiper - MIT, etc.).
- If you want a repository license (recommended), add a `LICENSE` file (MIT or whichever you prefer).

## Next steps & how I can help

- I can update the root `Readme.md` to point to this `DOCUMENTATION.md` and add a short project summary.
- I can also produce a short `CONTRIBUTING.md`, add a `LICENSE` file, or convert the site to use a JSON-driven project list.

---

If you'd like, tell me what name, bio, and contact details you'd like added into the sample pages and I can patch the HTML for you. If you want the root `Readme.md` replaced/updated to reference this documentation, say so and I will update it next.