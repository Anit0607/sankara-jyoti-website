# Sankara Jyoti Eye Institute — Website

Modern, fast, SEO-ready static website for Sankara Jyoti Eye Institute
(New Town & Khardah, Kolkata). Built as plain HTML + CSS + vanilla JS — no build step.

## 🔗 Live preview
After enabling GitHub Pages: `https://<your-username>.github.io/sankara-jyoti-website/`

## 📂 Structure
```
index.html              Home
about.html              About + doctors (E-E-A-T)
contact.html            Appointment form + maps
services/               Service pages (cataract = template)
locations/              Branch pages (LocalBusiness schema)
blog/                   Patient education (index + posts/)
assets/css/styles.css   Design system + components
assets/js/main.js       Nav, slider, accordion, reveal, count-up
docs/                   PRD + Design System (build blueprint)
sitemap.xml, robots.txt, 404.html
```

## ✅ Status
Built: Home, Cataract, Contact, About, New Town, Khardah, Blog index + sample post.
To do (copy from `services/cataract.html`): glaucoma, diabetic-retinopathy, comprehensive-eye-care.

## ⚙️ Before going live
- Fill placeholders marked `[ ... ]`: branch addresses, PIN, geo coordinates, doctor details.
- Set the appointment form action in `contact.html` (Formspree / Google Form).
- Replace icon placeholders with real photos.
- For the custom domain, see GitHub Pages settings + add a `CNAME` file.

## 🛠️ Run locally
Any static server, e.g.: `npx serve .`  then open the shown URL.

🤖 Scaffolded with Claude Code.
