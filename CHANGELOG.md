---
layout: page
title: Changelog
description: Material changes to the Asgard EHS project and documentation site.
permalink: /changelog/
---

Notable changes to the Asgard EHS project and documentation site. Format
loosely follows [Keep a Changelog](https://keepachangelog.com/); dates are
ISO-8601.

## 2026-12-29 — Pyroxene Frames announced

Announced [Pyroxene Frames](/docs/pyroxene-frames/), a documentation tool for
manuals written in DITA, DocBook, MkDocs, or plain Markdown. It's a companion
to Pyroxene that works directly on a project's existing files. It is in
development and has no packaged release yet; the source is in the asgardehs
GitHub organization under GPL-3.0. The home page and documentation hub now
feature it, and an overview page covers what works today and what doesn't.

## 2026-12-25 — Pyroxene 1.0.0 released

[Pyroxene](/docs/pyroxene/) 1.0.0, the first public version, is out for
Windows and Linux. Downloads are on its
[releases page](https://github.com/asgardehs/pyroxene/releases), and the
source is in the asgardehs GitHub organization under GPL-3.0. The overview
page now describes what's in 1.0, how to install it, and what's planned next,
with a new screenshot.

## 2026-12-25 — Dellingr, a dawn theme

Added Dellingr, a third color theme that sits between Nótt (dark) and Dagr
(light). The [theme specification](/docs/theme/) covers its editor, terminal,
and interface colors, compares the contrast of all three themes, and opens
each palette with a new hero card. The button in the site header now steps
through Nótt, Dellingr, and Dagr. The site still opens in the light or dark
theme your system asks for until you pick one.

## 2026-12-04 — Pyroxene announced; new logo

Announced [Pyroxene](/docs/pyroxene/), a notes app that keeps notes next
to the work they describe, tracked with Git and typeset into finished
documents with Typst. It's a companion project: built by the same
developer and sharing the Nótt & Dagr palettes, but not limited to EHS.
It is not released yet; it will be published under GPL-3.0 in the
asgardehs GitHub organization. The home page and documentation hub now
feature it, and an overview page covers what works today and what's
planned.

Because Pyroxene is written in Rust, the site now describes Asgard tools
as single-binary Go and Rust applications rather than Go only.

Replaced the site logo with the new shield-and-world-tree mark, in
dark-text and off-white versions that follow the light and dark themes,
and added favicons. The brand guidelines' logo section was updated to
match.

## 2026-12-04 — Tools retired from the site for a rewrite

Odin, Heimdall, Ratatoskr, and Muninn have been removed from the site.
Feedback from test groups showed the tools need to change in ways that
are better served by a rewrite than by incremental fixes, so their
documentation, landing-page entries, and footer links are gone rather
than left describing software that will not ship in that form. A new
tool is coming shortly, and the rewritten tools will return to the site
as they're ready.

**Still here:**

- The [EHS Ontology](/ehs-ontology/), now featured on the home page.
- The Nótt & Dagr theme and brand guidelines. Product-specific examples in
  both were replaced with generic ones.

The [security policy](/security/) now covers every public repository in
the asgardehs GitHub organization instead of naming individual projects.
Earlier changelog entries are left as written.

## 2026-12-04 — Project key rotated; developer page rewritten

Rotated the project's PGP key. The new key's fingerprint is
`90BE 008F 0C14 2BCA D74D  11AF 5657 F997 96F6 9674`. The previous key
(`B38E E5D8 26C3 2451 79EC  1191 A91B 7835 538F 03C3`) is revoked; its
armored block was removed from the site so it can't be imported by
mistake, and only its fingerprint remains, marked as revoked. The
[security policy](/security/) moves to version 1.0.0 because reports
must now be encrypted to the new key.

Rewrote the [developer page](/developer/) in the first person around the
maintainer's path from maintenance apprentice to reliability engineer,
and dropped its duplicate commit-signing section in favor of the
security policy. The home page, About page, and brand guidelines were
updated to match.

## 2026-04-29 — Security policy published

Published the project's [security policy](/security/) (version 0.1.0).
The policy follows the [OWASP Vulnerability Disclosure Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Vulnerability_Disclosure_Cheat_Sheet.html)
and documents the disclosure process, expected response times, scope,
and the project's PGP public key for encrypting sensitive reports. The
policy honestly names the solo-maintainer constraint and frames its
timing targets as commitments, not guarantees. Linked from the site
footer and the developer page.

Also corrected three stale stack references on the landing page and the
schema-builder doc that still described the old Wails+Svelte
implementation; the architecture ADRs had already moved to embedded HTTP
server + React.

## 2026-04-28 — Scope reduction to Odin

The project narrowed its public scope to a single primary application
(Odin) plus the two libraries that support it (Heimdall, Ratatoskr). The
decision was made deliberately, in conversation with family and a mentor,
to keep the maintainer's effort focused on the part of the ecosystem that
delivers value to EHS professionals end-to-end.

**Removed from the site:**

- Muninn (knowledge base) — repository removed from GitHub.
- Huginn (PDF generation) — deprioritized; not currently planned.

**Repositioned:**

- Heimdall and Ratatoskr framed as supporting libraries for Odin (and
  available standalone), not peer applications.
- Odin is the only end-user product on the site.
- Mimir (ontology viewer) and EHS-Ontology (Odin's data model) are
  treated as Odin sub-projects and intentionally not listed on the doc
  site at this time.

**Other changes:**

- Brand guidelines license section now covers three licenses:
  Apache-2.0 for libraries, GPL-3.0 for end-user applications, and
  CC BY-SA 4.0 for creative works (ontologies, research notes).
- Trademark and usage examples in the brand guidelines were genericized
  to remove specific product names where possible, so the guidelines
  remain valid as the ecosystem changes.
- Project email changed from `muninn.developer@protonmail.com` to
  `asgardehs@proton.me`.
- Developer page now publishes the PGP fingerprint used to sign commits
  across the Asgard EHS repositories. A formal security policy that will
  reference this key is in progress.
- This changelog was added and linked from the site footer and brand
  guidelines, fulfilling the brand doc's existing promise that material
  changes would be recorded publicly.
