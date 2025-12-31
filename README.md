# mermaid-mmd-render

English | [简体中文](README.zh-CN.md)

This directory is a Codex skill. It renders Mermaid source (`.mmd` / `.mermaid` or Mermaid code blocks in `.md`) into image assets (SVG/PNG/PDF) via Mermaid CLI (`mmdc`) using `npx`.

## Key files

- `SKILL.md`: main skill instructions (start here).
- `references/mermaid-cli.md`: `mmdc` quick reference.
- `references/puppeteer-config.example.json`: Puppeteer/Chromium config example.

## Quick start (single file)

1. Choose an output format by extension: `.svg` / `.png` / `.pdf`.
2. Render with Mermaid CLI:

```sh
npx -p @mermaid-js/mermaid-cli mmdc -i "path/to/diagram.mmd" -o "path/to/diagram.svg"
```

Tip: On Windows, always quote paths (spaces and non-ASCII characters are common).

## Common options

Theme + transparent background:

```sh
npx -p @mermaid-js/mermaid-cli mmdc -i "in.mmd" -o "out.png" -t dark -b transparent
```

Scale PNG output (improves readability):

```sh
npx -p @mermaid-js/mermaid-cli mmdc -i "in.mmd" -o "out.png" -s 2
```

## Troubleshooting (Puppeteer / Chromium)

If `mmdc` cannot launch Chromium/Chrome (or you need to pin a specific browser), pass a Puppeteer config file via `-p` / `--puppeteerConfigFile`.

1. Copy `references/puppeteer-config.example.json` to `puppeteer-config.json` and set `executablePath`.
2. Render with:

```sh
npx -p @mermaid-js/mermaid-cli mmdc -p "puppeteer-config.json" -i "in.mmd" -o "out.svg"
```
