<img width="3780" height="1890" alt="Portada" src="https://github.com/user-attachments/assets/99bde92b-2ce3-40af-b752-f5eec681ca31" />

Material 3 Expressive an Obsidian 1.13+ theme inspired by **Material 3 Expressive** (Android 16/17), designed for a unified experience across **Desktop, Tablet, and Mobile**.

Designed to offer a fluid experience with rounded shapes, expressive typography, dynamic color, and grouped lists.

---

## Features

- **Dynamic Colors (Material You):** Generates complete tonal palettes (surfaces, containers, accents) from your chosen Obsidian accent color—harmonizing the interface, callouts, highlights, Graph View, and Canvas.
- **Adaptive Light & Dark Modes:** Balanced Light and Dark designs that adapt seamlessly to your chosen accent color, giving you a wide variety of personalized color combinations.
  
  <img width="3780" height="1890" alt="Modo oscuro" src="https://github.com/user-attachments/assets/a66822b1-f02e-4d2c-a992-a2a2e0d83a30" />

- **Expressive Typography:** Clean hierarchy from note title to headings and body text using Google Sans Flex / Roboto Flex, while respecting your custom font choices.
- **Grouped Lists & Native Feel:** Android 16/17 style grouped cards for settings and floating menus across Desktop, Tablet, and Mobile.
- **Adaptive Callouts & Built-In Layouts:** Semantic callouts with circular tonal badges, clean tonal role cards (`[!m3-primary]`, `[!m3-secondary]`, `[!m3-tertiary]`, `[!m3-surface]`), plus responsive `[!m3-cards]` and `[!m3-grid]` blocks.
- **Alternate Checkboxes & Dynamic Highlights:** 8 visual task states and accent-adaptive `==highlights==`.
- **Embedded Notes, Graph View & Canvas:** Rounded tonal cards for embedded notes (`![[Note]]`) and dynamic color harmony across Graph View and Canvas.

---

## How to Use

### Changing the Color Palette
Go to **Settings → Appearance → Accent color** and pick any color. The theme automatically builds matching Light and Dark palettes across surfaces, callouts, highlights, Graph View, and Canvas.

### Material You Callouts
Use the four built-in Material 3 callout roles to create clean, icon-free cards that follow your active accent color. Add `-` or `+` after the bracket (for example, `[!m3-primary]-`) to make any callout collapsible.

```markdown
> [!m3-primary] Primary Role
> Highlights key takeaways and main sections.

> [!m3-secondary] Secondary Role
> Soft tonal container for context and supporting notes.

> [!m3-tertiary] Tertiary Role
> Complementary accent card for ideas and creative notes.

> [!m3-surface] Surface Card
> Clean neutral card that blends gently with your page.
```

### Responsive Cards
Wrap a standard bulleted list inside `> [!m3-cards]` to turn each item into a responsive card—ideal for vault homepages, project hubs, and quick links. Cards arrange into multiple columns on desktop/tablet and stack neatly on mobile.

```markdown
> [!m3-cards]
> - **🏠 Vault Home**
>   Link your main dashboards and active areas.
> - **📚 Reading List**
>   Keep books, articles, and references organized.
> - **🎯 Weekly Goals**
>   Review your top priorities at a glance.
```

### Multi-Column Bento Grid
Nest two or more callouts inside `> [!m3-grid]` to display them side by side in equal-height columns. You can mix `m3-*` roles with any standard Obsidian callout (`[!note]`, `[!tip]`, `[!warning]`, etc.), and columns automatically stack on phones.

```markdown
> [!m3-grid]
> > [!m3-primary] Active Focus
> > Place any callouts side by side inside `[!m3-grid]`.
>
> > [!m3-secondary] Quick Reference
> > Great for comparisons, summaries, and dashboards.
>
> > [!m3-tertiary] Ideas
> > Add two, three, or more columns as needed.
```

### Task States (Alternate Checkboxes)
Replace the space inside `- [ ]` with any of these symbols to give tasks a distinct visual state:

| Syntax | State |
| :--- | :--- |
| `- [x]` | Completed |
| `- [/]` | In progress |
| `- [-]` | Cancelled |
| `- [?]` | Question / Needs review |
| `- [!]` | Important / Urgent |
| `- [>]` | Scheduled / Forwarded |
| `- [i]` | Info |
| `- [*]` | Starred / Favorite |

### Highlights, Embeds & Custom Fonts
- **Dynamic Highlights:** Standard `==highlighted text==` adapts automatically to your accent's complementary tone.
- **Embedded Notes:** Embedding a note or heading with `![[Note]]` displays it inside a rounded Material 3 tonal card.
- **Typography:** Uses **Google Sans Flex / Roboto Flex** when available on your device, and respects any custom font you set in **Settings → Appearance → Font**.

---

## Installation

### Via Community Themes (Recommended)
1. Open Obsidian > Settings > Appearance.
2. Under "Themes", click "Manage".
3. Search for **Material 3 Expressive** and click "Install", then "Use".

### Manual Installation
1. Download and extract this ZIP file.
2. Place the extracted folder into your Obsidian vault at: `.obsidian/themes/`
3. Open Obsidian > Settings > Appearance > Themes and select **Material 3 Expressive**.

---

## 🐹 Fuel the Hamster
**Love the theme?** You can support its development by buying me a **sunflower seed** 🌻. Your appreciation allows me to dedicate more time to polishing details and adding features.

[![Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/joangen)

## Development Note
> [!IMPORTANT]
> Material 3 Expressive is under continuous refinement. Feedback, bug reports, and suggestions are always welcome!

## Disclaimer & License
This is an independent project inspired by Google's Material Design guidelines and is not affiliated with or endorsed by Google LLC.

MIT License © 2026 JoanGen
