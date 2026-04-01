# ★ StarBlue Technologies — Website

**Your Partner in Digital Transformation**
Email: info@starbluetech.com

---

## 📁 Project Structure

```
starblue/
├── index.html          ← Main website file
├── css/
│   └── style.css       ← All styles (milky white + royal blue theme)
├── js/
│   └── main.js         ← Animations, counters, form handling
└── README.md           ← This file
```

---

## 🖥️ Tech Stack

| Tech | Purpose |
|---|---|
| HTML5 | Structure & content |
| CSS3 | Styling, animations, responsive design |
| Vanilla JavaScript | Interactivity, counters, scroll effects |
| Google Fonts (Sora + DM Sans) | Typography |
| Font Awesome 6 | Icons |

> **No Node.js or npm required!** This is a pure HTML/CSS/JS site — just open in browser.

---

## ⚡ Option 1 — Run Instantly (No Setup)

1. **Unzip** the project folder
2. **Double-click** `index.html`
3. Opens directly in your browser ✅

That's it! The site loads external fonts & icons via CDN — make sure you have internet.

---

## 🌐 Option 2 — Run with Local Server (Recommended for Dev)

Using a local server prevents CORS issues and simulates real hosting.

### Using VS Code (easiest)
1. Install **VS Code**: https://code.visualstudio.com/
2. Install extension: **Live Server** (by Ritwick Dey)
3. Open the `starblue/` folder in VS Code
4. Right-click `index.html` → **"Open with Live Server"**
5. Site opens at `http://localhost:5500` with auto-reload ✅

### Using Node.js + http-server
```bash
# Step 1: Install Node.js from https://nodejs.org (LTS version)

# Step 2: Install http-server globally
npm install -g http-server

# Step 3: Navigate to project folder
cd path/to/starblue

# Step 4: Start server
http-server -p 3000

# Step 5: Open browser
# → http://localhost:3000
```

### Using Python (if installed)
```bash
cd path/to/starblue

# Python 3
python -m http.server 3000

# Open: http://localhost:3000
```

---

## 🚀 Deploy the Project

### Option A — Netlify (FREE, easiest — recommended)
1. Go to https://netlify.com → Sign up free
2. Click **"Add new site" → "Deploy manually"**
3. **Drag and drop** the entire `starblue/` folder
4. ✅ Live in 30 seconds! You get a URL like `starblue-tech.netlify.app`
5. **Custom domain**: Go to Site Settings → Domain Management → Add `starbluetech.com`

### Option B — Vercel (FREE)
```bash
# Install Vercel CLI
npm install -g vercel

# Navigate to project
cd path/to/starblue

# Deploy
vercel

# Follow prompts → get live URL instantly
```

### Option C — GitHub Pages (FREE)
1. Create a GitHub account → New repository named `starblue`
2. Upload all files (index.html, css/, js/)
3. Go to repo **Settings → Pages**
4. Source: `main` branch → `/root`
5. ✅ Live at `yourusername.github.io/starblue`

### Option D — Shared Hosting (cPanel)
1. Login to your hosting cPanel
2. Open **File Manager** → `public_html/`
3. Upload all files from `starblue/` folder
4. ✅ Your domain now shows the website

### Option E — VPS / Cloud Server
```bash
# Install Nginx
sudo apt update && sudo apt install nginx -y

# Copy files
sudo cp -r starblue/* /var/www/html/

# Restart Nginx
sudo systemctl restart nginx

# Site live at your server IP / domain
```

---

## 🎨 Customization Guide

### Colors
Edit `css/style.css` — top section `:root { }`:
```css
--royal-blue: #1a3fcc;   /* Main blue */
--milky: #f8f9ff;         /* Background */
--accent-gold: #f5a623;   /* Star & highlights */
--accent-cyan: #00c4e8;   /* Gradient accent */
```

### Update Company Info
In `index.html`, search & replace:
- `info@starbluetech.com` → your real email
- Phone, address, social media links in the Contact section

### Add Real Images (Portfolio)
Replace the gradient `.portfolio-card` backgrounds in `css/style.css`:
```css
.pc1 {
  background: url('../images/project1.jpg') center/cover;
}
```

### Contact Form (Make It Work)
The form currently shows a success message (frontend only). To receive emails:
1. **Formspree** (free): Go to https://formspree.io → create form → get endpoint
2. Update form in `index.html`:
```html
<form action="https://formspree.io/f/YOUR_ID" method="POST">
```

---

## 📱 Features

- ✅ Fully responsive (mobile, tablet, desktop)
- ✅ Smooth scroll animations
- ✅ Animated number counters
- ✅ Sticky navbar with scroll effect
- ✅ Floating card animations
- ✅ Parallax hero orb effect
- ✅ Marquee ticker strip
- ✅ Contact form with success state
- ✅ Royal Blue + Milky White theme
- ✅ SEO-friendly HTML structure

---

## 📬 Support

Email: info@starbluetech.com

---

*Built for StarBlue Technologies © 2025*
