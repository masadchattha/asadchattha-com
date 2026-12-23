# CV source — asadchattha.com

`cv.html` is the single source of truth for Muhammad Asad's résumé.
Design follows brittanychiang.com/resume (two column, accent headings) in blue
(#1e4ed8) on white. Page 1 is the résumé, page 2 the project proof page.

## ATS rules (checked 23 Dec 2026 by extracting the PDF text)

- Static fonts only (Helvetica Neue, Arial). Chrome embeds the system UI font as
  Type 3 glyphs and parsers then read "O ct 2025" and "Su pabase".
- Nothing with text may be `position: relative/absolute`: positioned boxes paint
  last, so their text lands at the end of the PDF, away from its section.
- No `letter-spacing`, ligatures off, plain hyphens in date ranges, both months
  written with their year.
- After any edit, extract the text from the PDF and read it top to bottom.

## Rebuild the PDF

```bash
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
  --headless --print-to-pdf=cv_preview.pdf --no-pdf-header-footer \
  "file://$PWD/cv.html"
cp cv_preview.pdf ../main/public/resume.pdf
```

`cv_preview.pdf` is a build artifact and is gitignored. The published copy is
`main/public/resume.pdf`, served at `/resume.pdf` with a `Content-Disposition`
header (see `main/public/_headers` for production and the Vite plugin in
`main/astro.config.mjs` for dev) so it opens inline but downloads as
`Muhammad_Asad_Senior_iOS_Engineer_CV.pdf`.

Each `.page` is locked to `height: 297mm; overflow: hidden`, so overflow is cut
off silently. Page 1 has about 5 mm spare at 8.1pt; check the render after adding a line.
