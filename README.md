# CV

Source for Jared L. Eberle's curriculum vitae. One set of section partials
builds **two** outputs from a single source:

- **`cv.pdf`** — a web-optimized PDF (font-subset, compressed, linearized for
  Fast Web View).
- **A Hugo page** — the full CV rendered as a web page, with a link to the PDF.

Both outputs are written into the [website repo](https://github.com/jleberle/website)
as a Hugo [page bundle](https://gohugo.io/content-management/page-bundles/) at
`content/cv/` (`index.md` + `cv.pdf`). The website checkout defaults to
`~/git/website`. Set `WEBSITE_REPO` to change it or use `make publish WEBSITE=/path/to/site` for a single run.
`make publications` reads `ZOTERO_LIBRARY_BIB` and `ZOTERO_LIBRARY_JSON`
(defaults in `~/Documents/Library`) and finds the CSL style under `DOTFILES_DIR`
(default `~/git/dotfiles`). Explicit generator arguments take priority.

## Dependencies

| Tool | Role |
|------|------|
| [pandoc](https://pandoc.org/) | Markdown → PDF and Markdown → GitHub-flavored Markdown |
| [Tectonic](https://tectonic-typesetting.github.io/) | LaTeX engine (fetches the needed TeX packages itself; no TeX Live install) |
| [Ghostscript](https://www.ghostscript.com/) (`gs`) | Subset fonts + compress the PDF |
| [qpdf](https://qpdf.sourceforge.io/) | Linearize the PDF (Fast Web View) |
| `make` (GNU Make) | Task runner |

On macOS: `brew install pandoc tectonic ghostscript qpdf`. The first PDF build
needs network access (Tectonic downloads its TeX package bundle into
`~/.cache/Tectonic`, then reuses that cache). Once that first build has
succeeded on a machine, every later build — including `make -B build`, `make
preview`, and `make verify-reproducible` — is fully offline.

`make push` and `make pushweb` sign commits with GPG (`git commit -S`). A configured, available GPG key is required; without one those targets will fail.

Known-good versions (last verified 2026-07-29): pandoc 3.10.1, Tectonic
0.17.0, Ghostscript 10.07.1, qpdf 12.3.2. Not enforced by the build — recorded
here so a future rebuild that looks subtly different has a baseline to diff
against. Update this line whenever you rebuild on a new machine.

## Source layout

```
01-header.md        Contact info (no heading; the title block lives in meta.yaml)
02-work.md          ## Academic Employment
03-education.md     ## Education
04-publications.md  ## Publications        (wrapped in ::: {.hang} for web indents)
05-conferences.md   ## Conference Papers   (wrapped in ::: {.hang} for web indents)
06-media.md         ## Media Appearances
07-teaching.md      ## Courses Taught
08-awards.md        ## Awards
09-service.md       ## Service
10-orgs.md          ## Professional Organizations
11-references.md    ## References
meta.yaml           PDF title/subtitle/author/date metadata
webheader.md        Hugo front matter + "Download the PDF" link (prepended to the web page)
Makefile            Build + publish targets
```

**Section order is determined by the numeric filename prefix.** The Makefile
builds from `$(sort $(wildcard [0-9][0-9]-*.md))`, so the filenames are the
single source of truth for ordering — there is no separate manifest to keep in
sync. Each numbered partial (except the header) opens with its own `##` heading.

`meta.yaml` and `webheader.md` have no numeric prefix, so they are deliberately
excluded from the section glob.

## Building

```sh
make check               # check dependencies (also the default for plain make)
make preview             # build both outputs in ./preview/
make verify-reproducible # compare two independent PDF builds
make publications        # overwrite 04-publications.md from Zotero, then review the diff
make build               # write both outputs into the website checkout
make pdf                 # write only the PDF
make web                 # write only the web page
```

Use `make preview` to review changes without touching the website. To force a
fresh preview, run `make -B preview`.

### How the build works

- **PDF (`make pdf`)**
  1. `pandoc --metadata-file=meta.yaml <sections> -o cv-raw.pdf` (via Tectonic).
  2. `gs -dPDFSETTINGS=/ebook …` subsets fonts and compresses streams (~75% smaller).
  3. `qpdf --linearize …` reorganizes for Fast Web View → `content/cv/cv.pdf`.
  - The `cv-raw.pdf`/`cv-opt.pdf` intermediates are auto-deleted; `.DELETE_ON_ERROR`
    removes a partial output if any step fails.

- **Web page (`make web`)**
  1. `pandoc <sections> -t gfm` renders the body as GitHub-flavored Markdown.
  2. `webheader.md` (front matter + PDF link) is prepended → `content/cv/index.md`.

## Adding or reordering a section

1. Create a `NN-name.md` file with a `## Heading`, numbered for its position.
2. Renumber neighbors if needed (any gap/order is fine — the glob sorts them).
3. Run `make preview` and review both outputs.

## Publishing

Run `make publish` with your signing key available. Both checkouts must be on
`main` with an `origin` remote and no unrelated staged changes. The command
checks both repositories before updating dates and rebuilding. It publishes
the website first, then pushes the CV source.

If a push fails, check `git status` and the latest commit in both repositories
before retrying. `make pushweb` handles the two generated website files and
`make push` handles the CV sources. Both skip empty commits.

## Notes

- **Hanging indents:** publication and conference entries use `\hangindent` for
  the PDF. On the web both the raw LaTeX and the surrounding `::: {.hang}`
  wrapper are dropped (the web recipe strips the `<div class="hang">` … `</div>`
  lines), so those entries render as plain paragraphs with no hanging indent.
- **Reproducibility:** builds are byte-stable. `SOURCE_DATE_EPOCH` (pinned to
  the last source commit) fixes the LaTeX timestamps, Ghostscript omits its
  info dates, and qpdf writes a content-derived `/ID` — so rebuilding without
  content changes reproduces `cv.pdf` exactly, and a no-op
  `make publish` creates no website commit. Run `make verify-reproducible` to
  check this directly (builds `cv.pdf` twice into throwaway dirs and diffs the
  bytes).
- **Build verification:** GitHub runs CodeQL. Verify the CV locally with
  `make check && make preview && make verify-reproducible`. The legacy
  `.woodpecker.yml` describes those checks for a separate Woodpecker
  installation. GitHub Actions does not run that file.
- **License:** the MIT license covers this repo's *build tooling*
  (`Makefile`, `template.tex`, and the pandoc/Hugo plumbing) — reuse it
  freely as a pandoc+Tectonic CV template. The CV's own text (`02-work.md`
  through `11-references.md`: employment history, publications, awards, etc.)
  is Jared Eberle's biographical content, not software, and isn't meant to be
  covered by the same grant.

See the [maintenance notes](MAINTENANCE.md) for section ordering, Zotero imports, and reproducible PDFs.
