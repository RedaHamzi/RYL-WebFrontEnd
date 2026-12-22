# RYL WebFrontEnd

A static multi-page portfolio website for RYL, a front-end developer, showcasing landing pages, interfaces, and front-end services.

## Overview

RYL WebFrontEnd is a hand-built static site made of four pages: Home, About, Strategy, and Contact. It uses plain HTML, CSS, and vanilla JavaScript, with shared header/footer/navigation markup injected by `javascript/master.js`. The Home page links to live demos of earlier front-end template projects; About, Strategy, and Contact explain the developer's approach, services, and contact details.

## Pages and features

| Page | Content |
| --- | --- |
| `index.html` | Hero ("Hello, we are RYL" / "Front-end Web Developer"), project showcase cards with links to live demos, shared header/footer |
| `about.html` | Introduction and four principles: Be Different, Be Honest, Be Meaningful, Be Passionate |
| `strategy.html` | Services overview: landing pages, portfolio websites, business websites |
| `contact.html` | Contact heading, phone number, and an email link that opens a pre-filled `mailto:` draft |

Shared behavior in `javascript/master.js`:

- Injects the header, footer, and hidden navigation menu into each page
- Toggles the mobile navigation with the hamburger/close icon
- Inserts the current year into the footer

The site is responsive, with custom CSS and Font Awesome icons loaded from a CDN. The project cards link to externally hosted demos; no backend or form-processing service is included.

## Tech stack

- HTML5, CSS3, vanilla JavaScript
- Font Awesome 6.4.0 from cdnjs (requires an internet connection for icons)
- No frameworks, package manager, or build step

## Project structure

```text
RYL-WebFrontEnd/
|-- index.html              Home page
|-- about.html              About page
|-- strategy.html           Services/strategy page
|-- contact.html            Contact page with mailto handler
|-- CSS/
|   |-- style.css           Site-wide custom styles
|   `-- normalise.css       CSS reset
|-- javascript/
|   `-- master.js           Shared header/footer injection and menu toggle
|-- IMAGES/                 Project thumbnails and site imagery
`-- README.md
```

## Getting started

1. Open `index.html` in a modern browser.
2. Use the shared navigation menu to move between the four pages.
3. Connect to the internet if you want the Font Awesome icons to render.

No install, build, or server command is required. To serve the site locally over HTTP, use any static server (for example, the Live Server extension in your editor).

## Customization

- Edit the page content in each HTML file.
- Update the shared header links, footer social links, and copyright text in `javascript/master.js`.
- Adjust colors, layout, spacing, and responsive rules in `CSS/style.css`.
- Replace demo project links and thumbnails in `index.html` and `IMAGES/` as the portfolio evolves.

## License

Licensed under the [PolyForm Noncommercial License 1.0.0](LICENSE). Commercial use requires a separate license from the copyright holder. Font Awesome and other third-party assets remain under their respective licenses.
