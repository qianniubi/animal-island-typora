# 🌿 Animal Island — Typora Theme

> A cozy Typora theme inspired by *Animal Crossing: New Horizons*, built with warm earth tones, mint teal accents, and a playful game-like aesthetic.

[中文文档](./README.zh-CN.md)

---

## ✨ Features

- **Warm & cozy palette** — creamy white backgrounds, warm brown text, mint teal (`#19c8b9`) as the primary accent color
- **Game-style headings** — H1 and H2 rendered as golden dashed capsule badges with leaf icon decorations
- **Custom decorations** — leaf icons in blockquotes, wave dividers for `<hr>`, forest silhouette footer
- **Dark code blocks** — deep warm-brown background with 3D game-feel box shadows
- **Styled tables** — teal gradient header, zebra striping, hover highlight
- **Teal text selection** — `rgba(25, 200, 185, 0.25)` selection highlight
- **Sidebar & quick-open styling** — full sidebar theming with hover and active states
- **Print support** — clean, minimal print stylesheet

---

## 📁 File Structure

```
animal-island-typora/
├── animal-island.css          # Main theme stylesheet
└── animal-island/
    ├── cursor/
    │   ├── cursor-icon.png    # Custom game-style pointer cursor
    │   └── select-cursor.svg  # Text selection cursor
    ├── dividers/
    │   ├── wave-yellow.svg    # HR wave decoration
    │   ├── divider-line-brown.svg
    │   ├── divider-line-teal.svg
    │   ├── divider-line-white.png
    │   └── divider-line-yellow.svg
    ├── footer/
    │   ├── footer-tree.webp   # Forest silhouette at writing area bottom
    │   └── footer-sea.svg     # Sea decoration
    └── icons/
        ├── icon-leaf.png      # Leaf icon used in H1, H2, blockquotes
        ├── icon-camera.svg
        ├── icon-chat.svg
        ├── icon-critterpedia.svg
        ├── icon-design.svg
        ├── icon-diy.svg
        ├── icon-helicopter.svg
        ├── icon-leaf.png
        ├── icon-map.svg
        ├── icon-miles.svg
        ├── icon-shopping.svg
        ├── icon-variant.svg
        ├── location.svg
        ├── page.svg
        └── wifi.svg
```

---

## 🚀 Installation

### Method 1 — Manual (Recommended)

1. Download or clone this repository:
   ```bash
   git clone https://github.com/your-username/animal-island-typora.git
   ```

2. Open Typora, then go to **Preferences → Appearance → Open Theme Folder**.

3. Copy the following into the Typora themes folder:
   - `animal-island.css`
   - `animal-island/` (the entire folder)

4. Restart Typora.

5. Go to **Preferences → Appearance → Theme** and select **Animal Island**.

### Method 2 — Direct Copy

If you just want to try it out, copy `animal-island.css` and the `animal-island/` directory directly into:

| OS | Typora Themes Folder |
|---|---|
| macOS | `~/Library/Application Support/abnerworks.Typora/themes/` |
| Windows | `%AppData%\Typora\themes\` |
| Linux | `~/.config/Typora/themes/` |

---

## 🖼 Style Reference

### Heading Styles

| Level | Style |
|---|---|
| H1 | Gold capsule badge, dashed border, leaf icons on both sides, centered |
| H2 | Light yellow capsule badge, dashed border, leaf icon on left |
| H3 | Green left border (`#6fba2c`), green text |
| H4 | Mint teal text |
| H5 | Secondary warm gray |
| H6 | Muted warm gray |

### Blockquote

Rendered as a floating card with a rounded border and a leaf icon in the top-left corner.

### Code Blocks

Dark background (`#2b2118`) with warm cream text and a 3D game-style box shadow. Hovering lifts the block slightly.

### Horizontal Rule (`---`)

Replaced with a warm yellow wave SVG (`wave-yellow.svg`).

---

## 🛠 Customization

All design tokens are defined as CSS custom properties in the `:root` block at the top of `animal-island.css`. You can override any variable to adjust colors, spacing, or border radii without modifying the rest of the stylesheet.

```css
:root {
    --animal-primary: #19c8b9;   /* Change accent color here */
    --animal-bg:      #f8f8f0;   /* Change main background here */
    --animal-radius:  18px;      /* Change border radius here */
}
```

---

## 📖 Typography

This theme uses three Google Fonts loaded via `@import`:

- **[Nunito](https://fonts.google.com/specimen/Nunito)** — Primary font, rounded and playful, matching the Animal Crossing aesthetic
- **[Noto Sans SC](https://fonts.google.com/noto/specimen/Noto+Sans+SC)** — Chinese character support
- **[Zen Maru Gothic](https://fonts.google.com/specimen/Zen+Maru+Gothic)** — Japanese rounded gothic, reinforcing the game's visual identity

> **Note:** Fonts are loaded from Google Fonts and require an internet connection on first load. For offline use, download and self-host the font files.

---

## 🙏 Credits

- Inspired by **[Animal Crossing: New Horizons](https://www.nintendo.com/games/detail/animal-crossing-new-horizons-switch/)** (Nintendo)
- Design language reference: **[animal-island-ui](https://github.com/guokaigdg/animal-island-ui)** by [@guokaigdg](https://github.com/guokaigdg)

---

## 📄 License

This project is open-sourced under the [MIT License](./LICENSE).

Feel free to use, modify, and distribute this theme. If you find it helpful, a ⭐ star is always appreciated!

---

<p align="center">Made with 🌿 and love for Animal Crossing fans</p>
