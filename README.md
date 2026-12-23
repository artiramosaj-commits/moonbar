# MoonBar

A deployed website for an outdoor lounge bar in Pejë, Kosovo. It brings the venue’s story, menu, hours, artist listings, gallery, and contact details together in a responsive single-page experience.

**Live site:** [moonbar-rho.vercel.app](https://moonbar-rho.vercel.app)

## Screenshots

![MoonBar homepage and section navigation](docs/screenshots/moonbar-homepage.png)

![MoonBar drinks, wine, and shisha experience section](docs/screenshots/moonbar-experience.png)

![MoonBar food and drinks menu](docs/screenshots/moonbar-menu.png)

![MoonBar archive of memories from a previous season](docs/screenshots/moonbar-memories.png)

## Visitor experience

The page combines section navigation, a photo carousel, venue and menu information, artist listings, an image archive, social links, contact details, and an embedded map. Motion and the animated splash screen support the visual presentation. Reservation links take visitors to the venue’s contact options.

## Implementation

Next.js 14 provides the page and app structure. React components compose the sections and interactive elements, Tailwind CSS handles responsive styling, and Framer Motion powers animations. Images and the showcase video are served from `public/`.

Artist and event details are static content in the page source. Future updates should use dates confirmed by the venue before listing them as upcoming.

## Run locally

You’ll need Node.js and npm.

```sh
npm ci
npm run dev
```

Open the local address printed by Next.js, usually <http://localhost:3000>.

To build and run the production server:

```sh
npm run build
npm run start
```

## Checks

The production build passed during the portfolio review. The repository has no test script. `npm run lint` opens Next.js first-run configuration because no ESLint configuration is checked in.

See [Architecture](docs/ARCHITECTURE.md) and [Deployment](docs/DEPLOYMENT.md) for page structure and hosting notes.

## Technologies

| Technology | Role |
| --- | --- |
| Next.js and React | Page structure, routing, and interactive components |
| TypeScript | Component and application code |
| Tailwind CSS | Responsive styling |
| Framer Motion | Page and component animations |

