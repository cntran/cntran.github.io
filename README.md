# cntran.github.io

Online resume of Craig Tran, senior software developer: https://cntran.github.io/

A single static page (`index.html`, with its CSS inlined so nothing blocks the
first paint) with no build step or dependencies. It supports light and dark mode, reduced motion, and a print
stylesheet that lays the page out as a two-page resume.

Design: retro 8-bit touches (square corners, hard pixel shadows) in traditional
Japanese colours. Headings and labels use the system monospace font
(SF Mono, Consolas, Menlo), so there is no web font to load. The print stylesheet
switches back to the system sans-serif.

## Updating

- Edit `index.html`. Experience entries are `<article class="entry">` blocks;
  projects are `<article class="project">` blocks with a 1200×680 screenshot
  saved as WebP at 1200 and 600px wide in `assets/img/`
  (`cwebp -q 78 -resize 600 0 shot.jpg -o name-600.webp`).
- Regenerate the PDF after any change, from a local server:

  ```sh
  python3 -m http.server 8766 &
  "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new \
    --no-pdf-header-footer --print-to-pdf=assets/craig-tran-resume.pdf http://localhost:8766/
  ```

## Email links

Email links pre-fill a subject so messages can be traced: "Hello from your
website" on the page and "Re: your resume" in the PDF. The PDF link is a
`print-only` link next to the `no-print` one in the header; keep both when
editing.
