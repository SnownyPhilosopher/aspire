# Aspire — Professional Business Website

A fully static, multi-page corporate website for **Aspire**, a firm specialising in real estate advisory, general supply & logistics, and management consultancy.

**No build step required. Open `index.html` directly in any browser.**

---

## 📁 Project Structure

```
aspire/
├── index.html          # Home page
├── about.html          # About page
├── services.html       # Services page
├── contact.html        # Contact page
├── css/
│   └── style.css       # All styles (design system, components, responsive)
├── js/
│   └── main.js         # All interactivity (carousel, forms, animations, etc.)
├── robots.txt          # SEO crawl directives
├── sitemap.xml         # XML sitemap for search engines
└── README.md           # This file
```

---

## 🚀 GitHub Pages Deployment

1. **Create a new GitHub repository** (e.g. `aspire`)
2. **Push all files** to the `main` branch:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/<username>/aspire.git
   git push -u origin main
   ```
3. **Enable GitHub Pages:**
   - Go to your repository → **Settings** → **Pages**
   - Under *Source*, select **Deploy from a branch**
   - Choose **main** branch, **/ (root)** folder
   - Click **Save**
4. **Access your site** at:
   ```
   https://<username>.github.io/aspire/
   ```
5. **Update `robots.txt` and `sitemap.xml`** to replace `yourusername` with your actual GitHub username.

---

## ✨ Features

- **4-page site:** Home, About, Services, Contact
- **Sticky header** — transparent on load, white with shadow on scroll
- **Mobile hamburger menu** with animated slide-in overlay
- **Auto-playing portfolio carousel** with swipe support, dot navigation, pause on hover
- **Scroll-triggered animations** via Intersection Observer
- **Animated counters** (stats section)
- **Form validation** with inline error messages and success toast notification
- **Back-to-top button** (appears after 400px scroll)
- **Fully responsive** — mobile, tablet, desktop

## 🎨 Tech Stack

- Pure HTML5, CSS3, Vanilla JavaScript
- Google Fonts: Poppins + DM Sans
- Font Awesome 6 (CDN)
- Zero npm packages, zero build tools

---

*Built for Aspire Group. Ready to deploy.*
