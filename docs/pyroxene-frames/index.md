---
layout: docs
title: Pyroxene Frames
description: A documentation tool for manuals in DITA, DocBook, MkDocs, or plain Markdown that works on the files you already have.
permalink: /docs/pyroxene-frames/
---

<p class="pyroxene-logo">
  <img class="logo-light" src="{{ '/assets/img/pyroxene-frames/logo-light.png' | relative_url }}" alt="Pyroxene Frames">
  <img class="logo-dark" src="{{ '/assets/img/pyroxene-frames/logo-dark.png' | relative_url }}" alt="Pyroxene Frames">
</p>

<span class="status status-dev">In development</span>

[Pyroxene](/docs/pyroxene/) is for notes. Pyroxene Frames is for manuals.

Frames opens a `.ditamap`, a DocBook book, or an `mkdocs.yml` and works on
those same files. Your comments, indents, and line endings stay as you left
them, so a Git diff shows only what you changed.

There's no packaged release yet. For now, you
[build it from source](#build-it).

## Your files are the project

Frames has no project format of its own. There's nothing to import, and
nothing to export if you stop using it. Other tools for the same formats, such
as Oxygen, the DITA Open Toolkit, or `mkdocs`, can still open the project.

| Format | Where the contents come from |
| --- | --- |
| DITA 1.3 | The map or bookmap, and the maps in it |
| DocBook 5, and 4 where it's the same | The book's own chapters and sections |
| MkDocs | `nav` in `mkdocs.yml`, or the folders |
| Markdown | `frames.toml` if there is one, or the folders |

## What works today

- **Checking.** `frames check` finds broken links, missing files, and markup
  the schema doesn't allow, with the line it's on. The DITA 1.3 and DocBook
  5.0 to 5.2 schemas are built in.
- **Moving and renaming.** `frames mv` moves a file or folder and updates the
  links to it. Add `--dry-run` to see the changes first.
- **Building a website.** `frames build` makes a site that opens straight from
  its folder, with no server.
- **A first, small window.** A source editor that suggests what the schema
  allows, with a live preview beside it.

```sh
frames check samples/dita
frames mv old.dita new.dita --dry-run
frames build samples/dita -o site
```

> **Build into a folder you can afford to lose.** If `frames build` stops
> partway, it can leave the previous website broken. It can also overwrite a
> file of yours that has the same name as a new page. Both are first on the
> [list of things to fix](https://github.com/asgardehs/pyroxene-frames/blob/main/TODO.md).

## What doesn't work yet

- PDF output, which is planned through [Typst](https://typst.app/)
- A visual editor, for writing without seeing the tags
- Some DITA and DocBook features, such as DITAVAL filtering and DocBook
  assemblies
- MkDocs plugins, which are Python programs

`frames check` lists what your project uses that Frames doesn't support, so
you know when the result isn't complete.

## Build it

You need [Rust](https://rustup.rs) 1.92 or newer. The command line needs no
Java, Python, or network connection to run.

```sh
git clone https://github.com/asgardehs/pyroxene-frames
cd pyroxene-frames
cargo build --release      # makes target/release/frames
```

The window also needs Node to build and, on Linux, WebKitGTK. The
[README](https://github.com/asgardehs/pyroxene-frames#build-it) has the steps.

## Source and license

The source is on [GitHub](https://github.com/asgardehs/pyroxene-frames), under
the [GPL-3.0](https://www.gnu.org/licenses/gpl-3.0.en.html) or later. An
exception covers the documents you publish: what Frames writes into them is
yours to use under any terms. The
[feature list](https://github.com/asgardehs/pyroxene-frames/blob/main/FEATURES.md)
shows what's done and what's planned.
