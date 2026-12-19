# cntran.github.io

Online resume of Craig Tran, senior software developer: https://cntran.github.io/

A single static page (`index.html`, with its CSS inlined so nothing blocks the
first paint) with no build step or dependencies. It supports light and dark mode, reduced motion, and a print
stylesheet that lays the page out as a two-page resume.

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

## Email addresses

The page uses `cntran+resume@gmail.com` (subject "Hello from your website") and
the PDF uses `cntran+pdf@gmail.com` (subject "Re: your resume"), so mail can be
traced to where it came from. The PDF address is a `print-only` link next to
the `no-print` one in the header; keep both when editing.

