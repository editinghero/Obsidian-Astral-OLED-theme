# Astral Oled

**Astral Oled** is a true-black AMOLED dark theme for Obsidian featuring pastel Nord typography, pure-black toggle-styled sidebar folders, lightweight frosted pop-ups, and built-in Notion-style layout callouts — requiring no plugins or external CSS snippets. It also supports Obsidian's light mode: backgrounds, surfaces and UI chrome stay on Obsidian's default light colors, while accent and font colors stay identical to the dark theme — flat, with no shadows and frosted pop-ups.

## Showcase

<img src="screenshot.png" alt="Astral OLED overview" width="100%">

<p align="center">
  <img src="screenshots/banner-rounded.png" alt="Rounded banner" width="48%">
  <img src="screenshots/banner-full-bleed.png" alt="Full-bleed banner" width="48%">
</p>

<p align="center">
  <img src="screenshots/1-typography.png" alt="Typography" width="31%">
  <img src="screenshots/2-toggles.png" alt="Toggle Lists, Quotes &amp; Tasks" width="31%">
  <img src="screenshots/3-rows-tags.png" alt="Database Rows, Tag Pills &amp; Tables" width="31%">
</p>

<p align="center">
  <img src="screenshots/4-code-danger.png" alt="Danger Callout, Code &amp; Sidebar" width="31%">
  <img src="screenshots/5-banner-page-icon.png" alt="Banner &amp; Page Icon" width="31%">
  <img src="screenshots/6-callout-tints.png" alt="Standard Callout Tints" width="31%">
</p>


## Features

- **Pure AMOLED base:** `#000000` primary canvas and sidebar for maximum OLED contrast and zero visual haze.
- **Light mode:** in Obsidian's Light base color scheme, backgrounds, surfaces and chrome use Obsidian's default light colors while accent, heading, link and syntax colors are identical to the dark theme. Shadows are disabled and pop-ups keep their frosted blur.
- **Pastel typography:** Soft ivory inline titles, distinct pastel headings (rose red H1, coral H2, sage green H3, berry pink H4, lavender H5, periwinkle H6), warm gold bold text, and a clean H6 → H5 gradient divider (`---`).
- **Rounded sidebar & frosted overlays:** folder headers with subtle indent guides clearly distinguish folders from files. Lightweight blur applies only to floating menus, prompts, tooltips, and modals.
- **Built-in Notion-style components:**
  - `[!banner]` — Full-bleed cover image with a smooth linear fade into the content below, and the title / page icon overlapping the faded edge (or use the built-in **Astral OLED Rounded** variant for a rounded-card cover)
  - `[!page-icon]` — Emoji or image overlapping the banner without being cropped
  - `[!head]` — Header row that joins seamlessly with rows below
  - `[!note]` / `[!abstract]` / `[!summary]` / `[!tldr]` — Expandable database rows (standard Obsidian callouts)
  - `[!tags]` / `[!tag]` — Pastel pill tag cards
  - `[!toggle]-` / `[!toggle]+` — Minimal chevron toggle lists
  - `[!bgcover]` / `[!bgfit]` / `[!bgfill]` — Whole-page background image callouts with an automatic readability veil
  - Page background colors — tint the whole page with the theme's palette using one frontmatter line
  - `<details>` / `<summary>` blocks and rounded card tables for Markdown and Obsidian Bases

## Page Backgrounds

Turn any note into a cover page with a full-page background — an image behind the text, or a page-wide color tint. No plugins or snippets needed.

### Background image

Put one of these callouts at the very top of a note, with any image inside (a vault image or a web link both work):

```markdown
> [!bgcover]
> ![[my-wallpaper.jpg]]
```

| Callout | What it does |
|---|---|
| `[!bgcover]` | Fills the whole page and crops the edges — best for photos |
| `[!bgfit]` | Shows the **entire image** — empty bands appear if the image is a different shape than the page |
| `[!bgfill]` | **Zooms** the image to fill the whole page — no stretching, no empty bands, just cropped in slightly closer than `cover` |

The image sits behind all the text and stays still while you scroll. A soft veil is placed over it automatically so the text stays readable — **55%** in dark mode and **80%** in light mode.

**Which one to pick?** `cover` and `fill` always fill the whole page (portrait photos on a phone look great with both). `fit` never crops, so use it when seeing the whole image matters more than covering the page.

#### Choosing the veil strength

Add a number to the callout name to control how strong the veil is — from `-0` (raw image) to `-95` (almost no image), in steps of 5. It works with all three callouts: `[!bgcover-30]`, `[!bgfit-30]`, `[!bgfill-30]`.

