---
description: Module-by-module overview of note-wxr-tools (wxr, htmlmd, to_md, manifest, frontmatter, validate, into, against, mdhtml, wxrwriter, to_wxr) and the rule that output is planned in memory before anything is written. Read it before changing module boundaries.
read_when: implementing a feature, or checking which module does what
---

# Architecture

`note-wxr-to-md` (#2), `note-wxr-validate` (#4) and `note-md-to-wxr` (#3) share these modules:

| Module | Role |
|---|---|
| `wxr.py` | Reads an export (ZIP or directory) and parses the WXR into plain dicts |
| `htmlmd.py` | Splits `content:encoded` into top-level blocks and converts each to Markdown, falling back to raw HTML per block |
| `to_md.py` | Plans the output (filenames, front matter, sidecar, channel file, manifest, images), reports lossy problems, then writes; also the CLI |
| `manifest.py` | Builds `manifest.json` and the overall body hash |
| `frontmatter.py` | Parses the flat front matter of a manuscript |
| `validate.py` | Checks an account folder against the specification; also the CLI. `note-md-to-wxr` calls `validate()` first |
| `into.py` | Applies generated manuscripts to a posts directory (`--into`): conflicts, front matter merge, writes |
| `against.py` | Read-only comparison of generated manuscripts with a posts directory (`--against`) |
| `mdhtml.py` | Inverse of `htmlmd`: splits a manuscript body into blocks and converts an edited block back to HTML |
| `wxrwriter.py` | Renders the WXR document in note's element order and CDATA style |
| `to_wxr.py` | Aligns manuscript and sidecar blocks, rebuilds items, writes the ZIP and manifest; also the CLI |

All output is planned in memory first; nothing is written when any error
remains or when an existing file would be overwritten without `--force`.
