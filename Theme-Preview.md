> [!banner]
> ![Starry night over mountains](https://images.unsplash.com/photo-1519681393784-d120267933ba?auto=format&fit=crop&w=1600&q=80)

>[!page-icon]
>🌒
>
# Astral OLED

A highlight of the typography, callouts, tables, and UI components included in **Astral Oled**.

---
## 1. Typography

# Heading 1 
## Heading 2
### Heading 3
#### Heading 4
##### Heading 5 
###### Heading 6 

Normal text, **bold**, *italic*, ***bold italic***, ==highlight==, `inline code`, [[Internal Link]], [External Link](https://obsidian.md), #obsidian

---

## 2. Toggle Lists, Quotes & Tasks

> [!toggle]+ Open Notion-style toggle list
> Minimal chevron toggle without callout borders or icons.
> - Works in Reading View and Live Preview
> - Nests cleanly inside notes

> [!toggle]- Collapsed toggle list
> Hidden content expands smoothly on click or tap.

> Clean pastel lavender blockquote border on a pure `#000000` canvas.

- [x] Integrated `[!banner]`, `[!page-icon]`, `[!head]`, `[!tags]`, and `[!toggle]`
- [ ] Explore sidebar folders and frosted overlays

```markdown
> [!toggle]- Title
> Hidden content
> Quote text
- [x] Completed  - [ ] Pending
```

---

## 3. Database Rows, Tag Pills & Tables

> [!head]
> <span>Item</span><span>Status</span>

> [!abstract]- Astral Oled v1.8.1 <span class="row-meta">Active</span>
> Standard Obsidian `note` callout styled as an expandable database row.

> [!abstract]- Built-in Components <span class="row-meta">Included</span>
> Banners, page icons, tag pills, toggles, and rounded card tables.

> [!tags] Categories
> [[Notes]] [[Projects]] [[Reading]] [[Ideas]] [[Archive]]

<details>
<summary>HTML Details / Summary Row</summary>
Automatically styled to match database rows.
</details>

| Layer | Color |
| --- | --- |
| Title | `#f4f1f4` |
| H1 / Danger | `#ea8b96` |
| H3 | `#a3be8c` |
| Accent | `#8fbcbb` |


---

## 4. Danger Callout & Code Block

> [!danger] Danger Callout 
> Uses the theme's H1 rose-red color instead of stock red.

```css
.class{
#tags
}
Code block
```
---

## 5. Sidebar & Frosted Overlays

Expanded lavender folders feature subtle indent guides and rounded pill highlights on a pure `#000000` sidebar. Right-click menus, command palettes, and modals use lightweight frosted blur without dimming or blurring the AMOLED canvas.

---

## 6. Banner, Page Icon Like Notion

> [!banner]
> ![Coastal cliffs](https://images.unsplash.com/photo-1510414842594-a61c69b5ae57?auto=format&fit=crop&w=1600&q=80)

> [!page-icon]
> 🌌

## Callout Row Aliases

> [!head]
> <span>Callout</span><span>Styled As</span>

> [!note]- Note <span class="row-meta">Database row</span>
> Standard `note` callout styled as an expandable row.

> [!summary]- Summary <span class="row-meta">Database row</span>
> Standard `summary` callout styled as an expandable row.

> [!tldr]- TL;DR <span class="row-meta">Database row</span>
> Standard `tldr` callout styled as an expandable row.

> [!tag] Tag Card
> [[Banner]] [[Page Icon]] [[Callouts]] [[Tables]]

### Danger Callout Variants

> [!error] Error

> [!failure] Failure

> [!fail] fail

> [!missing] Missing


> [!bug] Bug

### Standard Callout Tints

> [!info] Info
> Tinted with Obsidian's default callout color.

> [!tip] Tip
> Tinted with Obsidian's default callout color.

> [!warning] Warning
> Tinted with Obsidian's default callout color.

> [!question] Question
> Tinted with Obsidian's default callout color.

*Obsidian Bases tables and embeds reuse the same rounded card styling shown in the tables above.*

---

## 7. Page Backgrounds

### Background Image Callouts

Place one of these at the top of a note to add a fixed image behind your text (with an automatic readability veil of **55%** in dark mode and **80%** in light mode):

```markdown
> [!bgcover]
> ![[my-wallpaper.jpg]]
```

- `[!bgcover]` — Keeps exact aspect ratio and fills the whole page, cropping edges only if needed.
- `[!bgfill]` — Keeps exact aspect ratio and responsively scales only as needed to fill the layout.
- `[!bgfit]` — Keeps exact aspect ratio and shows the entire image centered inside the page.
- Optional veil strength: add `-0` through `-95` in steps of 5 (for example, `[!bgcover-30]`).

### Background Color Tints

Add a `cssclasses` line in frontmatter to tint the whole page:

```yaml
---
cssclasses: [bg-lavender]
---
```

- **Colors:** `bg-rose`, `bg-coral`, `bg-sage`, `bg-berry`, `bg-lavender`, `bg-periwinkle`, `bg-apricot`, `bg-frost`
- **Strengths:** default (`bg-lavender`), `-soft`, `-deep`, `-pure`
