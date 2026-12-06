# wz-rotation

Landing page for **Rotation**, a tiny always-on-top Windows overlay that counts down to the next Warzone Resurgence map rotation.

Served by GitHub Pages from `index.html` on `main`.

## Releasing a new build

The download button links to
`https://github.com/where-are-the-turtles/wz-rotation/releases/latest/download/Rotation.exe`,
so every release must have an asset named exactly `Rotation.exe`
(built from `bin/Release/Rotation.exe` of the Windows project).

If the map list or the schedule offset changes in `CountdownLabel.cs`,
update `MAPS` / `TARGET_ZERO_UTC` in the `<script>` at the bottom of `index.html` to match.

## Translations (EN / PT-BR)

English text lives in the HTML. Every translatable element has a `data-i18n="key"`
attribute (or `data-i18n-title` for tooltips, `data-i18n-alt` for image alt text), and the Portuguese strings are in the
`PT` object in the `<script>`. When you change or add English copy, update the
matching `PT` entry too.

The language is chosen in this order: `?lang=pt` / `?lang=en` in the URL, then the
visitor's last choice (saved in `localStorage`), then the browser's language.
