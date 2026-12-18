# The Shroud of Turin — Empirical Evidence Compendium

A compendium of 33 lines of evidence drawn from published scientific studies and historical sources, spanning optics, forensic pathology, laser physics, genomics, archaeology, and historical custody.

**[Visit the compendium →](https://sowninteractive.github.io/shroudofturin/)**

## Features

- **33 Evidence Points** organized into 6 thematic categories
- **Search & Filter** across all evidence, forensics, sources, and scripture
- **Source Attribution** links to original papers or primary sources, plus related studies on each card
- **Scholarly Context notes** on contested findings, including challenges to and defenses of the 1988 radiocarbon dating
- **Scripture References** integrated throughout
- **Responsive Design** working on mobile, tablet, and desktop
- **Sophisticated Hover States** with refined micro-interactions

## Tech Stack

- React 19 + TypeScript
- Vite build tool
- Tailwind CSS
- React Router (hash routing for static hosting)
- Radix UI components (shadcn/ui)

## Getting Started

```bash
pnpm install
pnpm dev        # Start development server
pnpm build      # Build for production (outputs to dist/)
pnpm preview    # Preview the production build locally
```

## Editing the Content

All evidence entries live in `src/data/evidence.ts`. Each entry can include a `sourceUrl` (the main source link), optional `relatedLinks`, and an optional `contestedNote` that appears as a "Scholarly context" box on the card. The category counts and the entry numbers on the page update automatically.


To preview locally first: `pnpm install` then `pnpm dev`.

## License

Content CC BY 4.0. Code MIT.
This project is dedicated to defending the authentic historical, forensic, and physical evidence documenting the Passion, Death, and bodily Resurrection of Jesus Christ.
