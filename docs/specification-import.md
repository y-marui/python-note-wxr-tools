---
description: Specification of note-wxr-to-md's --against report (read-only comparison of an export with an existing posts directory) and --into import (applying an export to a posts directory: new, unchanged, different and needs_update cases, manifest and channel-file updates). Read it before changing those modes.
read_when: changing or testing note-wxr-to-md --against or --into
---

# Specification: --against and --into

Part of the specification; see [specification.md](specification.md) for the goal, property mapping, filenames and manifest.

## Difference report `--against`

`note-wxr-to-md <export> --against <posts dir>` is a report-only mode for
migrating manuscripts that were imported by hand. It cannot be combined with
`--out` and writes nothing; the posts directory is only ever read, so
hand-written properties such as `editorial_note` are safe.

- Manuscripts under the posts directory (searched recursively) are matched to
  export articles by `platform_post_id`. Files without front matter or
  without that property are ignored; a duplicate id is a warning.
- For each matched article it lists property differences (a generated
  property that is missing or has another value; extra properties in the posts
  file are ignored) and a unified diff of the body. Block `name` and `id`
  attributes in HTML are ignored, since hand imports dropped them. A long diff
  is cut after 40 lines.
- It also lists articles that are new in the export and manuscripts that are
  only in the posts directory, limited to those without an `account` or with
  the export's account (`_` and `-` are treated alike).
- Empty and duplicate titles are named automatically (see Filenames in [specification.md](specification.md)), so the
  report can still be produced. Other problems, such as a missing image, still
  fail unless `--allow-lossy` is given.
- The exit code is 0 whether or not differences are found; it is a report.

## Import into a posts directory `--into`

`note-wxr-to-md <export> --into <posts dir>` applies the export to an existing
posts directory without manual merging. Articles are matched to manuscripts
(searched recursively) by `platform_post_id`, as in `--against`.

- New article (no manuscript with that id): the manuscript and images (and the
  sidecar with `--with-sidecar`) are written under `<posts dir>/<account>/` (the account folder name replaces
  `_` with `-`).
- Matched and unchanged (no difference as defined for `--against`): skipped.
- Matched and different: nothing is written. The difference report is printed
  as for `--against` and the exit code is 1. With `--force` the manuscript,
  its images (and sidecar, with `--with-sidecar`) are overwritten in place; the existing file name is
  kept, and front matter properties the export does not define (such as
  `editorial_note`, including multi-line values) are copied back.
- Matched and different, but the existing manuscript has
  `publication_status: needs_update` (local edits not on note yet): never
  overwritten, even with `--force`. It is listed as `kept (needs_update)` in
  the summary and does not affect the exit code. `--overwrite-needs-update`
  lifts this protection, after which the manuscript follows the rule above
  (overwritten only with `--force`).
- Files that exist only in the posts directory are never deleted.
- A new article whose file name is already taken by another file fails, and
  nothing is written (use `--rename`).
- Matched articles that are left untouched (unchanged, or kept as
  `needs_update`) still get the files they lack, so the account can be
  re-exported: missing images under `<title>-img/` are written from the
  export, and the `.md` is never touched. With `--with-sidecar` a missing
  `<title>.note.json` is written too; for kept articles it holds the export's
  original blocks, which the regeneration rule expects (edited blocks are
  regenerated from the manuscript). An existing sidecar is replaced only with
  `--force`; existing images are kept. The summary reports
  `sidecars written N`.
- `<account>/manifest.json` is rewritten after each run to describe the
  manuscripts now in the account folder (articles, body hashes, counts),
  including those that exist only in the posts directory, so
  `note-wxr-validate` and `note-md-to-wxr` accept the folder. It is left
  untouched when the article list and counts are already current (body hashes
  are ignored, so editing a manuscript does not rewrite it). `command` is
  `note-wxr-to-md --into`, and `inputs` lists the export's files. Manuscripts
  that cannot be read are not listed, so validation still reports them.
- `<account>/.note-channel.json` is created when missing, so an imported
  account can be re-exported with `note-md-to-wxr`. When it exists, the
  `channel` and `author` fields are replaced by the export's and `guids`
  keeps its order with new guids appended; nothing is removed, and other keys
  are kept. An unreadable file fails before anything is written. The summary
  line ends with `channel created`, `channel updated` or `channel unchanged`.
- Not combinable with `--out` or `--against`. Filenames follow the Filenames
  rules in [specification.md](specification.md); the exit code is 0 when nothing differs.
