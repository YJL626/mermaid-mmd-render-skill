# Mermaid CLI (`mmdc`) quick reference

This skill uses Mermaid CLI from `@mermaid-js/mermaid-cli`.

## Run via `npx` (no global install)

Show help:

```sh
npx -p @mermaid-js/mermaid-cli mmdc -h
```

Render a Mermaid file to SVG:

```sh
npx -p @mermaid-js/mermaid-cli mmdc -i "input.mmd" -o "output.svg"
```

## Common rendering options

Theme + transparent background:

```sh
mmdc -i "input.mmd" -o "output.png" -t dark -b transparent
```

Scale the rendered diagram (useful for PNG readability):

```sh
mmdc -i "input.mmd" -o "output.png" -s 2
```

Load Mermaid config from JSON:

```sh
mmdc -i "input.mmd" -o "output.svg" -c "mermaid-config.json"
```

Custom CSS:

```sh
mmdc --input "input.mmd" --cssFile "styles.css" -o "output.svg"
```

## Markdown input (.md)

If the input file ends in `.md`, `mmdc` can extract Mermaid charts from Markdown (fenced code blocks labeled `mermaid`, or `:::mermaid` blocks) and generate outputs.

Use `-a, --artefacts <dir>` to control where extracted artefacts are written.

## Puppeteer / Chromium configuration

Mermaid CLI uses Puppeteer. If the default Chromium/Chrome setup fails (or you need a specific Chrome), pass a Puppeteer config JSON with `-p` / `--puppeteerConfigFile`.

Example config:

- `references/puppeteer-config.example.json`

Example command:

```sh
mmdc -p "puppeteer-config.json" -i "input.mmd" -o "output.svg"
```
