---
layout: docs
title: Pyroxene
description: A notes app that keeps your notes next to your work, version-controlled with Git and ready to become a finished document.
permalink: /docs/pyroxene/
---

<p class="pyroxene-logo">
  <img class="logo-light" src="{{ '/assets/img/pyroxene/logo-light.png' | relative_url }}" alt="Pyroxene">
  <img class="logo-dark" src="{{ '/assets/img/pyroxene/logo-dark.png' | relative_url }}" alt="Pyroxene">
</p>

<span class="status status-dev">In development</span>

Pyroxene is a native Markdown editor for engineers and compliance
professionals who write as part of the job. Notes, research, data, and
analysis scripts live together in one project folder, tracked with Git. When
it's time, the same notes become a report or a paper, typeset by
[Typst](https://typst.app/) in the template you choose. Nothing gets copied
into another tool.

It's a companion project to Asgard EHS: built by the same developer, using
the same [Nótt and Dagr](/docs/theme/) palettes, but useful for any
notes-to-document work, not only EHS.

![Pyroxene in the Nótt theme: a file browser on the left, a Markdown note with callouts in the editor, and the rendered preview on the right.]({{ '/assets/img/pyroxene/screenshot-callouts.png' | relative_url }})

## What works today

- **Editor and live preview.** Tabs, a file browser, a document outline, find,
  formatting commands from the toolbar, keyboard, or command palette, and an
  emoji picker.
- **Callouts.** Obsidian-style `> [!warning] Hot surface` blocks, with titles
  and fold markers, in the editor, the preview, and every export.
- **Git, built in.** Commit, pull, push, and clone from inside the app, with
  status badges in the file browser. Pyroxene runs the `git` you already have,
  so your existing configuration, credentials, and SSH keys just work.
- **Export to Typst.** Turn a note into a typeset PDF using a Typst template.
  Templates are imported as they are: Pyroxene reads what a template needs
  instead of asking you to rewrite it. Front matter sets the title, author,
  cover details, page breaks, and anything else the template accepts.
- **New document from a template**, and **supporting notes**: a companion
  document attached to the exported PDF.
- **HTML export** for when a web page is the better format.
- **Your text is never lost.** Saves are all-or-nothing, a save never
  overwrites a change made on disk by another program or a Git pull, and
  line endings round-trip the way they came in.

## What's planned

- A live PDF preview that updates as you type.
- Running analysis scripts from your project, so figures refresh before export.
- Wikilinks, path completion, and backlinks between notes.
- Spelling and grammar checking on every platform.
- Line numbers in the editor.
- Optional AI agents of your choosing, through the Agent Client Protocol.
  Pyroxene holds no models or API keys, and you review every edit before it
  lands.

## Platforms

Pyroxene is written in Rust and draws its own window, with no browser engine
inside, so it starts fast and stays light.

- **Windows** is the primary platform and the one in daily use.
- **Linux** builds pass the full test suite in CI, but the desktop app hasn't
  been run on Linux yet.
- **macOS** builds pass their tests in CI on Apple Silicon, but the desktop app
  hasn't been run on a Mac yet.

Spell checking currently uses the Windows spell checker, so it's Windows-only
until the planned cross-platform checker lands. Typst export runs the `typst`
command, which you install separately.

## Availability

Pyroxene isn't released yet. It will be published under the
[GPL-3.0](https://www.gnu.org/licenses/gpl-3.0.en.html) in the
[asgardehs](https://github.com/asgardehs) GitHub organization, and full
documentation will follow the first release here. Progress is recorded in the
[changelog](/changelog/).
