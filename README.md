# Coffee Blend

### Responsive Coffee Shop & Café Website

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)
![Status](https://img.shields.io/badge/Deployment-Pending-orange?style=for-the-badge)

---

## 📖 About the Project

**Coffee Blend** is a responsive, multi-page coffee shop frontend website built to showcase coffee offerings, menu items, café services, and ordering/checkout UI templates.

---

## ✨ Key Features

- Responsive layout for desktop, tablet, and mobile viewports.
- Dark copper theme (`#0d0a08` background, `#c68b6a` copper accent) with **Jost** typography on the home page (`assets/css/theme.css`).
- Split home page hero (**Brewed to Perfection**) featuring a dark roasted coffee beans visual with rising CSS steam wisps.
- Categorized coffee and food menus (`Main Dish`, `Drinks`, `Desserts`, `Coffee`) with Bootstrap pill tabs.
- Product listing, product detail page with lightbox zoom and quantity `+`/`-` controls, plus static shopping cart and checkout UI templates.
- Table reservation form UI with date and time pickers, image gallery lightbox (`Magnific Popup`), scroll animations (`AOS`, `Waypoints`, `Scrollax`), animated stats counter, testimonials, and blog pages.
- Google Maps container configured in `assets/js/google-map.js` (requires a valid Google Maps JavaScript API key to load live tiles).

---

## 🛠️ Technology Stack

| Technology | Purpose |
|------------|---------|
| HTML5 | Semantic page structure |
| CSS3 & SCSS | Styling, CSS variables theme, and responsive layout |
| Bootstrap 4 | Grid system, navbar, and pill tabs |
| JavaScript & jQuery | Client-side interactions and UI plugins |
| Google Fonts (`Jost`) | Bold uppercase headings and regular body text |
| Magnific Popup, AOS & Waypoints | Lightbox gallery, scroll animations, and counters |
| Git & GitHub | Version control |

---

## 📄 Website Pages

| Page | File | Description |
|------|------|-------------|
| Home | `index.html` | Split dark-copper hero, featured products, gallery, and booking UI |
| About | `pages/about.html` | Brand story, customer testimonials, and menu preview |
| Menu | `pages/menu.html` | Food and beverage categories with pricing |
| Services | `pages/services.html` | Café service highlights |
| Shop | `pages/shop.html` | Tabbed product listings |
| Product Details | `pages/product-single.html` | Individual product view with quantity controls |
| Cart | `pages/cart.html` | Shopping cart UI template |
| Checkout | `pages/checkout.html` | Billing and payment options UI template |
| Blog | `pages/blog.html` | Articles listing |
| Blog Details | `pages/blog-single.html` | Single article and comments UI |
| Contact | `pages/contact.html` | Contact information, form UI, and map container |

---

## 📁 Project Structure

```text
CoffeeShop/
├── .gitignore
├── LICENSE
├── README.md
├── index.html
├── pages/
│   ├── about.html
│   ├── blog-single.html
│   ├── blog.html
│   ├── cart.html
│   ├── checkout.html
│   ├── contact.html
│   ├── menu.html
│   ├── product-single.html
│   ├── services.html
│   └── shop.html
├── assets/
│   ├── css/          # Stylesheets including theme.css
│   ├── fonts/        # Icon fonts (Flaticon, IcoMoon, Ionicons, Open Iconic)
│   ├── images/       # Visual assets
│   ├── js/           # main.js, google-map.js, range.js, and jQuery plugins
│   └── scss/         # Source SCSS and Bootstrap 4 partials
└── screenshots/      # Preview screenshots
```

---

## 🚀 Getting Started

1. Clone the repository:

   ```bash
   git clone https://github.com/ravi2007415-eng/CoffeeShop.git
   cd CoffeeShop
   ```

2. Start a local static server from the repository root:

   ```bash
   python -m http.server 8000
   ```

   *(Or open `index.html` with the VS Code Live Server extension.)*

3. Visit [http://localhost:8000](http://localhost:8000) in your browser.

---

## 📸 Screenshots

Screenshots can be placed in [`screenshots/`](screenshots/) and linked here once captured.

---

## 🌐 Live website link

Coffee Blend is deployed on Vercel and available online.

🔗 **Live Website:** [Visit Coffee Blend](https://coffeeblend-khaki.vercel.app/)

Once GitHub Pages is enabled on the `main` branch, the site will be available at `https://ravi2007415-eng.github.io/CoffeeShop/`.

---

## 📌 Project Status & Future Enhancements

The current version is a static frontend website. Backend services, database connectivity, user authentication, real-time table reservations, and payment processing are not implemented yet.

---

## 👨‍💻 Maintainer

**Ravikumar S** — [GitHub Profile](https://github.com/ravi2007415-eng)

---

## 📜 Credits & License

- **Original Template:** Based on the **Coffee Blend** free HTML5/Bootstrap template by [Colorlib](https://colorlib.com/wp/template/coffee-blend/) ([CC BY 3.0](https://creativecommons.org/licenses/by/3.0/)).
- **Hero Photo:** Dark roasted coffee beans photograph by [Mike Kenneally](https://unsplash.com/photos/0c6688de566e) via Unsplash (Unsplash License).
- **Existing Notices & License:** Existing HTML footer copyright notices (**Eaz Nexora**) and the repository [LICENSE](LICENSE) (`MIT License, Copyright (c) 2026 Eaz Nexora`) are retained.
