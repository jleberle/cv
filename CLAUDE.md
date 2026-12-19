# cv — session notes

Operational knowledge for working on this repo. README.md documents the build
targets and source layout; this file is the things that will bite you.

## Publishing safeguards

See [Publishing](README.md#publishing) for the two-repository workflow.
Edit the CV source here. Both files in `website/content/cv/` are generated
and will be overwritten. Use `make preview` to inspect a local build.

Keep `.NOTPARALLEL` and the prerequisite order in `publish`. Repository checks
must finish before date stamping, and the website push must succeed before
the source push. GPG signing can still fail after the files are built.

## Section order is the filename glob — there is no manifest

`SECTIONS := $(sort $(wildcard [0-9][0-9]-*.md))`. To reorder, rename. To add a
section, create `NN-name.md`. `meta.yaml` and `webheader.md` are excluded
precisely because they carry no numeric prefix — don't "fix" that by renaming
them.

`01-header.md` is filtered out of the *web* build (`WEB_SECTIONS`) only; it
still appears in the PDF.

## Publications are generated from Zotero, and not by `build`

```bash
make publications   # rewrites 04-publications.md from ~/Documents/Library
```

Deliberately **not** a prerequisite of `build`: it depends on the Zotero
library, not on files in this repo, so making it a dependency would make the
build non-reproducible and fail on any machine without the library. It
overwrites the file wholesale — review the diff before publishing.

It reads **two** exports and cross-references them by citation key:
`Library.json` (CSL-JSON, everything except tags) and `Library.bib` (BBT, the
only export carrying tags). Tags are the ontology — items are selected by
`CV: Book` / `CV: Book Chapter` / `CV: Article` / `CV: Book Review`. A
publication that silently fails to appear is almost always missing its `CV:`
tag in Zotero, not broken here.

## The PDF is reproducible, and that is load-bearing

`SOURCE_DATE_EPOCH` is pinned to the last commit; `gs` omits dates; `qpdf`
derives the `/ID` from content. An unchanged rebuild is byte-identical, which
is what keeps `make publish` from committing a new `cv.pdf` on every run.

```bash
make verify-reproducible   # builds twice into temp dirs and cmp's the bytes
```

Anything that reintroduces a timestamp (a new pandoc filter, a different PDF
post-processor) breaks this quietly — the build still succeeds, it just starts
producing a fresh binary every time. Run the check after touching the PDF
pipeline.

## Apple make is 3.81

`.SHELLFLAGS` is ignored, which is why `$(BUNDLE)/index.md`'s recipe sets
`set -o pipefail` inline instead. Without it a pandoc failure mid-pipe is
masked by `cat -s`'s exit status and `.DELETE_ON_ERROR` never fires, leaving a
truncated `index.md` that looks current. Don't refactor that to rely on
`.SHELLFLAGS`.

## Small things

- `update-date` is idempotent by design — it rewrites `meta.yaml` /
  `webheader.md` only if the stamp actually changed, so a same-month publish
  doesn't touch mtimes and doesn't force a rebuild.
- `pandoc --strip-comments` is what keeps parked `<!-- -->` entries out of the
  generated page. Removing it publishes every commented-out line.
- The web build needs `+definition_lists`; plain gfm flattens the work and
  education entries into paragraphs and the website loses the date column.
