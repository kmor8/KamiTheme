# Kami Theme

A clean, card-based theme for Obsidian, in light and dark. / Tema de tarjetas limpio para Obsidian, en claro y oscuro.

![Dark](screenshot-dark.png)
![Light](screenshot-light.png)

- Three cards: left panel, center pages, right panel, over a night sky with golden stars (or your own color or image).
- Folders colored by first letter, collapsible properties, full-width notes, light animations.
- Works out of the box; adjustable in **Style Settings** (optional): margins, corners, opacity, background, optional glass effect.

## Install
Settings → Appearance → Themes → Browse → "Kami" (once approved), or copy `theme.css` and `manifest.json` into `.obsidian/themes/Kami/`.

## Recommended plugins (optional)
- **Style Settings**: to tweak the theme (optional).
- **File Explorer++**: folder counters and pins.

### For images, banners and icons
- **Pretty Properties**: banner and icon from the `banner:` / `icon:` properties, Notion style.
- **Iconize** (`obsidian-icon-folder`): icons on folders, files, tabs and titles.
- **Image Converter**: resize, align and convert images (the theme hides its hover handles on banners).

Without them the theme still works; those parts just look standard.

## Top bar (Kami UI plugin) / Barra superior
The floating top bar in the screenshots (panel buttons and the Search/Command switch) is **not part of the theme**: themes are CSS only and can't add working buttons. It comes from my plugin **Kami UI**. Without it, Obsidian's normal title bar is used and everything else in the theme still works.

La barra flotante de arriba (botones de paneles e interruptor Buscar/Comando) **no es parte del tema**: viene del plugin **Kami UI**. Sin él se usa la barra normal de Obsidian.

Install Kami UI with BRAT / Instalar con BRAT:
1. Install and enable **BRAT** from Community plugins.
2. Command palette → "BRAT: Add a beta plugin for testing" → `kmor8/Kami-UI`.
3. Enable **Kami UI** in Settings → Community plugins.

Kami UI also has a background picker (color or image) and "Modo capturas" / "Guardar captura" commands.

## Style Settings
Not required: the card view is on by default. Use Style Settings only to change it (margins, corners, opacity, background, glass, or turn the cards off).

## License
MIT
