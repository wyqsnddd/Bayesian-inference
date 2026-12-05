# Repository Guidelines

## Project Structure

Edit `main.tex` for changes to the paper on Bayesian inference for external contact estimation. It contains the method, experiments, and appendix. All manuscript inputs live in the repository root. `IEEEtran.cls` supplies the conference layout, `references.bib` holds the bibliography, and `fig_*.pdf` files are the figure assets. Use `main.tex` as the build entry point. The local `backup.tex` is untracked.

## Build and Validate

Run the following from the repository root with pdfLaTeX and BibTeX installed. The first pass records citation keys, BibTeX generates the bibliography, and the final two passes resolve citations and cross-references.

```sh
pdflatex -halt-on-error main.tex
bibtex main
pdflatex -halt-on-error main.tex
pdflatex -halt-on-error main.tex
```

The repository has no automated test suite or coverage target. Check `main.log` for undefined references and overfull boxes, and check `main.blg` for missing bibliography entries. Open `main.pdf` and inspect the affected pages at publication size. For equation or figure edits, check column fit, panel labels, and caption placement.

## LaTeX Style and Naming

Use two spaces inside figure environments and for fields in BibTeX entries. Give cross-reference labels a type prefix and a hyphenated description, such as `sec:contact-priors`, `eq:contact-evidence-integral`, or `fig:force-prior`. Place figure labels after captions. Name figure files with lowercase words separated by underscores, as in `fig_force_prior.pdf`. Follow the author–year–keyword pattern for citation keys, such as `manuelli2016localizing`.

## Commits and Pull Requests

The only recorded commit subject is `initial`. Use a short, descriptive subject for new changes, such as `Clarify the contact prior derivation`. In a pull request, identify the affected section or figure, explain the reason for the change, and summarize the build and visual checks. Include updated figure assets when relevant and keep generated manuscript files out of the commit.
