# Astral Oled

**Astral Oled** a true-black theme ft. pastel Nord typography, sidebar folders, frosted pop-ups, and **built-in banner, logo, table, list, bg image and many other custom layout.** 

It also supports **Light Mode** With soft pastel colors like oled mode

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

## Styling and Theme

### Modes and Surfaces
- **Dark mode:** Pure `#000000` AMOLED canvas and sidebar for maximum contrast.
- **Light mode:** Obsidian's default light surfaces with the same pastel palette as dark mode.
- **Sidebar:** Pill-rounded folders (periwinkle tint with indent guides) and clean file rows.
- **Flat UI with frosted pop-ups:** No drop shadows anywhere. Lightweight blur is applied only to floating menus, prompts, tooltips, popovers, and modals.

### Colors and Typography

| Element | Color | Hex |
|---|---|---|
| Inline Title | Soft Ivory White | `#f4f1f4` |
| H1 / Danger | Pastel Rose Red | `#ea8b96` |
| H2 / Bold-Italic | Pastel Coral Peach | `#f0a084` |
| H3 | Pastel Nord Green | `#a3be8c` |
| H4 / Italic | Pastel Berry Pink | `#e5a0c4` |
| H5 | Pastel Lavender | `#c9a0dc` |
| H6 | Pastel Periwinkle | `#a9a4e0` |
| Bold | Pastel Apricot Gold | `#f2c58d` |
| Accent | Serenity Teal-Green | `#8fbcbb` |
| Divider (`---`) | Gradient | `#a9a4e0` to `#c9a0dc` |

Links, tags, blockquotes, and code syntax follow the same pastel Nord scale across Reading View, Live Preview, and mobile.

## Custom Extra Features
Built directly into the theme with no plugins needed:

| Feature | How to use | What it does |
|---|---|---|
| **Cover banner** | `> [!banner]` with an image | Full-bleed cover that fades into the note (or use the **Astral OLED Rounded** variant for a rounded card) |
| **Page icon** | `> [!page-icon]` with an emoji or image | Overlaps cleanly onto the banner edge || **Database rows** | `> [!head]` + `> [!note]`, `[!abstract]`, `[!summary]`, or `[!tldr]` | Joins header and collapsible rows into a single table-like card || **Tag pill cards** | `> [!tags]` or `> [!tag]` | Displays links as pastel rounded pills |
| **Toggle lists** | `> [!toggle]-` or `> [!toggle]+` | Minimal chevron toggles without callout borders |
| **HTML details** | `<details><summary>...</summary>...</details>` | Styled to match database rows |
| **Rounded tables** | Standard Markdown tables and Obsidian Bases | Rounded card corners, uppercase headers, and subtle row dividers |
| **Danger styling** | `[!danger]`, `[!error]`, `[!failure]`, `[!bug]`, destructive buttons | Uses the theme's rose-red (`#ea8b96`) instead of stock red |
| **Page backgrounds** | `[!bgcover]`, `[!bgfit]`, `[!bgfill]` or `cssclasses: [bg-<color>]` | Full-page background images or palette color tints |

### Page Backgrounds

#### Background image

Place one of these callouts at the top of a note with a vault image or web link:

```markdown
> [!bgcover]
> ![[my-wallpaper.jpg]]
```

| Callout | Behavior |
|---|---|
| `[!bgcover]` | Keeps the exact aspect ratio and fills the whole page, cropping edges only if needed |
| `[!bgfill]` | Keeps the exact aspect ratio and responsively scales up only as needed to fill the layout |
| `[!bgfit]` | Keeps the exact aspect ratio and shows the entire image centered inside the page |

The image stays fixed behind your text while scrolling. A readability veil is added automatically (**55%** in dark mode, **80%** in light mode). Add `-0` to `-95` in steps of 5 to adjust it (for example, `[!bgcover-30]`, `[!bgfit-70]`, or `[!bgfill-0]`).

**Example**
<p align="center">
  <img src="screenshots/bgcover.png" alt="Bgcover" width="40%">
  <br>
  [!bgcover-50]
</p>

#### Background color

Add a `cssclasses` line to the note's frontmatter:

```yaml
---
cssclasses: [bg-lavender]
---
```
**Colors:** `bg-rose`, `bg-coral`, `bg-sage`, `bg-berry`, `bg-lavender`, `bg-periwinkle`, `bg-apricot`, `bg-frost`

| Variant | Dark mode | Light mode | Effect |
|---|---|---|---|
| `bg-lavender` | 15% mix | 8% mix | Subtle tint (default) |
| `bg-lavender-soft` | 8% mix | 4% mix | Very light hint of color |
| `bg-lavender-deep` | 30% mix | 18% mix | Clearly colored page |
| `bg-lavender-pure` | 100% | 100% | Exact palette color |

Image and color backgrounds also work together with `[!banner]` and `[!page-icon]`.


**Example**
<p align="center">
  <img src="screenshots/bgcoralwhite.png" alt="bg coral white" width="40%">
  <br>
  bg coral white mode
  <br>
  <img src="screenshots/bgperiwinkledark.png" alt="bg periwinkle dark" width="40%">
<br>
bg periwinkle dark mode
</p>

## Installation

1. **Full-bleed banner (default):** copy this folder into `.obsidian/themes/Astral OLED/` (containing `manifest.json` and `theme.css`).
2. **Rounded banner variant:** download `rounded-banner-variant.zip` from the release and extract it into `.obsidian/themes/`, or copy the `rounded/` folder to `.obsidian/themes/Astral OLED Rounded/`.
3. Open **Settings > Appearance > Themes** and choose **Astral Oled** or **Astral OLED Rounded**.
4. For the Notion-style banner look, turn off **Show inline title** in **Settings > Appearance**, place `[!banner]` at the top of a note, and follow it with a `# Heading` (add `[!page-icon]` between them if desired).

Open `Theme-Preview.md` in Obsidian to test all typography, callouts, tables, and features.

## Credits

- **Vanilla AMOLED Color** by [sskki](https://github.com/Sskki-exe) — pure-black AMOLED foundation
- **AMOLED Serenity** by [darthdemono](https://darthdemono.com) — `#8fbcbb` accent palette and callout tinting
- Custom palette tuning, rounded toggle lists, sidebar folder styling, Notion-style callouts, rounded tables, and page backgrounds by the theme author
