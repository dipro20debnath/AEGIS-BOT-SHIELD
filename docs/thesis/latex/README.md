# B.Sc. thesis (LaTeX)

`thesis.tex` is the full thesis, in the same style as `docs/thesis_proposal.tex`. `thesis.pdf` is the
built copy; rebuild it after any change.

## Build

- **Overleaf:** upload this folder (`thesis.tex`, `chapters/`, `figures/`) as a zip and compile with pdfLaTeX.
- **Locally:** `latexmk -pdf thesis.tex` (or run `pdflatex thesis.tex` twice).

## Layout

| File | Content |
|---|---|
| `chapters/00_frontmatter.tex` | Title page, declaration, approval, acknowledgement, abstract |
| `chapters/01_introduction.tex` … `08_conclusion.tex` | Chapters 1–8 |
| `chapters/references.tex` | References (IEEE style) |
| `chapters/appendix_features.tex` | Appendix A, generated from `contracts/features.json` |
| `chapters/appendix_study.tex` | Appendix B: consent, surveys, reproducibility |
| `figures/` | Figures copied from `docs/thesis/results/` and `docs/thesis/irb/screenshots/` |

Every number in the thesis comes from `docs/thesis/THESIS_NOTES.md` and `docs/thesis/results/`.

## Before submitting

- Check the department's format rules (margins, spacing, page order, binding) and adjust `thesis.tex`.
- Read the acknowledgement and change it to your own words.
- Sign and date the declaration; the supervisor signs the approval page.
- Run the department's plagiarism check.
