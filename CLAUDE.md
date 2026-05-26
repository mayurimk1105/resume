# Claude Code Instructions

These instructions apply to the whole repository. They intentionally mirror `AGENTS.md` so Claude Code receives the same project context as Codex and OpenCode.

## Project Purpose

This is Mayuri Kulkarni's public resume repository. It contains the LaTeX source and rendered PDF for a professional, one-page, ATS-friendly software engineering resume.

The resume is used for job applications, so accuracy matters more than decoration.

## Primary Files

- `Mayuri_Kulkarni_Resume.tex` is the canonical resume source.
- `Mayuri_Kulkarni_Resume.pdf` is the rendered resume that should stay in sync with the `.tex` file when rendering is available.
- `README.md` explains the repository for humans.
- `AGENTS.md` is read by Codex and OpenCode.
- `CLAUDE.md` is read by Claude Code.

## Resume Editing Rules

- Keep the resume one page.
- Keep the layout simple, single-column, and ATS-friendly.
- Do not use text boxes, multi-column layouts, icons, images, charts, or decorative graphics.
- Do not invent employers, titles, dates, metrics, certifications, projects, or achievements.
- If stronger impact bullets need numbers or business outcomes that are not already in the repo, ask Mayuri for the missing facts.
- Proofread every edited section for spelling, grammar, punctuation, tense consistency, capitalization, spacing, and recruiter readability before finishing.
- Preserve public contact/profile links unless explicitly changed:
  - Email: `mayurimk.1105@gmail.com`
  - Portfolio: `https://mayurimk1105.github.io/portfolio/`
  - GitHub: `https://github.com/mayurimk1105`
  - LinkedIn: `https://www.linkedin.com/in/mayurimk1105`
- Treat this as a public repository. Do not add private addresses, IDs, internal client names, secrets, credentials, or confidential project details.

## LaTeX Constraints

- Target Overleaf with `pdfLaTeX`.
- Use only standard TeX Live packages that work on Overleaf.
- Do not add local-only dependencies, custom fonts, generated images, or nonstandard build steps.
- Do not install new dependencies. If a dependency, package, CLI tool, font, or system utility seems necessary, ask Mayuri first and wait for approval.
- Prefer semantic text and standard section headings over visual tricks.
- Keep extracted PDF text readable for applicant tracking systems.
- Avoid committing auxiliary build files such as `.aux`, `.log`, `.out`, `.fls`, and `.fdb_latexmk`.

## Build And Verification

If LaTeX is already installed locally, build with:

```sh
latexmk -pdf -interaction=nonstopmode Mayuri_Kulkarni_Resume.tex
```

Clean auxiliary files with:

```sh
latexmk -c Mayuri_Kulkarni_Resume.tex
```

If local LaTeX tooling is missing, do not install dependencies. Leave the `.tex` updated and note that Overleaf should be used to render the PDF.

Before finishing any resume change, verify as much as available:

- The PDF renders successfully.
- The PDF is exactly one page.
- The PDF text can be copied or extracted in a sensible reading order.
- The rendered PDF visually reflects the intended change, not just the `.tex` source.
- The rendered PDF does not have overfull text, awkward wrapping, clipped lines, missing links, or layout drift.
- All edited content has been proofread after rendering.
- The `.tex`, `.pdf`, and `README.md` are consistent.
- `git status --short` contains only intentional files.

If the PDF cannot be rendered locally, do not claim it was validated. State that local PDF validation was not possible and that the updated `.tex` should be rendered in Overleaf.

## Writing Style

- Use concise, recruiter-friendly bullets with strong verbs.
- Prioritize backend, API, Java, Apigee, security, CI/CD, Kubernetes, observability, and production delivery keywords.
- Keep wording factual and specific.
- Prefer measurable impact only when the source facts are known.
- Avoid buzzword stuffing, first-person language, and long paragraphs.
- Use present tense for the current role and past tense for previous roles unless the responsibility is ongoing.
- Keep bullet points accomplishment-oriented: action, scope, technology, and outcome where known.
- Prefer standard resume headings such as `Professional Summary`, `Technical Skills`, `Professional Experience`, and `Education`.
- Optimize for software engineering roles while preserving Mayuri's API/backend specialization.
- Keep skills aligned with evidence in the experience section.
- Avoid tables, skill bars, photos, personal attributes, objective statements, references, and dense keyword lists.
- Use consistent date formatting, punctuation, title casing, and technology names.

## Resume Development Best Practices

- Lead with role fit: make backend engineering, API platform work, Java, Apigee, cloud-native deployment, security, and CI/CD easy to find.
- Keep the summary short and targeted to software engineering jobs.
- Put the strongest and most recent experience first.
- Make bullets specific enough to show ownership without exposing confidential employer or client details.
- Include metrics only when they are true and sourceable; otherwise use precise qualitative impact.
- Prefer keywords that recruiters and ATS systems search for, but integrate them naturally into skills and experience.
- Keep the PDF highly readable at normal zoom with clear section breaks and enough white space.
- Preserve clickable links in the PDF and visible URL text in the source.
- Review the final PDF as a recruiter would: scan top third, skills, recent role, and education.

## Agent Maintenance

When changing agent instructions, update both `AGENTS.md` and `CLAUDE.md` so Codex, OpenCode, and Claude Code receive equivalent guidance.
