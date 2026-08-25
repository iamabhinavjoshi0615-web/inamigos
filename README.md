# InAmigos Foundation Portal

A clean, modern, single-page landing website designed for the InAmigos Foundation, a registered Section 8 non-profit organization based in Bilaspur, Chhattisgarh, India. This website is built to build trust, showcase community impact, and drive registrations for volunteers and donors.

## Features

The portal is designed as a single-page application with smooth scrolling and responsive sections:
* **Navigation Bar**: A sticky header with a frosted-glass blur effect and toggle menu for mobile screens.
* **Hero Banner**: A headline section featuring key statistics, call-to-action buttons, and floating geometric decorations.
* **About Section**: An introduction to the foundation, listing its core values (Compassion, Transparency, Accountability, Service Before Self) and official certifications (80G & 12A, NITI Aayog, CSR-1, ISO 9001:2015).
* **Initiatives (What We Do)**: Showcase cards for flagship projects: Project SEVA, Project Bachpanshala, Project Jeev, Project Udaan, Project Prakriti, and Project Vikas.
* **Social Impact Grid**: Metrics demonstrating actual community impact (meals served, volunteers active, states reached).
* **Volunteer Outreach**: Educational information detailing benefits of joining the community.
* **Gallery**: A grid showcasing images from community outreach events.
* **Testimonials**: Personal accounts from volunteers, beneficiaries, and interns.
* **Call to Action (CTA)**: High-conversion panel containing direct forms and payment gateways.
* **Detailed Footer**: Complete contact information, address details, and links to social handles.

## Technology Stack

The project is built with lightweight front-end technologies to ensure maximum speed and performance:
* **Core Layout**: HTML5 (semantic structure) and CSS3 (custom styling system).
* **Typography**: Google Fonts (Outfit for headings/logos; Inter for legible body copy).
* **Interactive Scripts**: Vanilla JavaScript (Intersection Observer API for scroll animations; navigation toggles).
* **Assets**: High-resolution project imagery hosted under local paths.

## Local Development

Since the project is a static site, you can run it locally in any of the following ways:

### Option A: Node.js (Recommended)
You can run it with a simple Node.js web server. If you have Node.js installed, run:
```bash
npx http-server . -p 3000
```
Then open `http://localhost:3000` in your web browser.

### Option B: Python
If you have Python installed, run:
```bash
python -m http.server 3000
```
Then open `http://localhost:3000` in your web browser.

### Option C: Direct Opening
Double-click `index.html` to open the file directly in any modern web browser.

## Customization

The color scheme is managed centrally in `style.css` using CSS Custom Properties (CSS variables). You can modify the primary palette inside the `:root` selector:
```css
:root {
    /* Brand Colors - Trustworthy Indigo / Slate Blue */
    --primary: #2A5C91;
    --primary-dark: #1F446C;
    --primary-light: #F0F4F8;
    
    /* Dark Tones - Charcoal & Slate */
    --navy: #262B33;
    --navy-light: #343A45;
}
```

Updating these variables automatically cascades through buttons, shadows, gradients, backgrounds, active highlights, and hover states.
