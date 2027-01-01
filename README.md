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
  - `bg-*` cssclasses — Whole-page background colors, tinted from the theme's pastel palette
  - `<details>` / `<summary>` blocks and rounded card tables for Markdown and Obsidian Bases

## Page Backgrounds

The theme can turn the whole note into a cover page, using either an image or a color tint. All of it is pure CSS — no plugins, no snippets.

### Background image

Put one of these callouts at the top of a note with an image inside (vault embed or remote URL both work):

```markdown
> [!bgcover]
> ![Any image](https://images.unsplash.com/photo-1519681393784-d120267933ba?auto=format&fit=crop&w=1600&q=80)
```

- `[!bgcover]` — fills the pane and crops the edges (recommended for photos)
- `[!bgfit]` — shows the whole image, leaving bands above/below
- `[!bgfill]` — stretches to fill (distorts photos; use only for matching wallpapers)

The image sits behind all the text and never scrolls. A **readability veil** is placed over it automatically — black at **55%** in dark mode and white at **80%** in light mode — so pastel headings and body text stay readable over any photo.

**Control the veil strength** by adding a percentage to the callout name (steps of 5, from `-0` to `-95`):

```markdown
> [!bgcover-30]
> ![[my-wallpaper.jpg]]
```

`-30` = 30% veil (image-forward), `-90` = 90% veil (text-first), `-0` = no veil at all.

### Background color

Obsidian's built-in `cssclasses` frontmatter sets a page background color, mixed from the theme's own pastel palette:

```yaml
---
cssclasses: [bg-lavender]
---
```

Colors: `bg-rose`, `bg-coral`, `bg-sage`, `bg-berry`, `bg-lavender`, `bg-periwinkle`, `bg-apricot`, `bg-frost`

Each color comes in four strengths:

| Class suffix | Dark mode mix | Light mode mix | Look |
|---|---|---|---|
| *(default)* `bg-lavender` | 15% into black | 8% into light | subtle tinted canvas |
| `bg-lavender-soft` | 8% | 4% | barely-there hint |
| `bg-lavender-deep` | 30% | 18% | clearly colored |
| `bg-lavender-pure` | 100% | 100% | the exact pastel color |

Tints keep every heading readable: the background is a *shadow* of the palette color, while headings keep their full-strength pastel. The `-pure` variant is the raw color — best combined with banners or when you want maximum color.

### Notes & tips

- The image callouts compose with `[!banner]`, `[!page-icon]` and color classes (`bg-cover` image + `bgfit` letterbox bands show your tint color).
- A `[!bgcover]` without an image still applies the veil — a quick way to dim the whole page.
- Put the background callout at the top level of a note; a transcluded note carries its background into the note that embeds it.
- On desktop, hover previews of background notes show the background too.

## Installation

1. **Default full-bleed banner:** copy this theme folder into your vault's `.obsidian/themes/Astral OLED/` folder (it must contain `manifest.json` and `theme.css`).
2. **Rounded banner variant (built in, no snippet):** download `rounded-banner-variant.zip` from the release and extract it into your vault's `.obsidian/themes/` folder. It creates an **Astral OLED Rounded** theme folder containing its own `manifest.json` and a standalone `theme.css` with the rounded banner already integrated. (From a git clone, copy the `rounded/` folder to `.obsidian/themes/Astral OLED Rounded/`.)
3. Open **Settings → Appearance → Themes** and select **Astral Oled** (full-bleed) or **Astral OLED Rounded** (rounded card banner). The theme follows Obsidian's base color scheme: **Dark** gives the pure-black AMOLED look, and **Light** uses Obsidian's default light surfaces with the same accent and font colors as dark mode.
4. To get the Notion-style banner shown in the preview, turn off **Show inline title** in **Settings → Appearance** (or **Settings → Editor → Display → Inline title** on some versions). Place `[!banner]` at the very top of the note and follow it with a `# Heading` so the title overlaps the faded edge — add `[!page-icon]` between them if you also want an icon overlapping the banner. The release also includes `Theme-Preview.md` so you can open it in Obsidian to check every feature.

## Credits

- **Vanilla AMOLED Color** by [sskki](https://github.com/Sskki-exe) — pure-black AMOLED foundation
- **AMOLED Serenity** by [darthdemono](https://darthdemono.com) — `#8fbcbb` accent palette and callout tinting
- REST ALL are custom like the many colors i have mixed from different place and my favourite colour, new syntax and rounded clickable toogle list, new sidebar with folder style, etc