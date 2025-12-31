# mermaid-mmd-render

[English](README.md) | 简体中文

此目录是一个 Codex skill：使用 Mermaid CLI（`@mermaid-js/mermaid-cli` / `mmdc`）通过 `npx` 将 Mermaid 源文件（`.mmd` / `.mermaid`）或 Markdown（`.md`）中的 Mermaid 代码块渲染为图片资源（SVG/PNG/PDF）。

## 主要文件

- `SKILL.md`：此技能的主要说明（建议从这里开始）。
- `references/mermaid-cli.md`：`mmdc` 参数速查。
- `references/puppeteer-config.example.json`：Puppeteer/Chromium 配置示例。

## 快速开始（单文件渲染）

1. 选择输出格式：通过输出文件扩展名决定（`.svg` / `.png` / `.pdf`）。
2. 使用 Mermaid CLI 渲染：

```sh
npx -p @mermaid-js/mermaid-cli mmdc -i "path/to/diagram.mmd" -o "path/to/diagram.svg"
```

提示：在 Windows 下建议始终给路径加引号（路径中空格、中文等很常见）。

## 常用参数示例

主题与透明背景：

```sh
npx -p @mermaid-js/mermaid-cli mmdc -i "in.mmd" -o "out.png" -t dark -b transparent
```

放大 PNG（提高可读性）：

```sh
npx -p @mermaid-js/mermaid-cli mmdc -i "in.mmd" -o "out.png" -s 2
```

## 故障排查（Puppeteer / Chromium）

如果 `mmdc` 无法启动 Chromium/Chrome，或需要指定浏览器路径，可使用 `-p` / `--puppeteerConfigFile` 传入 Puppeteer 配置文件。

1. 复制示例配置 `references/puppeteer-config.example.json` 为 `puppeteer-config.json` 并修改 `executablePath`。
2. 使用如下命令渲染：

```sh
npx -p @mermaid-js/mermaid-cli mmdc -p "puppeteer-config.json" -i "in.mmd" -o "out.svg"
```

