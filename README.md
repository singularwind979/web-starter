# web-starter

A minimal, hand-authored HTML + CSS + TypeScript starter.

The CSS is a small utility framework organized in cascade layers, with design
tokens, bare-element defaults, and utilities.

## Tech stack

- HTML5
- CSS3
- TypeScript

## Getting started

Install dependencies and compile the TypeScript sources:

```bash
npm install
npm run build
```

For development, recompile on change:

```bash
npm run dev
```

## Scripts

- `npm run dev` — compile TypeScript and watch for changes
- `npm run build` — clean `dist/` and compile TypeScript
- `npm run clean` — remove `dist/`
- `npm run type` — type-check without emitting
- `npm run lint` / `npm run lint:fix` — run ESLint
- `npm run format` / `npm run format:fix` — check or apply Prettier (TypeScript/JavaScript only)
- `npm run check` — run type, lint, and format checks
- `npm run fix` — apply lint and format fixes

## Project structure

```text
.
├── index.html            # Markup page entry point
├── styles/
│   ├── entry.css         # Stylesheet framework entry point
│   ├── tokens/           # Design tokens, split by value domain
│   │   ├── boxes.css     #   unit/scale, space/size, line/corner, shadow
│   │   ├── typos.css     #   font steps, leading, tracking, weight
│   │   ├── colors.css    #   color ramps and semantic roles
│   │   ├── fonts.css     #   family stacks and appearance slots
│   │   ├── icons.css     #   icon font, size, and variation
│   │   └── layouts.css   #   placeholder for future layout tokens
│   ├── elements/         # Defaults for bare elements, split by role
│   │   ├── base.css      #   reset and body canvas
│   │   ├── content.css   #   media, typography, tables, lists
│   │   └── interactive.css # links, buttons, inputs, and their states
│   ├── assets/           # Resource classes, split by resource
│   │   ├── fonts.css     #   .font-* family classes
│   │   └── icons.css     #   .icon-* base and glyph map
│   └── utilities/        # Single-purpose classes, split by operation
│       ├── colors.css    #   background, text, and border color
│       ├── typos.css     #   size, style, align, case, decoration
│       ├── boxes.css     #   sizing, spacing, edge, radius, shadow
│       └── layouts.css   #   position, inset, flex, grid, gap, align
├── assets/
│   ├── fonts/            # Font files
│   └── icons/            # Icon files
├── src/
│   └── index.ts          # TypeScript code entry point
├── tsconfig.json
└── package.json
```

## Status

Blank scaffold: the page body and `src/index.ts` are empty.

## License

ISC
