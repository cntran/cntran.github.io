# cntran.github.io

Online resume of Craig Tran, senior software developer: https://cntran.github.io/

A single static page (`index.html` and `assets/styles.css`) with no build step
or dependencies. It supports light and dark mode, reduced motion, and a print
stylesheet that lays the page out as a two-page resume.

## Updating

- Edit `index.html`. Experience entries are `<article class="entry">` blocks;
  projects are `<article class="project">` blocks with a 1200×680 screenshot
  (plus an 800px-wide copy) in `assets/img/`.
- Regenerate the PDF after any change, from a local server:

  ```sh
  python3 -m http.server 8766 &
  "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new \
    --no-pdf-header-footer --print-to-pdf=assets/craig-tran-resume.pdf http://localhost:8766/
  ```
