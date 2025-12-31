# Tinsley Capital - Landing Page

A static landing page for Tinsley Capital, a value realization firm. The site serves as a "coming soon" placeholder announcing the upcoming full website and RichDeals Podcast.

## Overview

Tinsley Capital is where rigor meets imagination — a capital firm designed to uncover, develop, and ultimately realize the value others miss.

## Tech Stack

- **HTML5** — Semantic markup
- **CSS3** — Custom styles with CSS variables, animations, and responsive design
- **Vanilla JavaScript** — For future interactivity
- **Google Fonts** — Open Sans typeface

## Project Structure

```
tinsleycapital-lp/
├── assets/
│   ├── images/         # Logo variants, icons, and graphics
│   ├── scripts/        # JavaScript files
│   │   └── main.js
│   └── styles/         # CSS stylesheets
│       └── main.css
├── index.html          # Main landing page
├── .gitignore
└── README.md
```

## Local Development

Simply open `index.html` in a browser, or use a local server:

```bash
# Using Python
python3 -m http.server 8000

# Using PHP
php -S localhost:8000

# Using Node.js (npx)
npx serve
```

Then visit `http://localhost:8000`

## Deployment

This site is deployed to a **Digital Ocean** Ubuntu server using **Laravel Forge** with **Nginx**.

### Deployment via Forge

1. Push changes to the `main` branch on GitHub
2. Forge automatically deploys via the configured deployment script
3. Nginx serves the static files from the project directory

### Manual Deployment

If deploying manually, ensure Nginx is configured to serve static files:

```nginx
server {
    listen 80;
    server_name yourdomain.com;
    root /path/to/tinsleycapital-lp;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

## Brand Assets

Logo files are provided in multiple color variants:
- `#315d69` — Dark teal
- `#354460` — Navy
- `#5b9484` — Primary green
- `#b7d0cc` — Light sage
- `#ecf6f1` — Off-white
- `#ffffff` — White

Available formats:
- Stacked logo
- Horizontal logo
- Icon only
- Circle icon

## License

© 2025 Tinsley Capital. All rights reserved.

