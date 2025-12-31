---
name: mermaid-mmd-render
description: Render Mermaid diagrams from .mmd/.mermaid files (or Mermaid code blocks) to SVG/PNG/PDF assets using Mermaid CLI (mmdc) via npx. Use when asked to convert Mermaid text diagrams into images, batch-render diagram files, apply themes/backgrounds/CSS, or troubleshoot mmdc/Puppeteer/Chromium rendering.
---

# Mermaid .mmd Rendering (Mermaid CLI / mmdc)

## Goal

Render Mermaid source into image assets (SVG/PNG/PDF) reliably using `npx` + `@mermaid-js/mermaid-cli`.

## Quick Start (single file)

1. Decide the output format by choosing an output extension: `.svg`, `.png`, or `.pdf`.
2. Render with Mermaid CLI:

```sh
npx -p @mermaid-js/mermaid-cli mmdc -i "path/to/diagram.mmd" -o "path/to/diagram.svg"
```

Always quote paths (spaces and non-ASCII paths are common in Windows).
If `npx` prompts to install `@mermaid-js/mermaid-cli`, confirm the prompt (answer `y`).

If the project already has `@mermaid-js/mermaid-cli` installed (e.g., in `devDependencies`), prefer the local binary:

```sh
npx mmdc -i "path/to/diagram.mmd" -o "path/to/diagram.svg"
```

## Common Options

- Show all available CLI flags:

```sh
npx -p @mermaid-js/mermaid-cli mmdc -h
```

- Theme and background color:

```sh
npx -p @mermaid-js/mermaid-cli mmdc -i "in.mmd" -o "out.png" -t dark -b transparent
```

- Scale output (useful for PNG readability):

```sh
npx -p @mermaid-js/mermaid-cli mmdc -i "in.mmd" -o "out.png" -s 2
```

- Load Mermaid configuration from JSON:

```sh
npx -p @mermaid-js/mermaid-cli mmdc -i "in.mmd" -o "out.svg" -c "mermaid-config.json"
```

- Apply custom CSS:

```sh
npx -p @mermaid-js/mermaid-cli mmdc --input "in.mmd" --cssFile "styles.css" -o "out.svg"
```

## Render From Inline Mermaid Code

1. Write the Mermaid code block to a temporary `.mmd` file.
2. Render with `mmdc` as usual.
3. Delete the temporary file once output is produced.

## Troubleshooting (Puppeteer / Chromium)

- If `mmdc` cannot launch Chromium/Chrome (or you want to force a specific browser), pass a Puppeteer config JSON file via `-p` / `--puppeteerConfigFile`.
- Use the example config in `references/puppeteer-config.example.json`.

```sh
npx -p @mermaid-js/mermaid-cli mmdc -p "puppeteer-config.json" -i "in.mmd" -o "out.svg"
```

## References

- Read `references/mermaid-cli.md` for a concise CLI reference (npx usage, flags, examples).
