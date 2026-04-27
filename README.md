# Coffee Masters ☕

A simple coffee ordering web application built using **Vanilla JavaScript** and modern browser APIs.

## Overview

Coffee Masters is a coffee ordering application that showcases modern vanilla JavaScript techniques without relying on frameworks like React, Vue, or Angular. It features a custom SPA router, Web Components, reactive state management with Proxies, and offline capabilities.

## Features

- **Single Page Application (SPA)** — Client-side routing using the Browser History API
- **Custom Web Components** — `<menu-page>`, `<order-page>`, `<details-page>`, `<product-item>`
- **Reactive State Management** — Using JavaScript Proxies for automatic UI updates
- **Shadow DOM** — Encapsulated component styling
- **Vanilla JavaScript** — No build tools, no frameworks — just pure JS!

## Project Structure

```
coffeemasters/
├── index.html              # Main HTML entry point
├── app.js                  # Application bootstrap
├── styles.css              # Global styles
├── components/
│   ├── MenuPage.js         # Menu listing component
│   ├── OrderPage.js        # Cart/order component
│   ├── DetailsPage.js      # Product details component
│   ├── ProductItem.js      # Individual product component
│   └── CartItem.js         # Cart item component
├── services/
│   ├── Router.js           # SPA router
│   ├── Store.js            # Reactive state (Proxy)
│   ├── API.js              # API service
│   ├── Menu.js             # Menu data service
│   └── Order.js            # Order management
└── data/
    └── menu.json           # Menu data
```

## Key Concepts Demonstrated

### 1. Custom Web Components
```javascript
class MenuPage extends HTMLElement {
    constructor() {
        super();
        this.root = this.attachShadow({ mode: "open" });
    }
}
customElements.define("menu-page", MenuPage);
```

### 2. SPA Routing
```javascript
const Router = {
    go: (route) => {
        history.pushState({ route }, '', route);
        // Render appropriate component
    }
};
```

### 3. Reactive State with Proxies
```javascript
const proxiedStore = new Proxy(Store, {
    set(target, property, value) {
        target[property] = value;
        window.dispatchEvent(new Event("appmenuchange"));
        return true;
    }
});
```

## Getting Started

1. **Serve the application** using a local server (required for ES modules):

   ```bash
   # Using Python
   python -m http.server 8000

   # Using Node.js (http-server)
   npx http-server -p 8000

   # Using PHP
   php -S localhost:8000
   ```

2. Open `http://localhost:8000` in your browser

## Browser Support

- Chrome/Edge (recommended)
- Firefox
- Safari


### Topics Covered:
1. **The DOM API** — Finding, modifying elements
2. **Event Binding** — Handlers, delegation
3. **Routing** — History API, dynamic routes
4. **Web Components** — Custom elements, Shadow DOM, templates
5. **Reactive Programming** — Proxy-based state management
