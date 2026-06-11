# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a personal portfolio website built with static HTML, CSS, and vanilla JavaScript. The goal is to showcase software development projects, skills, and experience in a clean, modern, and responsive interface.

**Tech Stack:**
- HTML5 for semantic structure
- CSS3 for styling and responsive design
- Vanilla JavaScript (no frameworks) for interactivity
- GitHub Pages for hosting (free, automatic deployment from `main` branch)

**Target Audience:** Potential employers, clients, and collaborators interested in reviewing your work.

## Project Structure

```
portfolio/
├── index.html          # Main landing page
├── css/
│   ├── style.css       # Global styles and responsive layout
│   └── variables.css   # CSS custom properties (colors, fonts, spacing)
├── js/
│   ├── main.js         # Navigation, smooth scrolling, interactivity
│   └── projects.js     # Project data and dynamic rendering
├── assets/
│   ├── images/         # Project screenshots, profile photo
│   └── icons/          # Social media and skill icons (optional)
└── README.md           # User-facing project documentation
```

## Common Development Tasks

### View the Site Locally
```bash
# Option 1: Use Python's built-in server (Python 3)
python -m http.server 8000

# Option 2: Use Node's http-server (if installed)
npx http-server

# Then visit: http://localhost:8000
```

### Build & Deploy
No build step required. Simply push to the `main` branch on GitHub:
```bash
git add .
git commit -m "Update portfolio"
git push origin main
```
GitHub Pages automatically deploys from `main`. Site will be live at `https://<username>.github.io/agentic-ai/`

### Code Quality
- **No linter/formatter enforced** — keep formatting consistent with existing code
- **No tests required** — this is a static site; verify changes manually by viewing in browser
- Validate HTML: https://validator.w3.org/

## Architecture & Design Decisions

### Single-Page Layout
The portfolio uses a single `index.html` with smooth scrolling between sections (Hero, About, Projects, Skills, Contact). This keeps navigation simple and reduces HTTP requests.

### Data-Driven Projects Section
Projects are defined in `js/projects.js` as a JavaScript array. The `main.js` script renders them dynamically. This makes it easy to add/remove projects without editing HTML.

**Projects data structure:**
```javascript
const projects = [
  {
    id: 'project-1',
    title: 'Project Name',
    description: 'Brief description',
    tech: ['HTML', 'CSS', 'JavaScript'],
    image: 'assets/images/project1.png',
    liveUrl: 'https://...',
    githubUrl: 'https://github.com/...'
  },
  // ...
];
```

### CSS Custom Properties
Colors, fonts, and spacing are defined as CSS variables in `css/variables.css`. This makes theming and updates easier without touching component styles.

### Mobile-First Responsive Design
Styles start at mobile viewport, then use `@media (min-width: ...)` for larger screens. This ensures the site works well on all devices.

## Key Files & Their Responsibilities

- **`index.html`** — Structure only. Sections: Hero, About, Projects, Skills, Contact. Project cards are rendered by JavaScript.
- **`css/style.css`** — Layout, typography, animations, responsive breakpoints. Keep component styles modular (one component per section).
- **`css/variables.css`** — All colors, font sizes, spacing units. Update here for consistent theming.
- **`js/main.js`** — Navigation state, smooth scrolling, hamburger menu toggle (if mobile menu exists).
- **`js/projects.js`** — Export the `projects` array; keep data separate from rendering logic.

## Information Needed From User

Before building, request:

1. **About You** — Name, title, bio (2-3 sentences), profile photo URL
2. **Projects** — 3-5 projects with name, description, tech stack, links, and thumbnail
3. **Skills** — Technical skills grouped by category if desired
4. **Contact** — Email, LinkedIn, GitHub, Twitter (whichever to display)
5. **Design** — Color scheme preference (dark/light/custom), any special sections needed

## Guidelines for Claude

- **Keep it simple.** Resist adding frameworks, build tools, or unnecessary complexity.
- **Prioritize performance.** Minimize CSS and JS; lazy-load images if project count grows large.
- **Test in browser.** Always verify changes locally (mobile & desktop) before considering work done.
- **Update this file** if architecture changes significantly (e.g., adding a build step, switching to a framework).
- **Validate semantic HTML** — use proper heading hierarchy, alt text for images, ARIA labels where needed.
