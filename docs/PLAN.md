# Plan

Nothing here is built yet. This says what the arena will test, how it grades, and in what
order it gets built.

## 1. The tests

Each area lists the task, what the grader checks, and what counts as a pass.

### A. Open and save, nothing changed
- **Task:** open the PDF and save it.
- **Checks:**
  - every page draws the same in three readers;
  - the text reads out the same;
  - bookmarks, links, form fields, attachments, tags for screen readers, layers and metadata
    are all still there;
  - the file grows by no more than a set amount;
  - the file is still structurally valid (`qpdf --check`).
- **Pass:** all of them.

### B. Text edits
- **Tasks:** change a word, change a line's size or color, add a line, delete a line. Each on
  plain text, on text in two columns, in a table, and in a non-Latin script.
- **Checks:**
  - the new text reads out, and the old text is gone;
  - the font is the same, or a close match where the edit needs a letter the font lacks;
  - outside the edited area, the page is identical, pixel for pixel, in three readers;
  - other pages are untouched.
- **Pass:** all of them. How far a change spread past its area is reported as a number.

### C. Graphics and picture edits
- **Tasks:** move, resize and delete a picture, a line and a shape; change a line's color.
- **Checks:** the same area-limited comparison as B, and the edited object is where it should
  be.

### D. Markups other apps can read
- **Tasks:** add each standard markup type: highlight, underline, strikeout, sticky note,
  freehand, rectangle, ellipse, line with arrow, polygon, cloud, text box, callout, stamp, and a
  measurement where the editor has one. Add a reply, then flatten.
- **Checks:**
  - each markup has the parts the PDF standard requires, including its drawn appearance;
  - it draws the same in three readers, and two separate libraries list it with the right
    type, author, date, text and replies;
  - after flattening, it's part of the page and no longer a markup.

### E. Redaction: is it really gone? (a security test)
- **Tasks:** redact words, an area, a picture region, and every instance of a word.
- **Checks:** the redacted text or picture must be found nowhere:
  - in the text read by three libraries;
  - in the page's raw drawing instructions, decompressed;
  - in hidden layers, metadata (document information and XMP) and bookmarks;
  - in markups' text, form field values, attachments, and alternate text for screen readers;
  - in the pixels of pictures under the redaction box;
  - in **earlier saved versions still inside the file** (a common real-world leak).
- **Pass:** nothing found anywhere. One find fails the test and is shown in red, whatever the
  other scores are.
- KanzonasPDF's
  [`tests/test_redaction_other_readers.py`](https://github.com/keithlyding/KanzonasPDF/blob/main/tests/test_redaction_other_readers.py)
  is the starting point. It reads with pypdf, pyHanko's reader and pdftotext, and each reader
  must also find the words that weren't redacted, so a reader that silently read nothing
  can't pass.

### F. Forms
- **Tasks:** fill text fields, check boxes, radio buttons and lists; save; reopen; flatten.
- **Checks:** the values are stored, they show in three readers, other readers read them back,
  and flattening leaves the text on the page.

### G. Page operations
- **Tasks:** insert, delete, rotate and reorder pages; merge two files; split one.
- **Checks:** bookmarks, links and jump targets still go to the right place, and page labels and
  form fields survive.

### H. Standards
- every saved file passes qpdf's structure check;
- files that say they're PDF/A pass [veraPDF](https://verapdf.org);
- a tagged file keeps its tags after an edit, checked with veraPDF's PDF/UA rules.

### I. Signatures
- **Tasks:** sign a PDF; add a markup to a signed PDF.
- **Checks:** the signature is valid ([pyHanko](https://github.com/MatthiasValvekens/pyHanko)
  validation), and editing a signed file appends to it and leaves the earlier signature valid.

### J. Speed and memory
- **Tasks:** on a 500-page document and a 60,000-line drawing: open, make one edit, save.
- **Measured:** time and peak memory, for scripted editors only. A person's timings aren't
  comparable.

### K. Export to Word and PowerPoint
- the text comes out the same and in the right reading order (measured as edit distance);
- tables keep their rows and columns, and all the pictures are there;
- a rough look check: the .docx is converted back to PDF and compared. It's labeled rough,
  because Word and LibreOffice lay out pages differently.

### L. OCR (later, maybe)
- letter accuracy on made-up scans in several languages.

## 2. Test files

- **Made-up, from a seed:** a generator writes each area's PDFs (letters, two-column reports,
  tables, forms, drawings, tagged files, signed files, non-Latin text), with the right answer
  known by construction.
- **Real-world, from public collections:**
  [pdf.js's test files](https://github.com/mozilla/pdf.js/tree/master/test/pdfs) and a fixed
  random sample of
  [Common Crawl's PDF collection](https://digitalcorpora.org/corpora/file-corpora/cc-main-2021-31-pdf-untruncated/).
  They're downloaded from a published list with checksums, never redistributed, and used
  mainly for areas A and D.

## 3. Graders

| What | Tools |
| --- | --- |
| Drawing pages | MuPDF (`mutool`), PDFium ([pypdfium2](https://github.com/pypdfium2-team/pypdfium2)), Poppler (`pdftoppm`) |
| Reading text | the same three, plus pypdf |
| Structure | [qpdf](https://github.com/qpdf/qpdf) |
| PDF/A and PDF/UA | veraPDF |
| Signatures | pyHanko |
| Markups and forms | pypdf, and PDFium's annotation and form functions |

- A page counts as drawn correctly only when at least two of the three readers agree with the
  answer.
- An editor's own engine is never its only judge. KanzonasPDF draws with MuPDF, so for it
  MuPDF always needs a second reader to agree.
- MuPDF is AGPL-licensed, so the graders run it as a separate program (`mutool`), never as a
  library inside the arena's own code.

## 4. How editors are run

- **Scripted, with an adapter.** An adapter is a separate program per editor. It gets a task as
  JSON and writes the saved file. The arena only starts it and reads what it writes, so an
  adapter can be in any language, under any license, and can live in the editor's own
  repository.
  - First: KanzonasPDF, through the app's own editing steps. Its adapter lives in the
    KanzonasPDF repository.
  - Then other editors that a script can drive, such as Stirling-PDF (it has a web API),
    pdfcpu and qpdf. Most of these do page operations only, and get N/A elsewhere.
- **By hand.** For desktop editors with no script interface, a printed task sheet: a person does
  each task and uploads the files, which are graded the same way. These results are labeled
  "done by hand", with the editor's version and the date.
- **Commercial editors' licenses** are checked for limits on publishing benchmark results
  before any of their results are published.

## 5. Scores

- **No single overall number at first.** One number hides what matters: an editor that passes
  95% of tests but leaks redacted text is worse than one that passes 80% and doesn't.
- **Per area:** the share of tests passed, with N/A shown apart.
- **Redaction failures** are shown in red at the top of the editor's card.

## 6. Order of work

1. The generator, the graders and the KanzonasPDF adapter for areas A, B, D and E. Run on
   every push here, with KanzonasPDF's builds running the fast part against the app.
2. Areas F, G, H and I; then J and K.
3. Adapters for other scripted editors, then the by-hand track.
4. A results site, on GitHub Pages from this repository.
