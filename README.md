# Marking with assessR

A psyTeachR-style Quarto book that teaches staff how to write and mark
auto-assessed R assignments with the assessR pipeline.

## Building the book

```
quarto render
```

The site is written to `docs/`, ready for GitHub Pages (serve from `/docs` on
the default branch). Commit `docs/` and `_freeze/`.

## What is where

- `index.qmd`, `01-how.qmd` to `10-late.qmd`: the chapters.
- `app-*.qmd`: the reference appendices.
- `downloads/assessr_template.zip`: the blank pipeline template.
- `downloads/assessr_example.zip`: the template with the worked example (the
  Sleep Study Portfolio) in place. All data and submissions are invented.
- `images/marking/`: screenshots of the worked example's review pages, summary
  report and feedback report.
- `include/psyteachr.css`, `R/psyteachr_setup.R`: psyTeachR house files. Do not
  edit.

## When the pipeline changes

The two zips are copies of the pipeline template. After a change to
`assessr_pipeline.qmd`, rebuild both, re-run the worked example, and check the
console output and screenshots quoted in the chapters still match.

## Still to do before publishing

- Check the title and author in `_quarto.yml`. `repo-url` points at `emilynordmann/assessr-book`; change it, and the URL in `license.qmd`, if the book moves to the psyTeachR organisation.
- Add a hex logo (`images/logos/logo.png`) and favicon, then add `cover-image`,
  `image` and `favicon` to `_quarto.yml`.
- Check the Moodle menu names in chapters 6 and 9 against your Moodle.
- Add the Zenodo DOI to `license.qmd` once the repository is archived.
