### Dellingr (dawn)

**Dellingr** — Middle theme. Named for the Norse figure associated with dawn:
in the common reading of the Prose Edda, third husband of Nótt and father of
Dagr. (Manuscripts vary on whether Nótt or Jörð is Dagr's mother.)

**Design intent.** First light: a heather-slate ground, warm parchment text
carried over from Dagr, and Nótt's accents lifted to match the brighter
surface. The current line and selection are _darker_ than the ground, as if
night were still showing through.

**Why it leans dark.** At the lightness midpoint (L\* ≈ 50) no saturated accent
can reach 4.5:1 in either direction. Above about L\* 30, accents that pass AA
are so pale that they become hard to tell apart, so the ground stops at 29.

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

#### ANSI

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

`AnsiBlue` maps to Purple and `AnsiMagenta` to Pink, as in Nótt and Dagr.

#### UI surfaces

| Context                           | Hex       | RGB        | HSL            |
| --------------------------------- | --------- | ---------- | -------------- |
| **Floating interactive elements** | `#3D3547` | 61, 53, 71 | 267°, 15%, 24% |
| **Background lighter**            | `#5B5162` | 91, 81, 98 | 275°, 9%, 35%  |
| **Background light**              | `#524959` | 82, 73, 89 | 274°, 10%, 32% |
| **Background dark**               | `#312A3A` | 49, 42, 58 | 266°, 16%, 20% |
| **Background darker**             | `#241F2D` | 36, 31, 45 | 261°, 18%, 15% |

#### Functional colors

| Token                 | Dellingr  | Usage                                |
| --------------------- | --------- | ------------------------------------ |
| **Functional Red**    | `#E3725C` | Destructive actions, critical alerts |
| **Functional Orange** | `#BA9729` | Warnings, cautions                   |
| **Functional Green**  | `#5BA970` | Success states, confirmations        |
| **Functional Cyan**   | `#579AD3` | Information                          |
| **Functional Purple** | `#9585E4` | Focus indicators                     |

Rules specific to Dellingr:

- Functional colors are for fills, borders, icons and focus rings on Background
  or darker surfaces, where they clear 3:1. Most fall below 3:1 on
  Background light and lighter, and none clears 4.5:1 as body text on Background.
- Text on a functional fill uses Background darker (`#241F2D`), not
  Foreground.
- Links in body text use the editor Cyan (`#98DBF8`).
- On Background light and lighter, use Foreground for text. Several accents
  drop below 4.5:1 there.
- Unavoidable shadows: `rgba(36, 31, 45, 0.15)`.

#### Accessibility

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

Strict-AA comment color: `#B8B0C1` (4.6:1).

ΔE is CIEDE2000; higher means easier to tell apart. Color-vision figures are
simulated.

#### Site stylesheet

```css
:root[data-theme="dawn"] {
  --bg: #4A4151;
  --bg-light: #524959;
  --bg-dark: #312A3A;
  --surface: #3D3547;
  --border: #5B5162;
  --border-strong: #241F2D;

  --fg: #F2EDE2;
  --fg-muted: #B8B0C1;

  --link: #98DBF8;
  --link-hover: #BAE8FD;

  --accent-pink: #FBADCD;
  --accent-green: #B0E09E;
  --accent-orange: #F5B062;
  --accent-red: #FF958E;
  --accent-purple: #BFABF6;
  --accent-cyan: #98DBF8;

  --selection-bg: #232742;
  --selection-fg: #F2EDE2;

  --syn-comment: #ACA4B6;
  --syn-red: #FF958E;
  --syn-orange: #F5B062;
  --syn-yellow: #F6E886;
  --syn-green: #B0E09E;
  --syn-cyan: #98DBF8;
  --syn-purple: #BFABF6;
  --syn-pink: #FBADCD;

  --shadow-sm: 0 1px 2px rgba(36, 31, 45, 0.2);
  --shadow-md: 0 4px 12px rgba(36, 31, 45, 0.28);
  --shadow-lg: 0 12px 40px rgba(36, 31, 45, 0.4);
}
```
