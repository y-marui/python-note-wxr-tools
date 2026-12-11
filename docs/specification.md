---
description: Specification of the note-wxr-tools commands: the round-trip goal, command list and common rules, WXR-to-front-matter property mapping, output layout, filename rules, lossy policy, manifest, and validation. Read it before changing any command's behavior; the --against/--into import and the note-md-to-wxr output are in separate files linked from it.
read_when: changing or testing note-wxr-to-md, note-md-to-wxr or note-wxr-validate behavior, filenames, manifest, or validation
---

# Specification

Conversion between a note.com WXR export and Markdown manuscripts.
Tracking issue: [#1](https://github.com/y-marui/python-note-wxr-tools/issues/1).
Origin: [y-marui/obsidian-vault#7](https://github.com/y-marui/obsidian-vault/issues/7).

Implementation is split across #2 (`note-wxr-to-md`), #3 (`note-md-to-wxr`),
#4 (`note-wxr-validate`, manifest), #5 (tests), #6 (`--image-map`,
`--allow-lossy`), #7 (`--against`) and #21 (`--into`).

## Specification Documents

This file holds the goal, commands, property mapping, output layout, filenames,
lossy policy, manifest and validation. The rest is split out:

- [specification-import.md](specification-import.md): the `--against` report
  and the `--into` import of `note-wxr-to-md`.
- [specification-md-to-wxr.md](specification-md-to-wxr.md): the
  `note-md-to-wxr` output, the sidecar and regeneration rule, the Markdown
  body, and the account-level `.note-channel.json`.

## Goal

An unedited note WXR export goes through `note-wxr-to-md` and then
`note-md-to-wxr` and comes back **byte-identical**: both every
`content:encoded` value and the whole XML file.

Output that uses `--image-map` (#6) is outside this guarantee.

## Commands

All commands share the `note-` prefix.

| Command | Purpose |
|---|---|
| `note-wxr-to-md <export.zip\|dir> --out <dir>` | WXR export to Markdown manuscripts and images (sidecars with `--with-sidecar`) |
| `note-wxr-to-md <export.zip\|dir> --into <posts dir>` | Add new articles to an existing posts directory |
| `note-md-to-wxr <article.md>... --out <dir>` | Manuscripts back to a note-importable ZIP |
| `note-wxr-validate <dir>` | Check manuscripts against this specification |

Common rules:

- Existing files are never overwritten unless `--force` is given.
- Output is never written into the consuming repository unless the target is
  named explicitly with `--out` or `--into`.
- `note-md-to-wxr` takes explicit article paths only (no batch input file).
- `note-md-to-wxr` runs the validator first and refuses to write on failure.
- Every command writes a `manifest.json` next to its output (see Manifest).

## Property mapping

Each article's front matter is derived from the WXR `<item>`:

| Front matter property | WXR source | Notes |
|---|---|---|
| `title` | `title` | Equals the filename stem (see Filenames) |
| `note_title` | `title` | Only when the stem is the filename-safe form of a different original title; `note-md-to-wxr` uses it as the item title |
| `account` | `wp:author_login` | |
| `platform_post_id` | `guid` | Unique per article |
| `publication_url` | `link` | Omitted for drafts |
| `platform_created_at` | `wp:post_date` | ISO 8601 with `+09:00` |
| `platform_updated_at` | `wp:post_modified` | ISO 8601 with `+09:00` |
| `publication_status` | `wp:status` | `publish` becomes `published`, `draft` stays `draft`; any other value fails |
| `platform` | fixed | `note` |
| `origin` | fixed | `note.com export` |

`account` is the `wp:author_login` of the channel's single `wp:author`
(an export with several authors fails). An export ZIP or directory must
contain exactly one XML file.

The remaining item fields are constant or derived (see the `note-md-to-wxr` output section of [specification-md-to-wxr.md](specification-md-to-wxr.md)); the optional sidecar keeps them verbatim.

## Output layout

~~~text
<out>/<account-folder>/
  .note-channel.json
  <title>.md
  <title>.note.json          (only with --with-sidecar)
  <title>-img/<image files>
  manifest.json
~~~

- `<account-folder>` is the account name with `_` replaced by `-`.
- Images referenced as `/assets/<file>` in the export are copied into
  `<title>-img/` and referenced from the Markdown by relative path.
- `note-md-to-wxr` writes a ZIP with the same layout as a note export
  (`note-<account>-N.xml` and `assets/`). Image references stay
  `/assets/...` by default.

## Filenames

- Characters unusable in filenames become their full-width forms
  (`/` to `／`, `:` to `：`, and so on).
- An empty title becomes `無題 (YYYY-MM-DD <guid first 6 chars>)`, with the
  date from `platform_created_at` (for example `無題 (2026-03-18 n8bd10)`).
- Every article that shares its title with another gets
  ` (<guid first 6 chars>)` appended, so the names do not depend on article
  order and re-running gives the same filenames. Other titles are unchanged.
- The generated title is written to the front matter `title`.
  `--rename "<guid>=<new title>"` overrides it explicitly.
- A name that still collides (for example with a renamed title) fails.
- The account folder name replaces `_` with `-`.

## Lossy policy

| Situation | Default | With `--allow-lossy` |
|---|---|---|
| Dropped metadata (an item field not representable, or, without `--with-sidecar`, one that differs from the constants of `note-md-to-wxr`) | failure | warning |
| Missing image attachment | failure | warning |
| Unresolved image URL | failure | warning |
| `guid` collision | failure | warning |
| Unknown HTML element | warning (kept as raw HTML) | warning |

Both `note-wxr-to-md` and `note-md-to-wxr` accept `--allow-lossy`. In
`note-md-to-wxr` it downgrades a missing image file, an unresolved image
URL and a duplicate `platform_post_id` (a `guid` collision) to warnings; a
missing image is then left out of the ZIP. The validator applies the same
downgrade to a folder whose manifest records `allow_lossy`.

With `--allow-lossy`, downgraded failures are recorded in the manifest.
Anything not expressible in Markdown stays as raw HTML so the body is not
lost.

## Manifest `manifest.json`

Written next to every tool output (`note-wxr-to-md` writes it into the
account folder). JSON with these keys:

| Key | Content |
|---|---|
| `manifest_version` | `1` |
| `tool` | `name` and `version` of this package |
| `command` | The command that wrote it |
| `allow_lossy` | Whether `--allow-lossy` was used (downgraded failures are in `warnings`) |
| `inputs` | `path` and `sha256` of each input file: the export XML and every copied `assets/<file>` |
| `article_count`, `image_count` | Counts of articles and image files written |
| `total_size` | Total bytes of the image files written |
| `articles` | Per article: `guid`, `title` (filename stem) and `body_sha256` (hash of the manuscript body, that is the text after the front matter) |
| `body_sha256` | Overall body hash: SHA-256 of the per-article body hashes, ordered by `guid` and joined by newlines |
| `warnings` | Warnings raised by the run |

`note-wxr-validate` checks a manifest when one exists (it is not required).
Manuscripts may be edited or added after conversion, so per-article
differences (a changed body hash, a missing or unlisted article) are
warnings; only a manifest whose overall hash contradicts its own article list
is an error.

## Validation

`note-wxr-validate <dir>` takes the account folder and reports every problem
at once. It exits 1 if there is any error. Only `*.md` files other than
`README.md` and hidden files are manuscripts; `README.md` is account
documentation and is ignored. It checks:

- Required properties are present and consistent: `title` (equal to the
  filename stem), `account`, `platform_created_at` and
  `platform_updated_at` (ISO 8601 with an offset), `publication_status` (one
  of `draft`, `published`, `needs_update`), `platform` (`note`) and `origin`.
  A `published` article also needs `publication_url`. `platform_post_id` is
  optional (articles made in Obsidian have none) but unique when present.
- Every image reference (Markdown and `<img>`) points to an existing file
  under `<title>-img/`. A remote URL, a path elsewhere or a missing file is an
  error, or a warning when the manifest says `allow_lossy`.
- A sidecar, if present, has the expected structure and its block HTML
  concatenates to its `body_sha256`. Block Markdown hashes are not compared:
  they differ from the manuscript once a block is edited, which is what the
  regeneration rule relies on. A missing sidecar is fine.
- A manifest, if present, matches the disk. Differing articles (`guid`,
  `title`), per-article body hashes, `article_count`, and stale `image_count`
  or `total_size` are warnings, since manuscripts and images change after
  conversion; an overall body hash that contradicts the manifest's own
  articles is an error.

## Dependencies

No third-party runtime dependency at first (standard library only). Any
later dependency must be permissively licensed and actively maintained, so
that the project can be made closed later.
