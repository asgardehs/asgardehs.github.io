---
layout: docs
title: Pyroxene
description: A notes app that keeps your notes next to your work, version-controlled with Git and ready to become a finished document.
permalink: /docs/pyroxene/
image: /assets/img/pyroxene/window.png
---

<p class="pyroxene-logo">
  <img class="logo-light" src="{{ '/assets/img/pyroxene/logo-light.png' | relative_url }}" alt="Pyroxene">
  <img class="logo-dark" src="{{ '/assets/img/pyroxene/logo-dark.png' | relative_url }}" alt="Pyroxene">
</p>

<span class="status status-active">Active</span>

Pyroxene is a native Markdown editor for engineers and compliance
professionals who write as part of the job. Notes, research, data, and
analysis scripts live together in one project folder, tracked with Git. When
it's time, the same notes become a report or a paper, typeset by
[Typst](https://typst.app/) in the template you choose. Nothing gets copied
into another tool.

It's a companion project to Asgard EHS: built by the same developer, using
the same [Nótt and Dagr](/docs/theme/) palettes, but useful for any
notes-to-document work, not only EHS.

Version 1.0.0 is the first release, for Windows and Linux.
[Download it from GitHub](https://github.com/asgardehs/pyroxene/releases).

[![Pyroxene in the Nótt theme: project files on the left, a Markdown note about a watering trial in the editor, and the rendered preview on the right.]({{ '/assets/img/pyroxene/window.png' | relative_url }})]({{ '/assets/img/pyroxene/window.png' | relative_url }})

## What it does

### Write

- **Editor and live preview**, with tabs, find and replace, a formatting
  toolbar, tables, task lists, callouts, and code blocks.
- **Spelling and grammar checking** in American, Australian, British,
  Canadian, and Indian English, done on your own computer. A project can have
  its own word list.
- **Images** pasted or dropped into a note are saved next to it.
- **Crash recovery.** Text you hadn't saved is offered back after a crash.

### Find and connect

- **Wikilinks and backlinks.** Link notes with `[[wikilinks]]`, and see which
  notes point to the one you're reading. Renaming or moving a note offers to
  update the links to it.
- **Search.** Go to any file by name with Ctrl+P, or search every note by its
  words or its front matter with Ctrl+Shift+F.
- **Note templates** that ask for what they need.

### Keep the history

- **Git, built in.** See what changed, commit, pull, push, clone, and start a
  branch without leaving the window.
- **Changes from other programs** show up by themselves.

### Publish

- **Finished pages while you type.** Switch the preview to Pages to see the
  typeset document, then export it to PDF. Typst is built in, so there's
  nothing more to install.
- **Templates.** Start with the one that comes with Pyroxene, or import a
  Typst template you already have.
- **HTML**, saved to a file or copied to the clipboard.

## Install

Download the latest version from the
[releases page](https://github.com/asgardehs/pyroxene/releases) and unpack it.

- **Windows:** open `pyroxene.exe` in the folder. Windows warns you the first
  time ("Windows protected your PC") because this version isn't signed yet.
  Choose **More info**, then **Run anyway**.
- **Linux:** run `./install.sh` in the folder.

You need:

- Windows, or a Linux system from 2022 or later, on an Intel or AMD processor
  with OpenGL 2.0 or newer. macOS isn't supported yet.
- [Git](https://git-scm.com), for the Git features. Everything else works
  without it.

On Linux under Wayland, files can't be dropped on the window. Copy the file
and paste it instead.

## Your files stay yours

Notes are plain Markdown files in your own folder, so they're still there if
you stop using Pyroxene. There's no account, and nothing about you or your
notes is collected. Pyroxene goes online only when you ask it to: for Git, to
download a Typst package, or to open a link. It can also check for a new
version once a day, if you turn that on in Settings.

## What's planned

- macOS support.
- Running analysis scripts from your project, so figures refresh before export.
- Path completion when linking notes.
- Help with editing Typst templates: completions and errors as you type.
- Optional AI agents of your choosing, through the Agent Client Protocol.
  Pyroxene holds no models or API keys, and you review every edit before it
  lands.

## Source and license

The source is on [GitHub](https://github.com/asgardehs/pyroxene), under the
[GPL-3.0](https://www.gnu.org/licenses/gpl-3.0.en.html) or later. An exception
covers the documents you export: what Pyroxene writes into them is yours to use
under any terms. Changes in each version are listed in
[Pyroxene's changelog](https://github.com/asgardehs/pyroxene/blob/main/CHANGELOG.md).
