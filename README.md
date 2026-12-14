<div align="center">

# X Solvd — Company Profile

**Multi-page company website for X Solvd, a custom software, web and mobile studio, with 3D visuals and light/dark themes.**

[![Live Demo](https://img.shields.io/badge/Live_Demo-Visit_Site-2ea44f?style=for-the-badge&logo=googlechrome&logoColor=white)](https://company-profile-lyart-rho.vercel.app)

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=white) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white) ![Framer Motion](https://img.shields.io/badge/Framer_Motion-0055FF?style=flat-square&logo=framer&logoColor=white) ![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

🔗 **Live:** [company-profile-lyart-rho.vercel.app](https://company-profile-lyart-rho.vercel.app)

</div>

---
A multi-page company profile for X Solvd, with light and dark themes.

| Route              | Page                                                              |
| ------------------ | ----------------------------------------------------------------- |
| `/`                | Hero, stats, 3D discipline cards, sites showcase, process, CTA    |
| `/services`        | All services and the delivery process                             |
| `/products`        | Products and sample projects, filterable by type                  |
| `/products/:slug`  | One page per product: overview, features, link to its live site   |
| `/work/:key`       | Projects for one discipline (`innovation`, `software`, `design`)  |
| `/about`           | Who we are, process and principles (`/story` redirects here)      |
| `/contact`         | Contact form (`?interest=<slug>` preselects a product)            |
| `*`                | 404                                                               |

## Stack

- **React 18** + **Vite** + **react-router-dom** — four routes, shared nav and footer
- **react-three-fiber / three.js** — the animated WebGL hero (morphing core, wireframe
  shell, orbiting satellites, drifting dust, pointer parallax)
- **framer-motion** — scroll reveals, staggered hero entrance, stat count-up,
  scroll-linked timeline, 3D cursor tilt on the product cards, form transitions

## Run it

```bash
npm install
npm run dev      # http://localhost:5173
npm run build    # production build into dist/
npm run preview  # serve the built output
```

## Structure

```
src/
  App.jsx                 routes + scroll/hash handling
  data.js                 all copy and image URLs: products, services, stats, process, values
  hooks.js                reduced-motion, scroll-position and theme hooks
  pages/                  Home, Services, Products, Product, Work, About, Contact, NotFound
  components/             Nav, LampToggle (theme switch), Hero, Scene3D, Stats, ProductCard,
                          PillarStage + PillarArt (3D discipline cards and their illustrations),
                          SiteShowcase (sites and features in a 3D browser window),
                          PageHeader (optional background photo), Contact, Footer
```

## Theme

The switch is a pendant lamp in the nav (`src/components/LampToggle.jsx`): drag its cord down,
or click/tap it or press Enter, to switch — the bulb lights up in light mode.
The light/dark choice is stored in `localStorage` and applied by a small script in
`index.html` before first paint; first-time visitors get their OS preference. Colours are
CSS custom properties in `src/styles.css` (`:root` for dark, `[data-theme='light']` for light).

The palette is three colours: Glory Blue `#0E1E42` (Pantone 2767C), Glory Red `#AF143C`
(Pantone 202C) and white. Dark mode is navy with white text; light mode is white with navy
text; red is the accent in both.

## Before going live

- **Product URLs** — the Mentee Mentor `url` in `src/data.js` is a placeholder.
- **Photos** — background and product images are hotlinked from Unsplash via `IMAGES` and
  each product's `image` in `src/data.js`. Replace them with your own (e.g. files in `public/`).
- **Projects** — the Technical Innovation and Industrial Design projects under `PILLARS` in
  `src/data.js` are placeholders. Replace them with real work.
- **Email** — `COMPANY.email` in `src/data.js` is a placeholder.
- **Contact form** — validation and the success state are real, but nothing is sent.
  Replace the `setTimeout` in `src/components/Contact.jsx` with a POST to your endpoint.

## Deploying

Client-side routing needs the host to serve `index.html` for unknown paths, so a
direct hit on `/products` doesn't 404:

- **GitHub Pages** — handled: `npm run build` also writes `dist/404.html`.
- **Netlify / Vercel** — handled: `public/_redirects` ships with the build.
- **Your own nginx/Apache** — add the usual SPA fallback rewrite.

## Notes

- three.js is code-split, so the initial bundle is ~94 kB gzipped and the 3D scene
  (~214 kB gzipped) loads after first paint.
- Visitors with `prefers-reduced-motion: reduce` never download or mount the WebGL
  scene, and all transitions collapse to near-zero.

---

## 👩‍💻 Author

**Riham Awol**: Full-Stack Developer

[![GitHub](https://img.shields.io/badge/GitHub-Riham--Awol-181717?style=flat-square&logo=github)](https://github.com/Riham-Awol) [![Portfolio](https://img.shields.io/badge/Portfolio-Visit-E11D48?style=flat-square&logo=googlechrome&logoColor=white)](https://portfolio-psi-five-pybfliaesh.vercel.app)
