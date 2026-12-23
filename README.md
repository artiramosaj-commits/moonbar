# MoonBar

The live website for an outdoor lounge bar in Pejë, Kosovo. It gives visitors a quick look at the venue, menu, photos, artist listings, opening hours, and contact details.

**Live site:** https://moonbar-rho.vercel.app  
**Status:** deployed; most page content is written directly in the source.

![MoonBar live homepage](docs/screenshots/moonbar-homepage.png)

## What’s on the site

The home page has a photo carousel, navigation, venue and menu sections, artist listings, a photo archive, social links, contact details, and an embedded map. Reservation links direct visitors to the venue’s contact options.

There is no booking system, payment flow, content-management system, or application database.

## How it is built

Next.js provides the app and page routing. React components make up the page sections and interactive parts. TypeScript is used in the components, Tailwind CSS handles most styling, and Framer Motion adds animations. Images and the showcase video are in the public folder.

See [Architecture](docs/ARCHITECTURE.md) for the page structure and [Deployment](docs/DEPLOYMENT.md) for the hosting details recorded in the repository.

## Run locally

You’ll need Node.js and npm.

    npm ci
    npm run dev

Open the local address printed by Next.js, usually http://localhost:3000.

To make and run a production build:

    npm run build
    npm run start

## Checks

The production build passed during the portfolio review. The lint command opens Next.js first-run configuration because no ESLint configuration is checked in, so there is no lint result to report. The repository has no test script or test suite.

## Content to review

Artist and event details are hard-coded in page components. The dates shown for the 2026 season have passed, and the older archive is labelled Summer 2025. I left the dates unchanged because the repository does not contain a newer verified schedule. Confirm event information with the venue before describing any lineup as upcoming.

No application environment variables are required by the checked source. No license file is included.