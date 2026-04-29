# Shifa Services — Website

Production website for **Shifa Services** — a counselling, psychotherapy, and family support practice.

🌐 **Live site:** https://shifaservices.com

---

## What's included

This is a static site built with HTML, CSS, and React (loaded from CDN — no build step required). All files in the project root are served as-is.

### Pages
- `index.html` — single-page app with Home, About, Services, Team, Workshops, FAQ, Contact
- `404.html` — custom not-found page

### Source
- `components.jsx` — shared UI (nav, hero, imagery, icons, footer, accordions, reveal)
- `data.jsx` — services, team, FAQs, testimonials data
- `page-home.jsx` — homepage sections
- `page-others.jsx` — About, Services, Team, Workshops, FAQ, Contact
- `tweaks-panel.jsx` — design-mode tweaks (palette, type, hero variant)
- `styles.css` — design system tokens, typography, layout

### SEO & social
- Full Open Graph + Twitter card meta
- JSON-LD structured data (`ProfessionalService` schema)
- `sitemap.xml`, `robots.txt`
- `og-image.jpg` (1200×630)

### Icons & manifest
- `favicon.svg`, `favicon.ico`
- `favicon-16x16.png`, `favicon-32x32.png`, `favicon-48x48.png`
- `apple-touch-icon.png` (180×180)
- `android-chrome-192x192.png`, `android-chrome-512x512.png`
- `site.webmanifest`

### GitHub Pages config
- `CNAME` — points the Pages site to `shifaservices.com`
- `.nojekyll` — disables Jekyll processing so all files (including those starting with `_`) are served

### Imagery
- `images/` — all photography used across the site (each image used exactly once)

---

## Deploying to GitHub Pages with a custom domain

### 1. Push to GitHub
Create a new repository (e.g. `shifa-services-website`) and push these files to the **`main`** branch.

```bash
git init
git add .
git commit -m "Initial site"
git branch -M main
git remote add origin git@github.com:YOUR_USERNAME/shifa-services-website.git
git push -u origin main
```

### 2. Enable Pages
In your repo on GitHub:
- **Settings → Pages**
- **Source:** Deploy from a branch
- **Branch:** `main` / `(root)`
- Click **Save**

GitHub will build and publish the site within a minute.

### 3. Connect the custom domain `shifaservices.com`
The `CNAME` file is already in place, so GitHub will pick up the domain automatically.

In your **DNS provider's settings** for `shifaservices.com`, add these records:

**For the apex domain (`shifaservices.com`):**
| Type  | Name | Value           |
|-------|------|-----------------|
| A     | @    | 185.199.108.153 |
| A     | @    | 185.199.109.153 |
| A     | @    | 185.199.110.153 |
| A     | @    | 185.199.111.153 |

**For the `www` subdomain (recommended):**
| Type  | Name | Value                       |
|-------|------|-----------------------------|
| CNAME | www  | YOUR_USERNAME.github.io     |

Replace `YOUR_USERNAME` with your GitHub username.

### 4. Enforce HTTPS
Back in **Settings → Pages**, wait until GitHub finishes provisioning the SSL certificate (can take up to 24 hours after DNS resolves), then check the **Enforce HTTPS** box.

### 5. Verify
Visit `https://shifaservices.com`. The green padlock confirms HTTPS is live.

---

## Editing content

### Update copy or services
- Page text lives inside the `.jsx` files (`page-home.jsx`, `page-others.jsx`).
- Service details, team bios, FAQs, and testimonials live in `data.jsx`.

### Update the contact email
The contact form opens the visitor's email client to `info@shifaservices.com`. To change this, search for `info@shifaservices.com` in `page-others.jsx` and replace.

### Replace images
All photos are in `/images/`. To swap one, drop a new file into the folder and update the filename in `components.jsx` (look for `IMG_SOURCES`).

---

## Local preview

Just open `index.html` in a browser, or run a tiny local server:

```bash
# Python 3
python3 -m http.server 8000

# Node
npx serve
```

Then visit `http://localhost:8000`.

---

## Notes

- **No build step.** React, ReactDOM, and Babel are loaded from `unpkg.com`. For production-grade speed you may eventually want to compile the JSX, but for a small marketing site this is fine.
- **Contact form uses `mailto:`.** It opens the visitor's default mail client. For guaranteed delivery, integrate a service like Formspree, Web3Forms, or Netlify Forms (one-line replacement of the form's submit handler).
- **`.nojekyll`** must be present in the root or GitHub Pages will hide files starting with `_`.
