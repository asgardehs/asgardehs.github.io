---
layout: docs
title: Nótt, Dellingr & Dagr — Asgard EHS theme specification
description: Official syntax highlighting and design specification for the Asgard EHS theme ecosystem.
permalink: /docs/theme/
image: /assets/img/theme/hero-dellingr.png
---

_See [Attribution](#attribution) for credits._

## Overview

Nótt, Dellingr, and Dagr are dark, dawn, and light color themes designed for
code editors, terminal emulators, and Asgard EHS applications, with matching
tokens for command-line output. They share a common role architecture
so that switching themes preserves semantic meaning — a keyword is the same
_kind_ of thing in all three, even when the specific color shifts for the
surface. The button in this site's header switches between them.

**Variants:**

- **Nótt** — Dark theme. Named for the Norse personification of Night.
- **Dellingr** — Dawn theme, between the other two. Named for the Norse figure
  associated with dawn: in the common reading of the Prose Edda, third husband
  of Nótt and father of Dagr. (Manuscripts vary on whether Nótt or Jörð is
  Dagr's mother.)
- **Dagr** — Light theme. Named for the Norse personification of Day, son of
  Nótt.

**Design intent.** Nótt draws on aurora-over-night-sky: a cool petrol-slate
ground with desaturated accent hues sitting where vibrant gems would sit in a
gothic theme. Dagr inverts this as morning-light-on-parchment: a warm cream
ground with deepened, earthier counterparts of the same accent roles. Dellingr
is the first light between them: a heather-slate ground, warm parchment text
carried over from Dagr, and Nótt's accents lifted to match the brighter
surface. Its current line and selection are _darker_ than the ground, as if
night were still showing through. The three are meant to be read as a family —
Night, Dawn, and Day from the same myth, same architecture, same semantic
mapping.

**Why Dellingr leans dark.** At the lightness midpoint (L\* ≈ 50) no saturated
accent can reach 4.5:1 in either direction. Above about L\* 30, accents that
pass AA are so pale that they become hard to tell apart, so the ground stops
at 29.

## Color palette

### Nótt (dark)

![Nótt, aurora over a night sky: a Rust code sample on a dark petrol-slate ground, above the seven accent colors.]({{ '/assets/img/theme/hero-nott.png' | relative_url }})

| Token            | Hex       | RGB           | HSL            | Usage                        |
| ---------------- | --------- | ------------- | -------------- | ---------------------------- |
| **Background**   | `#1A1F2E` | 26, 31, 46    | 225°, 28%, 14% | Main editor background       |
| **Current line** | `#262C3F` | 38, 44, 63    | 226°, 25%, 20% | Active line highlight        |
| **Selection**    | `#3D4457` | 61, 68, 87    | 224°, 18%, 29% | Text selection               |
| **Foreground**   | `#E6E4DA` | 230, 228, 218 | 50°, 21%, 88%  | Default text                 |
| **Comment**      | `#757C90` | 117, 124, 144 | 225°, 11%, 51% | Comments, disabled code      |
| **Red**          | `#E35F5B` | 227, 95, 91   | 2°, 72%, 62%   | Errors, warnings, deletions  |
| **Orange**       | `#E8A25C` | 232, 162, 92  | 30°, 75%, 64%  | Numbers, constants, booleans |
| **Yellow**       | `#E6DC82` | 230, 220, 130 | 54°, 69%, 71%  | Strings, text content        |
| **Green**        | `#8DC776` | 141, 199, 118 | 103°, 42%, 62% | Functions, methods           |
| **Cyan**         | `#6EB8D6` | 110, 184, 214 | 197°, 56%, 64% | Classes, types, support      |
| **Purple**       | `#A692D6` | 166, 146, 214 | 258°, 47%, 71% | Instance reserved words      |
| **Pink**         | `#DE80A4` | 222, 128, 164 | 337°, 59%, 69% | Keywords, storage types      |

### Dellingr (dawn)

![Dellingr, first light on heather: a Rust code sample on a heather-slate ground at sunrise, above the seven accent colors.]({{ '/assets/img/theme/hero-dellingr.png' | relative_url }})

| Token            | Hex       | RGB           | HSL            | Usage                        |
| ---------------- | --------- | ------------- | -------------- | ---------------------------- |
| **Background**   | `#4A4151` | 74, 65, 81    | 274°, 11%, 29% | Main editor background       |
| **Current line** | `#3D3547` | 61, 53, 71    | 267°, 15%, 24% | Active line highlight        |
| **Selection**    | `#232742` | 35, 39, 66    | 232°, 31%, 20% | Text selection               |
| **Foreground**   | `#F2EDE2` | 242, 237, 226 | 41°, 38%, 92%  | Default text                 |
| **Comment**      | `#ACA4B6` | 172, 164, 182 | 267°, 11%, 68% | Comments, disabled code      |
| **Red**          | `#FF958E` | 255, 149, 142 | 4°, 100%, 78%  | Errors, warnings, deletions  |
| **Orange**       | `#F5B062` | 245, 176, 98  | 32°, 88%, 67%  | Numbers, constants, booleans |
| **Yellow**       | `#F6E886` | 246, 232, 134 | 52°, 86%, 75%  | Strings, text content        |
| **Green**        | `#B0E09E` | 176, 224, 158 | 104°, 52%, 75% | Functions, methods           |
| **Cyan**         | `#98DBF8` | 152, 219, 248 | 198°, 87%, 78% | Classes, types, support      |
| **Purple**       | `#BFABF6` | 191, 171, 246 | 256°, 81%, 82% | Instance reserved words      |
| **Pink**         | `#FBADCD` | 251, 173, 205 | 335°, 91%, 83% | Keywords, storage types      |

### Dagr (light)

![Dagr, morning light on parchment: a Rust code sample on a warm cream ground, above the seven accent colors.]({{ '/assets/img/theme/hero-dagr.png' | relative_url }})

| Token            | Hex       | RGB           | HSL            | Usage                        |
| ---------------- | --------- | ------------- | -------------- | ---------------------------- |
| **Background**   | `#F5F1E4` | 245, 241, 228 | 46°, 45%, 93%  | Main editor background       |
| **Current line** | `#EDE9DB` | 237, 233, 219 | 47°, 31%, 89%  | Active line highlight        |
| **Selection**    | `#C9D1DF` | 201, 209, 223 | 219°, 25%, 83% | Text selection               |
| **Foreground**   | `#1F2330` | 31, 35, 48    | 226°, 21%, 15% | Default text                 |
| **Comment**      | `#6B6A58` | 107, 106, 88  | 56°, 10%, 38%  | Comments, disabled code      |
| **Red**          | `#B53D3A` | 181, 61, 58   | 1°, 52%, 47%   | Errors, warnings, deletions  |
| **Orange**       | `#8F5C18` | 143, 92, 24   | 35°, 71%, 33%  | Numbers, constants, booleans |
| **Yellow**       | `#6E601A` | 110, 96, 26   | 50°, 62%, 27%  | Strings, text content        |
| **Green**        | `#3A6525` | 58, 101, 37   | 100°, 46%, 27% | Functions, methods           |
| **Cyan**         | `#2B6A8A` | 43, 106, 138  | 200°, 53%, 36% | Classes, types, support      |
| **Purple**       | `#5B4A9E` | 91, 74, 158   | 252°, 36%, 45% | Instance reserved words      |
| **Pink**         | `#A84272` | 168, 66, 114  | 333°, 44%, 46% | Keywords, storage types      |

## ANSI color palette

For terminal applications. Following the convention where `AnsiBlue` maps to the
palette's Purple and `AnsiMagenta` maps to the palette's Pink — this keeps
terminal output (directory listings, diff hunks, prompt segments) harmonized
with editor syntax highlighting.

### Nótt

| ANSI token            | Hex       | RGB           |
| --------------------- | --------- | ------------- |
| **AnsiBlack**         | `#13171F` | 19, 23, 31    |
| **AnsiRed**           | `#E35F5B` | 227, 95, 91   |
| **AnsiGreen**         | `#8DC776` | 141, 199, 118 |
| **AnsiYellow**        | `#E6DC82` | 230, 220, 130 |
| **AnsiBlue**          | `#A692D6` | 166, 146, 214 |
| **AnsiMagenta**       | `#DE80A4` | 222, 128, 164 |
| **AnsiCyan**          | `#6EB8D6` | 110, 184, 214 |
| **AnsiWhite**         | `#E6E4DA` | 230, 228, 218 |
| **AnsiBrightBlack**   | `#757C90` | 117, 124, 144 |
| **AnsiBrightRed**     | `#EC7A77` | 236, 122, 119 |
| **AnsiBrightGreen**   | `#A5D690` | 165, 214, 144 |
| **AnsiBrightYellow**  | `#EFE69D` | 239, 230, 157 |
| **AnsiBrightBlue**    | `#C0B1E6` | 192, 177, 230 |
| **AnsiBrightMagenta** | `#E89AB7` | 232, 154, 183 |
| **AnsiBrightCyan**    | `#95CCE3` | 149, 204, 227 |
| **AnsiBrightWhite**   | `#F5F3EC` | 245, 243, 236 |

### Dellingr

| ANSI token            | Hex       | RGB           |
| --------------------- | --------- | ------------- |
| **AnsiBlack**         | `#241F2D` | 36, 31, 45    |
| **AnsiRed**           | `#FF958E` | 255, 149, 142 |
| **AnsiGreen**         | `#B0E09E` | 176, 224, 158 |
| **AnsiYellow**        | `#F6E886` | 246, 232, 134 |
| **AnsiBlue**          | `#BFABF6` | 191, 171, 246 |
| **AnsiMagenta**       | `#FBADCD` | 251, 173, 205 |
| **AnsiCyan**          | `#98DBF8` | 152, 219, 248 |
| **AnsiWhite**         | `#F2EDE2` | 242, 237, 226 |
| **AnsiBrightBlack**   | `#ACA4B6` | 172, 164, 182 |
| **AnsiBrightRed**     | `#FFAFA9` | 255, 175, 169 |
| **AnsiBrightGreen**   | `#C6EDB6` | 198, 237, 182 |
| **AnsiBrightYellow**  | `#FBF2B8` | 251, 242, 184 |
| **AnsiBrightBlue**    | `#D3C6FC` | 211, 198, 252 |
| **AnsiBrightMagenta** | `#FFC7DC` | 255, 199, 220 |
| **AnsiBrightCyan**    | `#BAE8FD` | 186, 232, 253 |
| **AnsiBrightWhite**   | `#FCFAF4` | 252, 250, 244 |

### Dagr

| ANSI token            | Hex       | RGB           |
| --------------------- | --------- | ------------- |
| **AnsiBlack**         | `#F5F1E4` | 245, 241, 228 |
| **AnsiRed**           | `#B53D3A` | 181, 61, 58   |
| **AnsiGreen**         | `#3A6525` | 58, 101, 37   |
| **AnsiYellow**        | `#6E601A` | 110, 96, 26   |
| **AnsiBlue**          | `#5B4A9E` | 91, 74, 158   |
| **AnsiMagenta**       | `#A84272` | 168, 66, 114  |
| **AnsiCyan**          | `#2B6A8A` | 43, 106, 138  |
| **AnsiWhite**         | `#1F2330` | 31, 35, 48    |
| **AnsiBrightBlack**   | `#6B6A58` | 107, 106, 88  |
| **AnsiBrightRed**     | `#C04E4B` | 192, 78, 75   |
| **AnsiBrightGreen**   | `#477A2F` | 71, 122, 47   |
| **AnsiBrightYellow**  | `#847224` | 132, 114, 36  |
| **AnsiBrightBlue**    | `#6E5BBC` | 110, 91, 188  |
| **AnsiBrightMagenta** | `#C14F86` | 193, 79, 134  |
| **AnsiBrightCyan**    | `#3680A5` | 54, 128, 165  |
| **AnsiBrightWhite**   | `#2A2D3B` | 42, 45, 59    |

## UI color palette

Surface layers beyond the editor — application chrome, panels, dialogs,
popovers.

### Nótt

| Context                           | Hex       | RGB        | HSL            |
| --------------------------------- | --------- | ---------- | -------------- |
| **Floating interactive elements** | `#262C3F` | 38, 44, 63 | 226°, 25%, 20% |
| **Background lighter**            | `#30374A` | 48, 55, 74 | 224°, 21%, 24% |
| **Background light**              | `#242A3B` | 36, 42, 59 | 224°, 24%, 19% |
| **Background dark**               | `#13171F` | 19, 23, 31 | 220°, 24%, 10% |
| **Background darker**             | `#0C0F16` | 12, 15, 22 | 222°, 29%, 7%  |

### Dellingr

| Context                           | Hex       | RGB        | HSL            |
| --------------------------------- | --------- | ---------- | -------------- |
| **Floating interactive elements** | `#3D3547` | 61, 53, 71 | 267°, 15%, 24% |
| **Background lighter**            | `#5B5162` | 91, 81, 98 | 275°, 9%, 35%  |
| **Background light**              | `#524959` | 82, 73, 89 | 274°, 10%, 32% |
| **Background dark**               | `#312A3A` | 49, 42, 58 | 266°, 16%, 20% |
| **Background darker**             | `#241F2D` | 36, 31, 45 | 261°, 18%, 15% |

### Dagr

| Context                           | Hex       | RGB           | HSL           |
| --------------------------------- | --------- | ------------- | ------------- |
| **Floating interactive elements** | `#EDE9DB` | 237, 233, 219 | 47°, 31%, 89% |
| **Background lighter**            | `#FBF8EC` | 251, 248, 236 | 47°, 60%, 95% |
| **Background light**              | `#E6E1D1` | 230, 225, 209 | 46°, 30%, 86% |
| **Background dark**               | `#D2CEC0` | 210, 206, 192 | 47°, 17%, 79% |
| **Background darker**             | `#BCB8AB` | 188, 184, 171 | 46°, 12%, 70% |

### Functional colors

UI-specific colors for interactive elements, borders, and status indicators.
**Do not use in editor or terminal applications** — these are tuned for the app
chrome surfaces and carry stronger saturation than the editor accents would
tolerate on a code background.

| Token                 | Nótt      | Dellingr  | Dagr      | Usage                                |
| --------------------- | --------- | --------- | --------- | ------------------------------------ |
| **Functional Red**    | `#C74A35` | `#E3725C` | `#A0351F` | Destructive actions, critical alerts |
| **Functional Orange** | `#A88714` | `#BA9729` | `#8C6E0E` | Warnings, cautions                   |
| **Functional Green**  | `#3E8855` | `#5BA970` | `#2A6E3F` | Success states, confirmations        |
| **Functional Cyan**   | `#2E7AB5` | `#579AD3` | `#1A5B8F` | Information, links                   |
| **Functional Purple** | `#6B52B8` | `#9585E4` | `#4F3B95` | Focus indicators                     |

On Dellingr, a few extra rules apply:

- Functional colors are for fills, borders, icons, and focus rings on
  Background or darker surfaces, where they clear 3:1. Most fall below 3:1 on
  Background light and lighter, and none clears 4.5:1 as body text on
  Background.
- Text on a functional fill uses Background darker (`#241F2D`), not Foreground.
- Links in body text use the editor Cyan (`#98DBF8`).
- On Background light and lighter, use Foreground for text. Several accents
  drop below 4.5:1 there.

## Syntax highlighting rules

### Token classification

Following TextMate scoping conventions for consistent highlighting across
editors.

#### Primary tokens

**Keywords and storage** → `Pink`

- Language keywords: `if`, `else`, `return`, `fn`, `struct`, `impl`, `match`
- Storage modifiers: `static`, `pub`, `const`, `let`, `mut`, `ref`
- Control flow: `loop`, `while`, `break`, `continue`, `await`

**Functions and methods** → `Green`

- Function declarations and calls
- Method invocations
- Built-in functions and macros

**Classes and types** → `Cyan`

- Type names and constructors (`String`, `Vec`, `BatchRecord`)
- Primitive type annotations (`u64`, `f64`, `bool`)
- Traits, enums, interfaces
- Generic type parameters

**Strings and text** → `Yellow`

- String literals (`"hello"`, raw strings `r#"..."#`, byte strings `b"..."`)
- Markup text content
- Attribute values in HTML/XML
- Escape sequences

**Numbers and constants** → `Orange`

- Numeric literals (`42`, `3.14`, `0xFF`, `1e5`, `1_000_000`)
- Boolean values (`true`, `false`)
- Language constants (`None`, `null`, `undefined`, `NaN`)

**Comments** → `Comment`

- Single-line: `//`, `#`, `--`
- Multi-line: `/* */`, `<!-- -->`
- Documentation blocks: `///`, `//!`, `/** */`
- Annotations and decorators

**Support and built-ins** → `Cyan`

- Standard library items
- Regular expressions
- CSS properties and units
- HTML/XML tag and attribute names

**Variables and identifiers** → `Foreground`

- Variable names and parameters
- Struct fields and object properties
- Default text content

**Instance reserved words** → `Purple` _italic_

- Words that reference the current instance: `this`, `self`, `super`, `Self`
- Rendered in Purple with italic styling across all languages for consistency

**Errors and warnings** → `Red`

- Syntax errors
- Deprecated code
- Invalid tokens
- Diff deletions

### Styling modifiers

- **Italic:** comments, type parameters, documentation, instance reserved words
- **Bold:** strong emphasis (use sparingly)
- **Underline:** hyperlinks, misspelled words

### Special rules

1. **Braces and parentheses** should match the foreground color of the currently
   scoped position — Purple for headings, Foreground for regular text.
2. **Instance reserved words** (`self`, `this`, `super`, `Self`) are always
   rendered in Purple with italic styling, across every language.
3. **Generic type parameters** use Orange italic.

## Test snippet

Rust reference implementation. A valid port of any of the three themes renders
this with every token category correctly colored.

```rust
// Nótt & Dagr: compliance memory capture
use serde::{Deserialize, Serialize};

#[derive(Serialize, Deserialize)]
struct BatchRecord {
    batch_number: String,
    quantity_kg: f64,
    captured_at: u64,
}

impl BatchRecord {
    fn new(batch_number: String, quantity_kg: f64) -> Self {
        Self {
            batch_number,
            quantity_kg,
            captured_at: 1713312000,
        }
    }

    fn slug(&self) -> String {
        self.batch_number.to_lowercase()
    }
}

fn main() {
    let record = BatchRecord::new(
        "CHEM-2026-0417".to_string(),
        42.5,
    );
    println!("captured: {} ({} kg)", record.slug(), record.quantity_kg);
}
```

Validation checklist when reviewing an implementation:

- `//` comment → Comment color, italic
- `use`, `struct`, `impl`, `fn`, `let` → Pink
- `serde`, `Deserialize`, `Serialize`, `String`, `u64`, `f64`, `BatchRecord` →
  Cyan
- `derive`, `new`, `slug`, `to_string`, `to_lowercase`, `main`, `println!` →
  Green
- `"CHEM-2026-0417"`, `"captured: {} ({} kg)"` → Yellow
- `1713312000`, `42.5` → Orange
- `Self` (type position), `self` (value position) → Purple italic
- `batch_number`, `quantity_kg`, `captured_at`, `record` → Foreground

## Implementation guidelines

### Accessibility

- Maintain WCAG 2.1 Level AA contrast (4.5:1 for body text) between foreground
  and background on every theme.
- Comment color sits at 3.9:1 on Nótt, 4.0:1 on Dellingr, and 4.9:1 on Dagr.
  Comments are intentionally de-emphasized; implementations targeting strict AA
  compliance throughout may use an alternate comment color: `#878EA1` on Nótt,
  `#B8B0C1` on Dellingr, or `#5A594A` on Dagr.
- Do not rely on color alone to convey state; pair with an icon, typographic
  weight, or text label.
- Validate under common color-vision deficiencies (protanopia, deuteranopia,
  tritanopia).

How the three themes measure up:

| Check                              | Nótt    | Dellingr | Dagr    |
| ---------------------------------- | ------- | -------- | ------- |
| Foreground on background           | 12.9:1  | 8.3:1    | 13.9:1  |
| Lowest accent on background        | 4.7:1   | 4.6:1    | 5.0:1   |
| Lowest accent on current line      | 4.0:1   | 5.5:1    | 4.7:1   |
| Lowest accent on selection         | 2.8:1   | 6.9:1    | 3.7:1   |
| Comment on background              | 3.9:1   | 4.0:1    | 4.9:1   |
| Closest accent pair, normal vision | ΔE 17.6 | ΔE 15.6  | ΔE 13.0 |
| Closest pair, protanopia           | ΔE 6.1  | ΔE 7.1   | ΔE 0.7  |
| Closest pair, deuteranopia         | ΔE 5.0  | ΔE 5.8   | ΔE 4.1  |
| Closest pair, tritanopia           | ΔE 5.7  | ΔE 2.9   | ΔE 2.0  |

ΔE is CIEDE2000; higher means easier to tell apart. Color-vision figures are
simulated.

### Consistency

1. **Priority order.** Follow the token classification hierarchy — a
   more-specific scope wins over a less-specific one.
2. **Fallback handling.** Unrecognized tokens render in Foreground.
3. **Semantic consistency.** Same meaning = same color across languages. A
   keyword is Pink in Rust, Python, and TypeScript alike.
4. **Cross-theme parity.** If `self` is Purple italic in Nótt, it is Purple
   italic in Dellingr and Dagr. The role mapping is identical; only the surface-adapted
   values differ.

### UI component guidelines

**Borders and separators**

- Subtle borders: Current Line color
- Interactive borders: corresponding Functional color
- Focus rings: Functional Purple

**State indicators**

- Success → Functional Green
- Warning → Functional Orange
- Error → Functional Red
- Info → Functional Cyan

**Shadows and depth**

- Prefer surface-based elevation (the Floating interactive elements layer) over
  drop-shadows.
- When a shadow is unavoidable, use `rgba(0, 0, 0, 0.15)` on Nótt,
  `rgba(36, 31, 45, 0.15)` on Dellingr, and `rgba(12, 15, 22, 0.08)` on Dagr.
- Shadow color should harmonize with the surface beneath; avoid shadows darker
  than the darkest background layer.

**Visual hierarchy**

- **High priority** (interactive elements, errors, primary actions) →
  full-saturation accent or Functional color
- **Medium priority** (navigation, labels, secondary content) → Foreground or
  Comment
- **Low priority** (decorative dividers, background elements) → Current Line or
  Background light/lighter

## Attribution

The role architecture, token classification, and specification structure in this
document follow conventions established by the Dracula Theme specification by
Zeno Rocha and Lucas de França, available at
[draculatheme.com/spec](https://draculatheme.com/spec). The Dracula spec is a
functional framework for describing syntax-highlighting themes; this document
reuses that framework.

All color values, theme names (Nótt, Dellingr, Dagr), design decisions, and accompanying
assets in this specification are original to the Asgard EHS project and are not
derived from Dracula's palette.

---

_Part of the Asgard EHS ecosystem._

<script>
  (function () {
    var codes = document.querySelectorAll('.docs-body code');
    var re = /^#[0-9A-Fa-f]{6}$/;
    codes.forEach(function (el) {
      var hex = el.textContent.trim();
      if (!re.test(hex)) return;
      var sw = document.createElement('span');
      sw.className = 'swatch';
      sw.style.background = hex;
      sw.setAttribute('aria-hidden', 'true');
      el.parentNode.insertBefore(sw, el);
    });
  })();
</script>
