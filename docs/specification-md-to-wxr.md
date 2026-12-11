---
description: Specification of note-md-to-wxr and the data it relies on: the output ZIP and manifest, --image-map, the WXR field source table, the optional sidecar and its regeneration rule, the Markdown body subset, and the account-level .note-channel.json. Read it before changing the Markdown-to-WXR conversion.
read_when: changing or testing note-md-to-wxr, the sidecar, the Markdown body subset, or .note-channel.json
---

# Specification: note-md-to-wxr

Part of the specification; see [specification.md](specification.md) for the goal, property mapping, filenames, lossy policy, manifest and validation.

## `note-md-to-wxr` output

`note-md-to-wxr <article.md>... --out <dir>` takes articles from one account
folder and writes, into `<dir>`:

- `note-<account>-1.zip` holding `note-<account>-1.xml` and `assets/<file>`.
  Only images still referenced by the rebuilt bodies are included; each is
  read from `<title>-img/<file>`. The ZIP entries have a fixed timestamp.
- `manifest.json` describing that output (`command` is `note-md-to-wxr`).
  `articles[].body_sha256` is the hash of the rebuilt `content:encoded`.

`--image-map <map.json>` replaces the `/assets/<file>` references of the
rebuilt bodies with public HTTPS URLs, for re-importing into note. The map is
a JSON object of `{"<file>": "https://..."}` (a `/assets/` prefix on the key
is accepted). Every image referenced must be mapped and every URL must be
`https://`, otherwise nothing is written. No images are packed into the ZIP,
and the manifest records `image_map.replaced` (the number of references
replaced) and the map file's hash. Output made with this option is outside
the byte-exact guarantee. Local files are never published automatically.

It runs the validator on the whole account folder first and refuses to write
on any error. `<item>` elements follow the `guids` order of
`.note-channel.json`, and only the given articles are included; a guid missing
from that list is an error.

WXR fields are rebuilt from the front matter, the Markdown body and
`.note-channel.json`. The sidecar is not needed; when
`<title>.note.json` exists it is still read (see below).

| WXR field | Source |
|---|---|
| `title` | Front matter `note_title`, else the front matter `title` (with a sidecar: its `title`, unless the manuscript was renamed) |
| `link` | Front matter `publication_url`, else `<channel link>/n/<guid>` |
| `guid` | `platform_post_id`; without it, `n` plus the first 12 hex digits of SHA-256 of `<account>/<title>` (stable, so re-exports keep the id) |
| `wp:post_date`, `wp:post_modified` | `platform_created_at`, `platform_updated_at` (local part) |
| `wp:post_date_gmt`, `wp:post_modified_gmt` | The same values converted to UTC |
| `pubDate` | `platform_created_at` in RFC 2822 form |
| `wp:status` | `draft` for `draft`; `publish` for `published` and `needs_update` |
| `wp:post_id` | Sequence number (1, 2, ...) in output order |
| `dc:creator` | The channel `title` of `.note-channel.json` |
| `wp:post_type`, `wp:post_parent`, `wp:menu_order`, `wp:is_sticky`, `wp:comment_status`, `wp:ping_status`, `wp:post_password`, `excerpt:encoded`, `description` | Constants: `post`, `0`, `0`, `0`, `open`, `open`, empty, empty, empty (the same in all real exports checked) |
| `wp:post_name` | Empty |
| `content:encoded` | Every Markdown block converted to HTML (see below) |

Items are ordered by `platform_created_at` (then `guid`); the `guids` list of
`.note-channel.json` is no longer used. Element order and CDATA use follow
note's export format. Rebuilt bodies carry no `name`/`id` attributes, so the
output is not byte-identical to an export: the byte-exact round trip needs
`--with-sidecar`, where unedited blocks reuse their original HTML and
`pubDate` and the other fields come from the sidecar.

Known differences seen when importing a body without those attributes into
note: a paragraph containing only a URL is shown as a plain link instead of a
link card, and line breaks inside a `<blockquote>` were lost. The cause is not
confirmed by importing into note. What a real export shows for the same blocks:

- A link card source is `<p name="uuid"><a href="URL">URL</a></p>`. The rebuilt
  `<p><a href="URL">URL</a></p>` differs only by the `name` attribute.
