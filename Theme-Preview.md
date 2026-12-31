# Astral Oled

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

> [!abstract]- Astral Oled v1.5 <span class="row-meta">Active</span>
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
