# Cover Page Maker

A simple, free tool for making assignment cover pages. Fill in your details, see the page update live, and save it as an A4 PDF. It runs entirely in your browser, with no sign-up, no server and nothing to install.

**Live demo:** https://nihad-006.github.io/cover_page_maker/

## Features

- Live A4 preview that updates as you type
- Editable institution, department, document type, course details, student details and teacher details
- Multi-line "Submitted to" section
- Custom logo upload, which is also used as the faint background watermark
- One-tap **Save as PDF** with print styles set up for A4 and no margins
- Works on phones, tablets and desktops, with automatic light and dark mode for the form (the cover page itself always stays white)
- Nothing you type is uploaded or stored anywhere

## How to use

1. Open the live link above.
2. Fill in the fields: header, course details, your name, registration number, session and teacher details.
3. (Optional) Under **Logo**, upload your institution's logo. Tap **Use Sylhet logo** to go back to the default.
4. Check the preview on the right (or below, on a phone).
5. Tap **Save as PDF**. In the print window choose:
   - **Destination:** Save as PDF
   - **Margins:** None
   - **Background graphics:** on (otherwise the watermark and the grey title highlight will not appear)
6. Save the file and print or submit it.

If the print window does not open on your phone, use your browser's menu: **Share → Print**, then save as PDF.

## Project structure

```
cover_page_maker/
├── index.html   # the whole app (HTML, CSS and JavaScript in one file)
└── README.md
```

## Run locally

No build step is needed. Download `index.html` and open it in any modern browser.

## Deploy your own copy (GitHub Pages)

1. Fork this repository, or create a new one and upload `index.html`.
2. The main file **must be named `index.html`**, in lowercase and in the repository root.
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to *Deploy from a branch*, then choose branch `main` and folder `/ (root)`, and save.
5. After a minute or two your site will be live at `https://<your-username>.github.io/<repository-name>/`.

## Customising

All text defaults are in the `D` object near the bottom of `index.html`:

```js
var D = {
  uni: 'Sylhet Engineering College, Sylhet',
  dept: 'Department of Computer Science & Engineering',
  type: 'Assignment',
  code: 'EEE 0714 2111',
  ...
};
```

Change these values to set your own defaults. The default logo is stored as a base64 image in the `gear` variable. Replace it with your own logo's data URL, or simply use the upload button at runtime.

Fonts (Almendra SC and Patrick Hand) are loaded from Google Fonts. If you are offline, a serif fallback is used.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| The live page shows this README instead of the app | The file is not named `index.html`. Rename it exactly and commit again. |
| Page is blank or old after updating | Wait a minute, then hard refresh (Ctrl/Cmd + Shift + R). |
| Watermark or grey title background missing in the PDF | Turn on **Background graphics** in the print window. |
| PDF has extra margins or runs onto two pages | Set **Margins** to **None** and **Scale** to 100% (Default). |
| Layout looks different on another device | Preview is scaled to fit the screen. The PDF is always A4. |

## Notes

The default logo and the sample course and teacher details are examples. Replace them with your own institution's details, and make sure you have permission to use any logo you upload.
