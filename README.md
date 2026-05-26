# Resume

This repository contains the public LaTeX source and rendered PDF for Mayuri Kulkarni's software engineering resume.

## Files

- `Mayuri_Kulkarni_Resume.tex` - ATS-friendly, one-page LaTeX resume source.
- `Mayuri_Kulkarni_Resume.pdf` - Rendered resume PDF.
- `AGENTS.md` - Agent instructions for Codex and OpenCode.
- `CLAUDE.md` - Project memory and instructions for Claude Code.

## Links

- Portfolio: <https://mayurimk1105.github.io/portfolio/>
- GitHub: <https://github.com/mayurimk1105>
- Email: <mayurimk.1105@gmail.com>
- LinkedIn: <https://www.linkedin.com/in/mayurimk1105>

## Rendering

The resume is designed to compile on Overleaf with a standard TeX Live environment. Use `pdfLaTeX` as the compiler.

For local rendering, if LaTeX is already installed:

```sh
latexmk -pdf Mayuri_Kulkarni_Resume.tex
```

Generated auxiliary files are intentionally not required for the repository.

## Agent-First Development

This repository is set up so coding agents can make resume updates without needing extra explanation each time.

- Codex and OpenCode should read `AGENTS.md`.
- Claude Code should read `CLAUDE.md`.
- Agent instructions define the resume goals, editing constraints, build command, verification checklist, and public-data safety rules.

When changing the resume source, agents should keep the PDF in sync when local LaTeX tooling is already available. If local rendering is not available, agents should not install dependencies; the `.tex` file should remain Overleaf-compatible.

Agents must proofread changed content and validate the rendered PDF before finishing when rendering is available. If an agent needs a new dependency, package, CLI tool, font, or system utility, it should ask first rather than installing it.
