# 🏎️ Porsche DNA — Landing Page

A simple and responsive Porsche-themed landing page built with pure **HTML5** and **CSS3**. No JavaScript frameworks, no CSS frameworks — just clean, native web code.

🔗 **Live Demo:** [whyporsche.netlify.app](https://whyporsche.netlify.app/)

---

## 🖼️ Preview
![Preview](preview.png)

---

## 🗂️ Project Structure

```
porschelandingpage/
├── index.html
├── css/
│   └── styles.css
├── image/
│   ├── heroporsche.jpg
│   ├── porsche1.jpg
│   ├── porsche2.jpg
│   ├── gallery1.jpg
│   ├── gallery2.jpg
│   ├── gallery3.jpg
│   └── gallery4.jpg
├── fontawesome/
│   ├── css/
│   └── webfonts/
└── README.md
```

---

## 📄 Page Sections

| Section | Description |
|---------|-------------|
| **Navbar** | Sticky top nav with hamburger menu for mobile |
| **Hero** | Full-screen background image with headline & CTA button |
| **About** | Two-column layout with images and brand description |
| **Why Porsche?** | 4-item icon grid: Performance, Design, Innovation, Experience |
| **Gallery** | 4-photo responsive image grid with hover zoom effect |
| **Contact** | Social media links (Facebook, Twitter, Instagram, LinkedIn) |
| **Footer** | Multi-column footer with links and copyright |

---

## ✨ Features

- ✅ Sticky navbar with smooth scroll
- ✅ CSS-only hamburger menu (no JavaScript)
- ✅ Full-screen hero with parallax-style `background-attachment: fixed`
- ✅ Dark overlay on hero using `::before` pseudo-element
- ✅ Responsive layout — desktop, tablet, and mobile
- ✅ Gallery hover zoom effect (`transform: scale`)
- ✅ FontAwesome icons (locally hosted, no CDN needed)

---

## 🎨 Color Palette

| Variable | Hex | Usage |
|----------|-----|-------|
| `--darkblue` | `#06122c` | Page background, footer |
| `--darkred` | `#d90501` | Navbar, headings, accents, buttons |
| `--white` | `#eeeeee` | Body text, nav links |

---

## 🛠️ Tech Stack

| Technology | Usage |
|------------|-------|
| HTML5 | Semantic page structure |
| CSS3 | Styling, layout, animations |
| CSS Flexbox | Navbar, about section, gallery, footer |
| CSS Variables | Consistent color theming |
| FontAwesome 6 | Icons (locally hosted) |
| Netlify | Deployment & hosting |

> ⚠️ **Zero JavaScript** — the hamburger menu uses a CSS-only checkbox toggle trick.

---

## 📱 Responsive Breakpoints

| Breakpoint | Width | Changes |
|------------|-------|---------|
| Desktop | `> 768px` | Full layout, 4-column gallery, horizontal navbar |
| Tablet | `≤ 768px` | Hamburger menu, 2-column gallery & Why section, stacked about |
| Mobile | `≤ 481px` | Single-column gallery, Why section, and footer |

---

## 📄 License

This project is built for **educational and portfolio purposes only.**

The Porsche name, logo, and imagery are trademarks of **Porsche AG**. This project is **not affiliated with or endorsed by Porsche AG**.

---

## 👤 Author

Made with ❤️ by **Alip Saefulloh**

---

> *"In the beginning I looked around and, not finding the automobile of my dreams, decided to build it myself."*
> — **Ferry Porsche**
