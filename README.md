# Clean & Co. — House Cleaning Service Website

A production-ready static website for **Clean & Co.**, a premium home cleaning and services company serving the Greater Los Angeles area.

---

## Pages

| File | URL | Purpose |
|---|---|---|
| `index.html` | `/` | Homepage — hero, services grid, trust strip, Airbnb focus, testimonials |
| `pricing.html` | `/pricing.html` | Transparent flat-rate pricing for all services and packages |
| `portfolio.html` | `/portfolio.html` | Filterable gallery of before/after work and photography |
| `meet-the-experts.html` | `/meet-the-experts.html` | Team bios and company values |
| `contact.html` | `/contact.html` | Full contact form with service dropdown, date picker, and info sidebar |

---

## Shared Files

| File | Purpose |
|---|---|
| `style.css` | Shared stylesheet — CSS variables, navbar, footer, typography, utilities |
| `logo.png` | Brand logo — used in navbar, hero, and footer on every page |

---

## Deploying to GitHub Pages

### Step 1 — Create the repository

1. Go to [github.com](https://github.com) and create a new repository named **`clean_and_co`**
2. Leave it public; do **not** initialize with a README

### Step 2 — Push the files

```bash
cd /path/to/clean_and_co
git init
git add .
git commit -m "Initial deploy: Clean & Co. website"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/clean_and_co.git
git push -u origin main
```

### Step 3 — Enable GitHub Pages

1. Go to your repo → **Settings → Pages**
2. Under **Source**, choose **Deploy from a branch**
3. Branch: `main`, folder: `/ (root)` → **Save**

Your site goes live at:
```
https://YOUR_USERNAME.github.io/clean_and_co/
```

Typically live within 1–2 minutes. A green checkmark appears in Pages settings when ready.

---

## Customizing Content

### Colors

All brand colors are CSS custom properties in `style.css`:

```css
:root {
  --primary:      #536F6F;   /* Main slate-teal background */
  --primary-dark: #3d5454;   /* Navbar scrolled, footer */
  --cream:        #F2EDE4;   /* Text, buttons, accents */
}
```

Change `--primary` and `--cream` to instantly retheme the entire site.

### Logo

The logo image is `logo.png` in the root folder. Replace it with any PNG/JPG and all pages will update automatically. The image is used at:
- `40px` height in the navbar
- `min(520px, 88vw)` width in the hero
- `44px` height in the footer

### Text & Placeholders

Search for these values to update:

| Placeholder | Location |
|---|---|
| `(555) 000-0000` | All pages — navbar, footer, contact.html |
| `hello@cleanandco.com` | All pages — footer, contact.html |
| `Alex Rivera` / `Jordan Lee` | meet-the-experts.html |
| Testimonial names/text | index.html `#testimonials` |
| Airbnb stats (500+, 4.97…) | index.html `#airbnb` |

### Team Headshots

In `meet-the-experts.html`, look for the `<!-- TODO -->` comments above each `.team-avatar`. Replace the initials placeholder with a real `<img>` tag:

```html
<img src="alex-rivera.jpg" alt="Alex Rivera"
     style="width:100%;height:100%;object-fit:cover;border-radius:50%;">
```

### Portfolio Photos

In `portfolio.html`, each `.gallery-placeholder` div has a `<!-- TODO -->` comment above it. Replace the placeholder with:

```html
<img src="photos/your-photo.jpg" alt="Description"
     style="width:100%;height:100%;object-fit:cover;">
```

Remove the `.gallery-placeholder` wrapper once real images are in place.

### Google Maps

In `contact.html`, find the `<!-- TODO: Replace with real Google Maps embed -->` comment and replace the `.map-placeholder` div with an `<iframe>` embed from Google Maps.

### Contact Form Backend

The form currently shows a client-side thank-you only. To receive real submissions:

- **Formspree** — add `action="https://formspree.io/f/YOUR_ID" method="POST"` to the `<form>`
- **Netlify Forms** — add the `netlify` attribute to `<form>` (if hosting on Netlify)
- **EmailJS** — call their SDK in the form's submit handler

---

## File Structure

```
clean_and_co/
├── index.html              # Homepage
├── pricing.html            # Pricing page
├── portfolio.html          # Gallery / portfolio
├── meet-the-experts.html   # Team page
├── contact.html            # Contact & booking form
├── style.css               # Shared styles (all pages link to this)
├── logo.png                # Brand logo
└── README.md               # This file
```

No build step required. Open any `.html` file directly in a browser to preview locally.
