---
description: File-level dependency map of note-wxr-tools: the recording format and, for each module under src/note_wxr_tools, what it imports and who uses it. Read it to find what depends on a file, and update it when it is missing or stale.
read_when: locating which files import or call a module, or after exploring or changing the code
---

# File Map

ファイルレベルの依存関係を記録するドキュメント。初回コード探索後に追記していく。

## How to Record

各ファイルについて、主要な import 元・呼び出し元・呼び出し先を記録する。

```
src/note_wxr_tools/
  __init__.py
    - exports: (公開シンボル)

  module_a.py
    - imports: module_b, module_c
    - used by: module_x
```

## File Dependency Map

<!-- 初回探索後にここへ追記する -->

```
src/note_wxr_tools/
  wxr.py
    - imports: (標準ライブラリのみ)
    - used by: to_md
  htmlmd.py
    - imports: (標準ライブラリのみ)
    - used by: to_md
  manifest.py
    - imports: (標準ライブラリのみ)
    - used by: to_md, validate, into
  frontmatter.py
    - imports: (標準ライブラリのみ)
    - used by: validate, into, to_wxr
  to_md.py
    - imports: wxr, htmlmd, manifest, frontmatter, against, into
    - used by: CLI エントリポイント `note-wxr-to-md`
  validate.py
    - imports: manifest, frontmatter, htmlmd
    - used by: to_wxr, CLI エントリポイント `note-wxr-validate`
  against.py
    - imports: frontmatter
    - used by: to_md, into
  into.py
    - imports: against, frontmatter, htmlmd, manifest
    - used by: to_md
  mdhtml.py
    - imports: htmlmd
    - used by: to_wxr
  wxrwriter.py
    - imports: (標準ライブラリのみ)
    - used by: to_wxr
  to_wxr.py
    - imports: manifest, frontmatter, htmlmd, mdhtml, to_md, validate, wxr, wxrwriter
    - used by: CLI エントリポイント `note-md-to-wxr`
```
