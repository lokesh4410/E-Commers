# ShopVerse - Premium Product Catalog

A feature-complete e-commerce product catalog built focusing on clean UI, robust state management, and accessibility.

## Features

- **Dynamic Product Rendering**: Toggle between Grid and List views. Integrated pagination to chunk visible products. Loading skeleton states and empty states built in.
- **Advanced Filtering & Sorting**: Filter products by Category, dynamic Price Range (slider), Minimum Rating, and Availability. Sort logically by popularity, newest-first, price or top ratings.
- **Search System**: Fast, debounced text searching.
- **Product Details Modal**: Expanded modal providing rich product details, photo gallery with thumbnail selection, and dynamic specification layouts. Accessible keyboard trap implemented.
- **Cart & Persistence**: Add-to-cart integrated directly from cards and modal. Sidebar slide-out cart drawer tracking quantities and real-time subtotal, tax, and shipping costs. Cart persists automatically to LocalStorage.
- **Accessibility & UX UI**: Full ARIA labels for screen readers. Glassmorphism dark theme elements. Micro-interactions and visually pleasing toast notifications for wishlist/cart events.

## Tech Stack

- **HTML5**: Semantic tags, complete ARIA accessibility structure.
- **CSS3**: Vanilla CSS, scoped design system using variables (no external UI libraries required). Fully custom range controls, toggles, gradients, responsive breakpoints to target all devices.
- **JavaScript (ES6+)**: Vanilla modular state management. Event-delegation loops, persistent memory API endpoints.

## Setup Instructions

1. Clone or download the repository.
2. The project contains zero external code dependencies (No `npm install` needed).
3. To view the pages locally, you can open the `index.html` file right in your browser. (Or start a local server like `npx serve .` or use the VS Code Live Server extension for hot reloading).

## Deployment

To deploy this live (e.g. Netlify/Vercel):
1. **Netlify**: Drag and drop the whole project folder into your free Netlify account deployment zone.
2. **GitHub Pages**: Since there is no build step required, simply navigate to repository settings -> Pages -> Deploy from branch containing these files.

## Project Structure

```
├── css/
│   └── style.css            # Core styles, variables, animations, and media queries
├── data/
│   └── products.js          # Raw mocked JSON data structure for 16 realistic e-commerce products
├── js/
│   └── app.js               # State engine, UI-render functions, storage controllers
├── index.html               # Semantic structural root
└── README.md                # Project documentation
```

## Accessibility (a11y) Notes

- **Keyboard Trap**: Hitting `<Tab>` inside the open product modal correctly scopes focus rendering to elements within the modal overlay.
- Features extensive implementations of `role=...`, `aria-label`, `aria-live=polite`, `aria-pressed`, and hidden utility labels. Focus states override default unappealing halos with custom accessible contrasting outlines.
