# James Digital Media — `jamesdigitalmedia.com`

Fast, mobile-first dark-mode link hub for **[@jamesdigitalmedia](https://www.youtube.com/@jamesdigitalmedia)** hosted on GitHub Pages (`jamesphonegalaxy.github.io` → `jamesdigitalmedia.com`).

Matches the design system of [`jamesphonegalaxy/finds`](https://github.com/jamesphonegalaxy/finds) (`#0b0d12` background, `#131720` cards, `#f59e0b` amber primary accent).

---

## Adding or Editing Link Cards

Edit **`links.json`** directly on GitHub—no HTML changes needed:

```json
{
  "id": "guides",
  "title": "Quick Tech Guides",
  "description": "Step-by-step setup guides from my channel",
  "url": "https://jamesdigitalmedia.com/guides/",
  "badge": "New",
  "icon": "book",
  "featured": false,
  "enabled": true
}
```

- **Hide a link temporarily:** Set `"enabled": false`.
- **Highlight a link:** Set `"featured": true` to pin it first with the amber primary card style.
- **Built-in icons:** `bag`, `youtube`, `book`, `wrench`, `mail`, `link`.

---

## Updating Maya's Avatar (`assets/maya-wave.png` / `.gif`)

- The hero currently loads **`./assets/maya-wave.png`**.
- To swap in an animated version later, upload **`assets/maya-wave.gif`** and change `"avatar"` in `links.json` (and the `src` on `#avatar-img` in `index.html`) to `./assets/maya-wave.gif`.

---

*As an Amazon Associate I earn from qualifying purchases.*
