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
npm run watch
```

## Project structure

```text
.
├── index.html            # Markup page entry point
├── styles/
│   ├── entry.css         # Stylesheet framework entry point
│   ├── tokens.css        # Design tokens
│   ├── elements.css      # Defaults for bare elements and their states
│   ├── assets.css        # Icon base, glyphs, and font families
│   └── utilities.css     # Color, typography, box, and layout utilities
├── assets/
│   ├── fonts/            # Font files
│   └── icons/            # Icon files
├── src/
│   └── index.ts          # TypeScript code entry point
├── tsconfig.json
└── package.json
```

## Status

Blank scaffold: the page body is empty and no TypeScript has been written yet.

## License

ISC