| Callout | Veil | Look |
|---|---|---|
| `[!bgcover-0]` | 0% | Raw image, no veil |
| `[!bgcover-5]` | 5% | Nearly raw image |
| `[!bgcover-10]` | 10% | Very image-forward |
| `[!bgcover-15]` | 15% | Image-forward |
| `[!bgcover-20]` | 20% | Image-forward |
| `[!bgcover-25]` | 25% | Lightly dimmed |
| `[!bgcover-30]` | 30% | Lightly dimmed |
| `[!bgcover-35]` | 35% | Balanced |
| `[!bgcover-40]` | 40% | Balanced |
| `[!bgcover-45]` | 45% | Balanced |
| `[!bgcover-50]` | 50% | Text-safe |
| `[!bgcover-55]` | 55% | Text-safe — **dark mode default** |
| `[!bgcover-60]` | 60% | Text-safe |
| `[!bgcover-65]` | 65% | Text-first |
| `[!bgcover-70]` | 70% | Text-first |
| `[!bgcover-75]` | 75% | Text-first |
| `[!bgcover-80]` | 80% | Faint texture — **light mode default** |
| `[!bgcover-85]` | 85% | Faint texture |
| `[!bgcover-90]` | 90% | Barely visible image |
| `[!bgcover-95]` | 95% | Almost no image, just a hint |

### Background color

Color the whole page with the theme's own palette. Add a `cssclasses` line to the note's properties (frontmatter):

```yaml
---
cssclasses: [bg-lavender]
---
```

**Colors:** `bg-rose`, `bg-coral`, `bg-sage`, `bg-berry`, `bg-lavender`, `bg-periwinkle`, `bg-apricot`, `bg-frost`

**Strengths** — each color comes in four levels:

| Line to write | Dark mode | Light mode | Look |
|---|---|---|---|
| `cssclasses: [bg-lavender]` | 15% mix | 8% mix | Subtle tinted page — the default |
| `cssclasses: [bg-lavender-soft]` | 8% mix | 4% mix | A barely-there hint of color |
| `cssclasses: [bg-lavender-deep]` | 30% mix | 18% mix | Clearly colored page |
| `cssclasses: [bg-lavender-pure]` | 100% | 100% | The exact pastel color |

Just swap `lavender` for any color above, e.g. `cssclasses: [bg-frost-deep]`. The tinted pages keep every heading readable; with `-pure`, prefer adding a `[!banner]` for contrast.

### Tips

- Backgrounds compose with `[!banner]` and `[!page-icon]` — banner on top of the page background.
- A `[!bgcover]` with no image still dims the page — a quick way to darken everything.
- Put the background callout at the top level of a note; a note you transclude carries its background into the note that embeds it.

## Installation

1. **Default full-bleed banner:** copy this theme folder into your vault's `.obsidian/themes/Astral OLED/` folder (it must contain `manifest.json` and `theme.css`).
2. **Rounded banner variant (built in, no snippet):** download `rounded-banner-variant.zip` from the release and extract it into your vault's `.obsidian/themes/` folder. It creates an **Astral OLED Rounded** theme folder containing its own `manifest.json` and a standalone `theme.css` with the rounded banner already integrated. (From a git clone, copy the `rounded/` folder to `.obsidian/themes/Astral OLED Rounded/`.)
3. Open **Settings → Appearance → Themes** and select **Astral Oled** (full-bleed) or **Astral OLED Rounded** (rounded card banner). The theme follows Obsidian's base color scheme: **Dark** gives the pure-black AMOLED look, and **Light** uses Obsidian's default light surfaces with the same accent and font colors as dark mode.
4. To get the Notion-style banner shown in the preview, turn off **Show inline title** in **Settings → Appearance** (or **Settings → Editor → Display → Inline title** on some versions). Place `[!banner]` at the very top of the note and follow it with a `# Heading` so the title overlaps the faded edge — add `[!page-icon]` between them if you also want an icon overlapping the banner. The release also includes `Theme-Preview.md` so you can open it in Obsidian to check every feature.

## Credits

- **Vanilla AMOLED Color** by [sskki](https://github.com/Sskki-exe) — pure-black AMOLED foundation
- **AMOLED Serenity** by [darthdemono](https://darthdemono.com) — `#8fbcbb` accent palette and callout tinting
- REST ALL are custom like the many colors i have mixed from different place and my favourite colour, new syntax and rounded clickable toogle list, new sidebar with folder style, etc