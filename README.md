# Inkpair

Pick two colors or explore every text and background combination in a six-color palette. See a live specimen, check AA and AAA text contrast, try a suggested text color and export CSS custom properties.

![Bookshop colors with a text contrast ratio of 9.75 to 1](example.svg)

**[Download the project](https://github.com/Santosh0607/palette-contrast/archive/refs/heads/main.zip)** · [Open issues](https://github.com/Santosh0607/palette-contrast/issues) · [Contribute](CONTRIBUTING.md)

Extract the archive and open `index.html` in a modern browser. No package installation, server, sign-in or external data service is required.

## Try a tricky pair

Enter `#767776` on `#FFFFFF`. The displayed ratio rounds to **4.50**, but normal-size AA still fails because the underlying value is below the threshold. The checker compares the unrounded result. Try the suggested color or change the background.

## What it measures

| Text | AA | AAA |
| --- | --- | --- |
| Normal | 4.5 to 1 | 7 to 1 |
| Large | 3 to 1 | 4.5 to 1 |

Large means at least 18 pt regular or 14 pt bold. Read the W3C guidance for [minimum](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html) and [enhanced](https://www.w3.org/WAI/WCAG22/Understanding/contrast-enhanced.html) contrast.

- Only opaque three- and six-digit sRGB hex codes are supported. Check images, transparency and typography in their actual context.
- Suggestions mix the foreground toward black or white in equal RGB steps. They are simple alternatives. Sometimes the background must change to reach 7 to 1.
- The checkmarks in the matrix use your selected target. Each cell's own label is automatically rendered in black or white for readability.
- You can add colors up to 12 per session. Download your CSS before switching presets or closing the page.

## Contributions welcome

We welcome reproducible color cases, keyboard navigation improvements and ways to bring existing palettes into the checker. Include the two colors and the intended text size.

[Find a good first issue](https://github.com/Santosh0607/palette-contrast/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) or [report a reproducible problem](https://github.com/Santosh0607/palette-contrast/issues/new). Check the existing discussion and open pull requests before starting.

## Development

- `contrast.js` contains the calculation logic. `app.js` connects it to `index.html` and `style.css`.
- With Node.js 22 or newer, run `node --test contrast.test.js`.
- With Chrome installed, run `node scripts/browser-check.js`. Set `CHROME_BIN` if the executable is not named `google-chrome`.

[MIT license](LICENSE)
