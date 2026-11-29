# Синьо Гнездо — Construction Website

A responsive, Bulgarian-language landing page for **Синьо Гнездо**, a concept brand offering prefabricated and mobile homes around Sofia, Bulgaria. The site introduces home models, explains the buying and delivery process, and invites visitors to make an inquiry by email.

## Features

- Responsive layout for desktop and mobile screens
- Home model cards and indicative pricing
- Three-step overview of the customer process
- Contact links that open an email to `zdravei@sinyognezdo.bg`
- Mobile navigation menu
- Scroll-triggered reveal effects, with reduced-motion support
- Footer year populated automatically

## Project files

| File | Description |
| --- | --- |
| `index.html` | Page content and semantic structure |
| `styles.css` | Layout, colors, responsive styles, and illustrations |
| `script.js` | Mobile navigation, reveal effects, and current year |

## Run locally

This project is plain HTML, CSS, and JavaScript. It has no build step or package dependencies.

1. Clone or download this repository.
2. Open `index.html` in a web browser.

For a local development server, use any static file server. For example, if Python is installed:

```bash
python -m http.server 8000
```

Then visit <http://localhost:8000>.

## Customization

- Update the Bulgarian page copy, contact details, and metadata in `index.html`.
- Adjust colors, spacing, breakpoints, and CSS illustrations in `styles.css`.
- Update the menu and reveal behavior in `script.js`.

The page loads DM Sans and Nunito from Google Fonts, so an internet connection is needed to fetch those fonts. The contact links use `mailto:` and require a mail application or browser email handler configured on the visitor's device.