- Blockquotes carry `<br>` line breaks in two shapes, both with `name` (and
  usually `id`) attributes: `<blockquote name="short-id">a<br>b</blockquote>`
  and `<blockquote><p name="uuid" id="uuid">a<br>b</p></blockquote>`. The
  rebuilt `<blockquote><p>a<br>b</p></blockquote>` keeps `<br>` but has no
  attributes.

The generated HTML already matches the original tags, so the missing editor
attributes are the likely cause. Generating `name` attributes for rebuilt
blocks is the next thing to try; use `--with-sidecar` for articles that need
the original HTML meanwhile.

## Sidecar `<title>.note.json` (optional)

Written next to each article only with `note-wxr-to-md --with-sidecar`, and
read by `note-md-to-wxr` when present. It holds everything the Markdown cannot:

- **Blocks**: for each top-level HTML block of `content:encoded`, in order,
  the original HTML (including attributes such as `name`) and the hash of
  the Markdown generated from it.
- **Item fields**: the original `title` and `link` (the front matter holds
  the filename-safe title and omits the URL for drafts), `wp:post_id`, `post_name`, `post_type`, `post_parent`,
  `menu_order`, `is_sticky`, `comment_status`, `ping_status`,
  `post_password`, `excerpt:encoded`, `description`, `dc:creator`,
  `pubDate`, `wp:post_date_gmt`, `wp:post_modified_gmt`.
- **Body hash**: hash of the whole original `content:encoded`.

Hashes are SHA-256, hex encoded, over UTF-8 bytes.

The file is JSON: `{"item": {<tag>: <text>}, "body_sha256": ..., "blocks":
[{"html": ..., "markdown_sha256": ...}]}`. Item keys are the WXR tag names
(`wp:post_id`, `excerpt:encoded`, ...). Whitespace between top-level blocks
belongs to the following block's `html`, so the `html` values concatenate to
the original body.

### Regeneration rule

With a sidecar, `note-md-to-wxr` compares each block of the manuscript with
it:

- Markdown hash unchanged: the original HTML is reused verbatim.
- Markdown edited: the block is regenerated from the Markdown.

Manuscript blocks and sidecar blocks are aligned by their Markdown hashes
(a longest-matching-subsequence diff), so edited, inserted and deleted blocks
are all handled; deleted blocks drop out with their original HTML.

If no block was edited, the reassembled body equals the original
`content:encoded` (checked against the body hash).

Regenerated blocks use the inverse of the Markdown subset (see Markdown
body): `h1`-`h6`, `p` with inline `strong`, `em`, `code`, `a` and `br`,
lists, `blockquote`, `hr`, `pre`, and an image-only block as
`<figure><img ...><figcaption></figcaption></figure>`. A block that starts
with an HTML tag is passed through as raw HTML. Regenerated blocks carry no
`name` attributes.

## Markdown body

The body is the blocks' Markdown joined by one blank line; a block never
contains a blank line, so `note-md-to-wxr` can split the body back into
blocks. Only these elements become Markdown: `h1`-`h6`, `p`, `ul`/`ol`
(nested), `blockquote` of paragraphs, `hr`, `pre`, `img` and a `figure` that
holds only an image with an empty caption, plus inline `strong`/`b`,
`em`/`i`, `code`, `a` and `br`. A list item holds inline text, or exactly one
`p` (as note writes it) with optional nested lists; an item with several
paragraphs, other block elements or no text keeps the whole list as raw HTML.
An `ol` with a `start` attribute is written with its first number (`3.`) and
`note-md-to-wxr` restores `start="3"` from the first item's number; a `start`
that is not 0-999999999 keeps the list as raw HTML.
Any other block, or an empty one, is kept as
raw HTML (blank lines inside it are removed) and reported as a warning.
Attributes such as `name` are not kept in Markdown; the sidecar keeps them.
A bold or italic run that starts or ends with a `<br>` keeps the break outside
the emphasis markers (`<b>a<br></b>` becomes `**a**` plus a hard break), so the
markers stay balanced.

## Account-level `.note-channel.json`

Data shared by all articles of an account:

- Channel fields (`title`, `link`, `description`, `pubDate`, `language`,
  `wp:wxr_version`, ...), keyed by WXR tag name under `channel`.
- The `wp:author` block, under `author`.
- `guids`, a list of `guid`. It records the export's order but is no longer
  used: `<item>` elements are ordered by `platform_created_at`.

`note-md-to-wxr` fails if this file is missing.
