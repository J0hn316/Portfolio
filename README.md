# John C. Wrimene — Developer Portfolio

A personal software development and IT portfolio built with **Astro, TypeScript, and Tailwind CSS v4**.

The website showcases selected software projects, technical skills, professional experience, and detailed project case studies.

**Live website:** [johncwrimene.com](https://johncwrimene.com/)

## Features

- **Responsive design:** Layouts for mobile, tablet, and desktop screens.
- **Light and dark themes:** System-preference detection with a persistent user-selected theme.
- **Project showcase:** Featured projects and a dedicated projects listing.
- **Project case studies:** Markdown-driven pages describing selected development projects.
- **Accessible navigation:** Keyboard-friendly navigation, visible focus indicators, and a skip-to-content link.
- **SEO:** Page-specific metadata, canonical URLs, and an automatically generated XML sitemap.
- **Social sharing:** Open Graph metadata and a custom preview image.
- **Custom branding:** JCW SVG favicon and a personal domain.
- **Automated deployment:** GitHub integration with Cloudflare Pages.

## Tech Stack

| Technology | Purpose |
|---|---|
| Astro | Static site generation and page routing |
| TypeScript | Type checking and developer tooling |
| Tailwind CSS v4 | Styling and responsive layouts |
| Markdown | Project case-study content |
| Cloudflare Pages | Production hosting and deployment |
| GitHub | Version control and deployment integration |

## Featured Projects

The portfolio currently highlights three projects:

- **Security Log Analyzer** — [Source code](https://github.com/J0hn316/security-log-analyzer)
- **Django Personal Expense Tracker** — [Source code](https://github.com/J0hn316/Django-Expense-Tracker)
- **FastAPI JWT Notes API** — [Source code](https://github.com/J0hn316/Fastapi-jwt)

Each project has a dedicated case-study page on the portfolio.

## Getting Started

### Prerequisites

- Node.js 22.23.4 or newer
- npm
- Git

### Local Development

Clone the repository:

`git clone https://github.com/J0hn316/Portfolio.git`

Navigate to the project:

`cd Portfolio`

Install dependencies:

`npm ci`

Start the development server:

`npm run dev`

Open `http://localhost:4321/` in your browser.

## Available Commands

| Command | Description |
|---|---|
| `npm run dev` | Start the local development server |
| `npm run check` | Run Astro's TypeScript and project diagnostics |
| `npm run build` | Generate the production site in `dist/` |
| `npm run preview` | Preview the production build locally |

## Project Organization

The project separates reusable Astro components, layouts, pages, styles, configuration, and project content.

- `public/` — Static assets, favicon, social preview image, and robots.txt
- `src/components/` — Reusable interface components
- `src/layouts/` — Shared page layout and metadata
- `src/pages/` — Homepage, projects listing, and dynamic project routes
- `src/content/` — Markdown project case studies and content collection configuration
- `src/styles/` — Shared styling and theme definitions
- `src/config/` — Centralized website configuration
- `astro.config.mjs` — Astro configuration and integrations

## Deployment

The portfolio is deployed to **Cloudflare Pages** through GitHub integration.

Production deployments are triggered by pushes to the `main` branch.

- **Build command:** `npm run build`
- **Output directory:** `dist`
- **Production domain:** [johncwrimene.com](https://johncwrimene.com/)

Cloudflare manages HTTPS and serves the statically generated website.

## Future Improvements

Potential future enhancements include additional project case studies, content updates, and further refinements to the portfolio's presentation and accessibility.

---

Built and maintained by John C. Wrimene.