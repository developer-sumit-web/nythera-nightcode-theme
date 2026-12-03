<div align="center">
  <img src="https://github.com/developer-sumit-web/nythera-nightcode-theme/raw/main/nythera-nightcode.png" width="128" height="128" alt="Nythera Nightcode Icon">

  <img src="https://raw.githubusercontent.com/developer-sumit-web/nythera-nightcode-assets/main/Nythera-Nightcode-Header.png" alt="Nythera-Nightcode-Header">

  <p>A dark theme built for myself.</p>

  <img src="https://raw.githubusercontent.com/developer-sumit-web/nythera-nightcode-assets/main/preview-main.png" alt="Nythera Nightcode Preview">
  <p>
    <a href="https://marketplace.visualstudio.com/items?itemName=sumit-dev.nythera-nightcode">Marketplace</a> ·
    <a href="https://github.com/developer-sumit-web/nythera-nightcode-assets">More Screenshots</a> ·
    <a href="https://github.com/developer-sumit-web/nythera-nightcode-theme/issues">Issues</a>
  </p>
</div>
---

### Notes

I made this for my own setup because standard Gruvbox felt too bright on an OLED screen at night, while most low-contrast themes made variables and keywords blend together.

- **Syntax:** Gruvbox palette with brightness manually lowered per token.
- **UI / Workbench:** Custom deep-navy surfaces (`#0f161f` editor background) built from scratch.
- **Tuned on:** 1920×1200 OLED (100% sRGB). Contrast may look slightly different on IPS/TN panels.

---

### Install

Search **`Nythera Nightcode`** in VS Code Extensions (`Ctrl+Shift+X`), or install via Quick Open (`Ctrl+P`):

```text
ext install sumit-dev.nythera-nightcode
```

---

### Screenshots

Captured with **Fira Code** (`13px`). Additional languages are in the [assets repo](https://github.com/developer-sumit-web/nythera-nightcode-assets).

**JavaScript**
![JavaScript](https://raw.githubusercontent.com/developer-sumit-web/nythera-nightcode-assets/main/screenshots/javascript.png)

**Java**
![Java](https://raw.githubusercontent.com/developer-sumit-web/nythera-nightcode-assets/main/screenshots/java.png)

**C++**
![C++](https://raw.githubusercontent.com/developer-sumit-web/nythera-nightcode-assets/main/screenshots/cpp.png)

**Python**
![Python](https://raw.githubusercontent.com/developer-sumit-web/nythera-nightcode-assets/main/screenshots/python.png)

---

### My `settings.json`

The screenshots above use a minimal layout (right sidebar, top activity bar, hidden scrollbars):

```json
{
  "editor.fontFamily": "'Fira Code', monospace",
  "editor.fontSize": 13,
  "editor.lineHeight": 22,
  "editor.letterSpacing": 0.2,
  "editor.padding.top": 15,
  "editor.bracketPairColorization.enabled": true,

  "editor.minimap.autohide": "mouseover",
  "editor.scrollbar.vertical": "hidden",
  "editor.scrollbar.horizontal": "hidden",

  "editor.cursorSmoothCaretAnimation": "on",
  "editor.cursorBlinking": "smooth",
  "editor.smoothScrolling": true,

  "workbench.sideBar.location": "right",
  "workbench.activityBar.location": "top",
  "workbench.layoutControl.enabled": false,
  "workbench.tree.indent": 12,
  "workbench.tree.renderIndentGuides": "none",

  "window.commandCenter": false,
  "window.menuBarVisibility": "toggle",
  "explorer.compactFolders": false,
  "breadcrumbs.enabled": false
}
```

---

### Issues

Spot an unthemed token or broken contrast? [Open an issue](https://github.com/developer-sumit-web/nythera-nightcode-theme/issues) with a screenshot and the language name.

---

MIT License
