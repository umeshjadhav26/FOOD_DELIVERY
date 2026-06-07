# 🍕 QuickBites — Premium Food Delivery Webpage 🌅✨

A visually stunning, modern, single-page application interface for a premium food delivery service named **QuickBites**. Built as a demonstration of clean semantic HTML5 structural elements and advanced CSS layouts.

---

## 🎨 Design System & Visual Language

This project uses the **Sunset Glassmorphism** design language, blending warm sunset gradients with frosted-glass overlays to establish a premium, high-end, and "new age" user experience.

### 1. Color Palette 🌈
* **Main Background Gradient**: A multi-stop background gradient that transitions from pure soft white to a warm peach/rose blush and finishes in soft violet.
  * `linear-gradient(135deg, #fffcfb 0%, #ffedf0 40%, #ffdce5 70%, #ebd7fd 100%)`
* **Brand Highlights**: Vibrant red-to-coral orange sunsets representing fresh hot food, speed, and energy.
  * `linear-gradient(135deg, #ff416c 0%, #ff4b2b 50%, #ff8c00 100%)`
* **Typography & Contrast**: Deep Slate Charcoal (`#0f172a` / `#1e293b`) for maximum readability and a clean modern aesthetic.

### 2. Glassmorphism Panels 🪟
* Content containers (cards, about section, contact form) utilize a frosted glass appearance using:
  * `background: rgba(255, 255, 255, 0.75)`
  * `backdrop-filter: blur(12px)`
  * Thin, semi-transparent white borders simulating glass highlights (`rgba(255,255,255,0.5)`).

### 3. Typography ✍️
* **Headings**: Stylized with a premium geometric typeface (`Samsung Sharp Sans`) or modern geometric fallback.
* **Redirection titles**: Set up with clipped text gradients fading from charcoal slate to coral rose.

### 4. Interactive Micro-Animations ⚡
* **Sticky Navigation**: Floating header with glass backdrop blur and nav items featuring sliding underline borders.
* **Fluid Buttons**: Gradient-filled elements that lift up and cast soft glow shadows when hovered.
* **Card Zoom**: Restaurant and food photos scale up (`1.08x`) within their boundaries on hover.
* **Responsive Socials**: Circular badges in the footer that dim down until hovered, scaling up to reveal their true brand colors.

---

## 📂 Project Architecture

The project is lightweight and organized inside the `CSS selectors` directory:

```bash
CSS selectors/
├── index.html     # Main structural document (Semantic HTML5)
├── styles.css     # CSS stylesheet (Glassmorphic styles & responsiveness)
└── README.md      # Project documentation (This file!)
```

### 🧱 Section-by-Section Breakdown

1. **Navigation Bar (`.header`)**: Sticky logo and anchor links scrolling to specific in-page targets.
2. **Hero Segment (`#home`)**: Bold tagline, marketing copy, and address input form.
3. **Top Restaurants Grid (`#restaurants`)**: Exactly 4 responsive cards showcasing high-quality restaurant images, titles, descriptions, and action buttons.
4. **Trending Food Grid**: Exactly 4 responsive cards detailing double cheeseburgers, pizzas, sushi rolls, and waffle desserts.
5. **About Us (`#about`)**: Brief description detailing the brand story and delivery network.
6. **Contact Section (`#contact`)**: High-contrast, clean feedback form collecting user name, email address, and mobile number.
7. **Footer (`footer`)**: Copyright statement and circular links pointing to brand colored social logos (LinkedIn, Twitter, YouTube, Instagram).

---

## 🛠️ Technical Highlights

* **Pure Semantic Tags**: Structured using elements like `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<fieldset>`, and `<footer>` for SEO and screen-reader accessibility.
* **CSS Grid Magic**: The restaurant and food sections use CSS Grid to display cards in columns, while dynamically overriding raw `<br>` spacing blocks via `display: none`.
* **Flexible Layouts**: Uses Flexbox to align buttons vertically, keeping all card heights identical regardless of paragraph sizes.
* **Cache-Busting Integration**: The HTML links the stylesheet with a version query parameter (`styles.css?v=1.3`) to bypass cached browser assets and load style updates instantly.

---

*Made with 💖 for a premium dining experience.*
