# convert-pdfs-to-markdown

<p>
  <a href="LICENSE"><picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/badge/license-MIT-3b82f6.svg?variant=outline&mode=dark"><img alt="license: MIT" src="https://shieldcn.dev/badge/license-MIT-3b82f6.svg?variant=outline&mode=light"></picture></a>
  <a href="https://agentskills.io"><picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/badge/format-Agent%20Skill-8b5cf6.svg?variant=outline&mode=dark"><img alt="format: Agent Skill" src="https://shieldcn.dev/badge/format-Agent%20Skill-8b5cf6.svg?variant=outline&mode=light"></picture></a>
  <a href="https://github.com/hashimkarim/convert-pdfs-to-markdown/actions/workflows/test.yml"><picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/github/ci/hashimkarim/convert-pdfs-to-markdown.svg?workflow=test.yml&branch=main&variant=outline&mode=dark"><img alt="tests" src="https://shieldcn.dev/github/ci/hashimkarim/convert-pdfs-to-markdown.svg?workflow=test.yml&branch=main&variant=outline&mode=light"></picture></a>
</p>

An agent skill that turns PDFs (papers, reports, manuals, scans) into
Markdown your agent can read, with the figures pulled out as images and a
record of exactly which PDF each file came from.

It runs [Marker](https://github.com/datalab-to/marker) locally, pinned to
marker-pdf 1.10.1, with its full pipeline: layout detection, OCR where the
text layer is missing or broken, equations, tables and images. Nothing is
uploaded anywhere.

## Why not MarkItDown?

[MarkItDown](https://github.com/microsoft/markitdown) is a good general
converter for many formats. Its built-in PDF converter reads the embedded
text layer (pdfminer and pdfplumber) and guesses tables from word positions.
That loses a lot in technical documents:

| | convert-pdfs-to-markdown | MarkItDown's built-in PDF converter |
| --- | --- | --- |
| Scanned pages | Local OCR | No text (OCR is a separate plugin) |
| Equations | LaTeX | Flattened text |
| Tables | Table recognition model | Guessed from word alignment |
| Figures | Extracted, linked images | Dropped |
| Multi-column reading order | Layout model | Text-layer order |
| Source record | Checksum and settings per file | None |

The trade-off: Marker downloads models on first use, and is much slower on
a CPU than on a GPU. A measured benchmark is in progress; this table
describes features, not scores.

## Install

With the [skills CLI](https://github.com/vercel-labs/skills), for every
agent on your machine (Claude Code, Codex, Gemini CLI, Cursor and others):

```sh
npx skills add hashimkarim/convert-pdfs-to-markdown -g
```

Or copy `skills/convert-pdfs-to-markdown` into your agent's skills folder,
such as `~/.claude/skills/`.

Converting needs Python 3.10+ and [uv](https://docs.astral.sh/uv/getting-started/installation/)
(for `uvx`). A GPU is optional.

## Use

Ask your agent, for example:

```text
Convert the PDFs in papers/ to Markdown in notes/ and check a few pages against the originals.
```

Or run the wrapper yourself:

```sh
python3 skills/convert-pdfs-to-markdown/scripts/convert.py papers --output-dir notes --dry-run
```

Remove `--dry-run` to convert. Each PDF becomes `name.md`, a
`name_assets/` folder of images, and `name.source.json`. Options, outputs
and troubleshooting: [docs/usage.md](docs/usage.md).

## Origin

Split out of [thesis-skills](https://github.com/hashimkarim/thesis-skills),
where it started as the PDF step of a thesis workflow.

## License

MIT. Marker and its model weights have their own licenses; see the
[Marker repository](https://github.com/datalab-to/marker).
