# Repro: PDF → DOCX loses light text that needs its vector background

## The file

- `resume.pdf` — a one-page résumé made with a design tool: white text on a dark band that is drawn as vector fills, plus two small icon images. (All data in it is dummy: 张三 / 1881234566 / zs666@foxmail.com.)
- `resume.before.docx` — the PDF → DOCX output before the fix (Filee 2.4.0, commit 301249e9): the band is dropped (text pages never keep vector drawings), so the white text is invisible on the white paper. The document looks empty except for two icon images.
- `resume.after.docx` — the output with the fix: the page is read as a scan (a rendered page picture), so the look is complete.

## What plain text gives

`filee convert resume.pdf --to txt` keeps reading the words with and without the fix, because the words are in the file — only their look needs the dark band behind them.

## Notes for reviewers

- The page has visible words, so the existing "no text → render the page" path did not catch it.
- The fix treats a page as a scan when a noticeable part of its visible text is light ("#D9D9D9" and lighter, luminance ≥ 0.85) — such text needs a dark background, and a text page never writes one.
- Pages of dark text are unaffected; text-only exports (TXT/Markdown) and OCR-layer reads are unaffected.
