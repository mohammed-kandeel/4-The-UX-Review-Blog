# ✍️ The UX Review Blog

A bold, opinionated blog landing page built with HTML5 and CSS3 using the **Neubrutalism** design style. Raw, unfiltered content about tech, design, and digital culture — no sugar-coating, just pure truth.

🌐 **Live Demo:** [mohammed-kandeel.github.io/4-The-UX-Review-Blog](https://mohammed-kandeel.github.io/4-The-UX-Review-Blog/)

---

## 🚀 Features

### 🎨 Neubrutalism Design Style
- Heavy black borders and bold `box-shadow` / `text-shadow` on every element
- Rotated badges and labels using `transform: rotate()`
- Solid colored geometric background shapes as decorative elements
- High-contrast color palette: black, yellow, red, blue, purple
- Hover effects with `translate` that simulate a "push" interaction

### 📄 Sections
- 🦸 **Hero** — Bold headline with animated background shapes and two CTA buttons
- 📰 **Latest Articles** — Article cards with NEW/HOT/VIRAL badges + Trending sidebar + Categories
- 👥 **Authors** — Meet the team cards with social links and role badges
- 🤝 **Community** — Join the rebellion CTA with testimonials from community members
- 🔻 **Footer** — Brand info, categories, and newsletter subscription form
- 🔗 **Navbar** — Fixed responsive navbar with hamburger mobile menu (CSS-only, no JS)

---

## 🛠️ Technologies Used

- **HTML5** — Semantic sections, `<blockquote>`, `<form>`, anchor-based mobile menu
- **CSS3** — Flexbox, CSS variables, media queries, transitions, pseudo-elements
- **CSS Features Highlighted:**
  - `box-shadow` — Neubrutalist offset shadows on cards, buttons, and inputs
  - `text-shadow` — Bold 3D effect on hero headline
  - `transform` — Rotate badges, translate hover effects
  - `::before` / `::after` — Button shadow layer, section title underline
  - `position: sticky` — Sidebar stays in view while scrolling
  - `position: fixed` — Navbar always visible
  - CSS-only mobile menu using `:target` pseudo-class (no JavaScript!)
  - `scroll-behavior: smooth` + `scroll-margin-top`
  - CSS custom properties (`--color-*` design tokens)
- **Google Fonts** — Exo font family
- **Two CSS files:**
  - `styles.css` — Component and section styles
  - `utilitys.css` — Responsive width utility classes (sm/md/lg/xl/xxl)

---

## 📁 Project Structure

```
The-UX-Review-Blog/
│
├── index.html
├── css/
│   ├── styles.css
│   └── utilitys.css
├── images/
│   ├── hero-img.webp
│   ├── user-engagement-2.webp
│   ├── guide-to-typography.webp
│   ├── anti-instagram.webp
│   ├── avatar-1.webp  →  avatar-6.webp
│   └── icons/
│       ├── rocket-solid-full.webp
│       ├── play-solid-full.webp
│       ├── burger-navbar-icon.webp
│       ├── heart-solid-full-red.webp
│       ├── twitter-brands-solid-full.webp
│       ├── linkedin-brands-solid-full.webp
│       ├── instagram-brands-solid-full.webp
│       └── ...more icons
│
└── README.md
```

---

## 🖥️ Sections Overview

### 1️⃣ Hero Section
- Trending badge with `rotate(-2deg)` and black background
- 3-line headline with red and blue accent colors + `text-shadow`
- Description in a white bordered box with `box-shadow`
- **Start Reading** (black) and **Watch Intro** (white) buttons with offset shadow effect
- Hero image rotated `2deg` with hover animation
- Decorative background shapes (black square, red diamond, blue rotated box)

### 2️⃣ Latest Articles
- 3 article cards with thumbnail, category tag, title, author, date, read time, and likes
- Card hover: lift effect + title color change per category (red / blue / purple)
- **Sidebar** with:
  - Trending topics ranked 01–03 with color-coded numbers
  - Color-coded category pills (Tech, Design, Culture, Opinion, Tutorials)
  - Sticky positioning on desktop

### 3️⃣ Authors
- 3 author cards on amber background with FOUNDER / LEAD / VIRAL role badges
- Cards color-coded: yellow, green, pink
- Social media icons (Twitter, LinkedIn, Instagram) with brand color hover effects

### 4️⃣ Community — Join the Rebellion
- 4 benefit items with colored icon boxes
- 3 testimonial cards from senior professionals
- Large black CTA button with rocket icon

### 5️⃣ Footer
- Brand logo with pen icon
- Categories list with hover color transition to yellow
- Newsletter email input with subscribe button
- Copyright bar with privacy/terms links

### 6️⃣ Navbar
- Fixed rounded navbar with white background
- Desktop: full nav links + "SUBSCRIBE NOW" pill button
- Mobile: hamburger icon → CSS-only slide-in menu using `:target` (zero JavaScript)

---

## ⚙️ CSS Concepts Used

| Concept | Usage |
|---------|-------|
| `box-shadow` | Offset shadows on all cards, buttons, inputs (Neubrutalism) |
| `text-shadow` | 3D effect on hero `<h1>` |
| `transform: rotate()` | Badges, labels, hero image tilt |
| `transform: translate()` | Hover "push" effect on buttons and cards |
| CSS Variables (`--color-*`) | Consistent design token system |
| `::before` pseudo-element | Button offset shadow layer, title underline bar |
| `position: sticky` | Sidebar in articles section |
| `position: fixed` | Persistent navbar |
| `:target` pseudo-class | CSS-only mobile menu open/close |
| Flexbox | Layout for all sections |
| Media queries | Responsive at 640px, 768px, 1024px, 1280px, 1536px |
| CSS transitions | Smooth hover effects on all interactive elements |
| `scroll-margin-top` | Offset section anchors for fixed navbar |

---

## ▶️ How to Run

No setup needed — open directly in any browser:

```bash
open index.html
```

Or double-click `index.html` from your file explorer.

---

## 🔮 Possible Future Improvements

- [ ] Add JavaScript for smoother mobile menu animations
- [ ] Implement dark mode toggle
- [ ] Add article filtering by category
- [ ] Make article cards link to full blog post pages
- [ ] Add newsletter subscription backend

---

## 👤 Author

**Mohammed Kandeel**  
🔗 [4-The-UX-Review-Blog](https://github.com/mohammed-kandeel/4-The-UX-Review-Blog)  
🌐 [Live Demo](https://mohammed-kandeel.github.io/4-The-UX-Review-Blog/)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
