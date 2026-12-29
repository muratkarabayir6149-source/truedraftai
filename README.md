# AIdraftUE

A privacy-first academic writing and originality coach for Turkish and English.
Everything runs in your browser. Your text is never sent anywhere.

Türkçe açıklama: [README.tr.md](README.tr.md)

## Open it

Double-click `index.html`. It opens in your web browser. There is nothing to install.

## Tabs

| Tab | What it does |
| --- | --- |
| **AI Analyzer** | Rates, coaches and revises a text (see below). |
| **Word → PDF** | Upload a `.docx`, check the APA 7 preview, then **Download / Save as PDF**. |
| **Image → PDF** | Add `.jpg`, `.png` or `.webp` images (15 MB each, 30 MB in total), order them, choose the page, then **Create & Save PDF**. |
| **PDF → Word** | Upload a `.pdf`, check the extracted text, then **Download as Word (.doc)**. |
| **Convert ▾** | Designed slides and tables with a live preview and three themes (see [Smart conversions](#smart-conversions)). |

The first three converters produce a clean APA 7 document, not a copy of the original page design. Scanned or
image-only PDFs need OCR first, and multi-column pages and tables may need a quick review in Word.

## Smart conversions

| Conversion | Result | Downloads |
| --- | --- | --- |
| Word → Slides, PDF → Slides | 16:9 slide deck | PDF, HTML deck, Word handout (`.doc`) |
| PDF → Excel | One formatted sheet per table | Excel (`.xlsx`), PDF |
| Excel → PDF | Table report | PDF, Word |
| Word → PDF | Document with styled headings and tables | PDF, Word |

- **Slide templates:** cover, contents (from three main headings on), section, bullet cards, side-by-side comparison
  (two or three short sections in a row), key-value cards (three or more `Key: value` lines), table, numbered
  conclusion boxes and references. Long paragraphs become their sentences. No sentence is shortened or left out.
- **Tables:** contrasting header, zebra rows, numbers aligned right, highlighted total rows, column widths taken from
  the content, repeated headers on new pages.
- **Themes:** Indigo Modern, Corporate Navy, Academic Minimal. The preview changes at once.
- **HTML deck:** open the file in any browser. Arrow keys move, `F` is full screen. It needs no internet.
- **PDF → Excel** exports tables only. If the PDF has none, the app says so.
- **Excel → PDF** reads visible sheets of `.xlsx` files, up to 5,000 rows and 50 columns per sheet and 60,000 cells in total.
  Formulas show their last saved result. Charts, images and cell colors are not carried over.
- Every downloaded file name ends with `_aiue` (`EXPORT_SUFFIX` in the `config` script).

## Use the analyzer

1. Choose the interface language (`TR` / `EN`).
2. Paste text, upload a `.txt`, `.pdf` or `.docx` file, or load a sample.
3. A file is analyzed at once and only its name stays on screen. For pasted text, press **Analyze Text**.
4. Read the **Estimated AI Probability** (%) and the Low / Medium / High sentence distribution.
   Use the **All / High / Medium / Low** buttons to list only the sentences at one level.
5. Select any sentence to see its own rate, why it was flagged and how to improve it.
6. Adjust the suggested rewrite in the coaching panel and press **Apply**, or press
   **Humanize All** to revise the whole draft. The text is analyzed again at once.
   **Undo** reverts the last single or bulk revision (up to 50 steps). A badge next to the score
   shows the change, for example `68% → 24% (-44 pts)`.
7. Under **Export**, choose the humanized text alone or with the analysis summary, then download it. **Copy Text** puts the
   text on the clipboard.

## Revision suggestions

Suggestions come from local rules in the page, not from an external AI model. A rule removes a
filler phrase, replaces a stock phrase with a simpler one, or splits a sentence that is longer
than 30 words or part of an evenly paced passage. Always review the revised draft for
grammar, meaning and natural flow.

- Phrases inside quotation marks are never changed.
- A sentence is split only between two clauses that can stand alone.
- Vague phrases such as "various aspects" get a tip but no suggestion, because only the writer
  knows the missing detail. The same applies when no safe grammatical form is known.

## Export

| Format | How it works |
| --- | --- |
| PDF | Opens the browser's print dialog. Choose **Save as PDF**. |
| Word | Downloads a Word-compatible `.doc` file (HTML with Word namespaces, UTF-8 with BOM). |

Both work offline, use no external library and follow APA 7: A4 page, 2.54 cm margins, Times New
Roman 12 pt, double spacing, 1.27 cm first-line indent, APA heading levels 1-4, tables with
horizontal rules only, and a hanging indent under a `References` or `Kaynakça` heading. The optional
analysis summary is single-spaced.

- From a `.docx` file, headings, bold, italic, underline, lists and tables are kept. Images, text
  alignment, page breaks, headers, footers and page numbers are not.
- In a `.docx` file whose headings were only made bold by hand, short bold lines become headings:
  centered = level 1, left = level 2, bold italic = level 3.
- From a PDF, headings, paragraphs, simple lists, references, bold and italic are inferred from the
  position, size and font of each line. Repeated page headers and page numbers are removed.
- From plain text only paragraphs and the references heading are recognized.
- Every PDF and Word file ends with the site signature. Change it in one place: `SITE_NAME`, `SITE_DOMAIN`
  and `SITE_FOOTER_TEXT` in the first script (`config`) of `index.html`. Copied text has no signature.
- To remove the date, title and file address that some browsers print on each page, turn off
  **Headers and footers** in the print dialog.
- The `.doc` file cannot be loaded into AIdraftUE again. Save it as `.docx` in Word first.

## What is analyzed

Headings, table data and the references section are shown and exported but are neither scored nor
rewritten. Table cells that contain a full sentence are treated as normal text.

The results also show words per sentence, reading time (200 words per minute), the number of
sentences over 30 words, and up to eight repeated words or two-word phrases without common function
words.

### Sections and paragraphs

Sections are found from common titles (Giriş/Introduction, Yöntem/Method, Bulgular/Results,
Tartışma/Discussion, Sonuç/Conclusion and similar) and from first-level headings. Each one is scored
like a text of its own and needs 3 sentences and 40 words. The density list counts transitions and
hedges per 100 words in every paragraph of 20 words or more: up to 3 Low, up to 6 Medium, above that High.

### Similarity & Citation Check

This check looks **only inside the open document**. It does not search the web, Turnitin or any other
database and does not replace a plagiarism report.

- Repeated runs of 5 or more words, and sentences that share at least 80% of their words.
- Quotations of 4 or more words without a source or page number nearby.
- APA citations without a reference entry, and reference entries that are never cited.

### APA 7 Format Inspector

Seven checks: references section, alphabetical order, citations matching references, in-text citation
format, quotations, heading levels, and paragraphs over 200 or sentences over 40 words. Checks with
nothing to inspect are not counted in the score. In Turkish texts "ve" and "&" inside brackets are both
accepted, and only a mix of them is reported.

## Files, online and offline

| Input | Internet needed? | Reader |
| --- | --- | --- |
| Pasted text, samples | No | Built in |
| `.txt` | No | Browser `FileReader` |
| `.pdf` | Yes, to load the reader | PDF.js 6.2.108 (Apache-2.0) |
| `.docx` | Yes, to load the reader | Mammoth 1.13.1 (BSD-2-Clause) |
| `.xlsx` | No | Built in (`DecompressionStream`, `DOMParser`) |

- The maximum file size is **10 MB**. At most 500 pages and 1,000,000 characters are imported;
  the first 100,000 characters are analyzed.
- The PDF and DOCX readers are loaded from `cdn.jsdelivr.net` only when you pick such a
  file. The browser may cache them, but do not rely on that offline.
- **Your document is not uploaded.** The CDN only sees that the library was requested
  (including your IP address).

Text is not stored. The browser asks for confirmation before you leave a page that has text in it.

## Security design

- Document readers run in a temporary `sandbox="allow-scripts"` frame with an opaque origin.
  They receive the chosen file only and cannot read the page or the text you typed.
- A Content Security Policy blocks data requests (`connect-src 'none'`) and allows remote
  scripts only from the two pinned library paths.
- PDF.js and Mammoth are pinned to exact versions and verified with Subresource Integrity hashes.
- User and document text is written to the page only as text, never as HTML. This includes
  suggested and edited sentences and the print document.
- HTML from the DOCX reader is parsed into an inert document. Only headings, paragraphs, lists,
  tables and bold/italic/underline are copied into a new structure; scripts, attributes, links and
  images are dropped. The page and the Word file are built from that structure.
- `.xlsx` files are read by the page itself: document type definitions are refused, and unpacking stops at 60 MB.
- The saved HTML deck has its own policy, which blocks every connection.
- Images are checked by their first bytes and kept as `data:` URLs, because the policy allows no `blob:`
  images. They are freed when they are removed.
- When updating a library, check its security advisories, change the version in both the
  policy and the `extract` script, and recompute the hashes.

## Publish it for free

Upload `index.html`, `LICENSE` and the `legal/` folder together; the footer links to the pages in `legal/`.

### Netlify Drop

1. Create a new folder and put `index.html`, `LICENSE` and the `legal/` folder in it.
2. Open <https://app.netlify.com/drop> and drag the folder onto the page.
3. Sign up (free) and claim the site to keep it. A site that is not claimed is temporary.

To update the site, drag the new folder onto the site's **Deploys** page.

### GitHub Pages

1. Create a free account at <https://github.com> and a new **public** repository.
2. Choose **Add file > Upload files**, upload the files, then **Commit changes**.
3. Open **Settings > Pages**. Under **Build and deployment**, select
   **Deploy from a branch**, branch `main`, folder `/ (root)`, then **Save**.
4. After a few minutes the address is shown on the same page.

## How the Estimated AI Probability works

Five signals are combined. A signal without enough text is left out and the others share its weight.

| Signal | Weight | Needs |
| --- | --- | --- |
| Stock phrases, filler, hedges and inflated verbs (about 130 patterns per language) | 50% | 3 sentences, 40 words |
| Uniform sentence and paragraph lengths (coefficient of variation) | 20% | 4 sentences; 3 paragraphs of 20 words |
| Passive and impersonal predicates, above 40% (TR) or 25% (EN) of sentences | 12% | 4 sentences |
| Low lexical diversity (moving 50-word TTR) | 10% | 50 words |
| Consecutive sentences with the same first word, or both opening with a connector | 8% | 4 sentences |

The coaching panel and the exported summary name the signal behind every flag.

Overall levels: Low 0-34%, Medium 35-64%, High 65-100%.
Single-sentence levels: Low 0-24%, Medium 25-54%, High 55-100%.

The figure is a statistical estimate based on writing patterns, not a neural network, and **not**
definitive proof of authorship. Despite its name it is not a calibrated probability, and 42% does not mean that AI
wrote 42% of the text.

## Limitations

- The rate is a writing-style estimate. It is **not** proof of authorship.
- Thresholds are heuristics and have not been calibrated on a labelled dataset.
- Formal academic writing (passive method sections above all) and second-language writing can score
  unfairly high.
- AI-generated text that avoids stock phrases can score low.
- Scanned or image-only PDFs contain no text; run OCR first.
- The citation checks recognize common APA patterns. Unusual names, institutions with abbreviations or
  numbered citation styles can be missed or flagged by mistake.
- Password-protected files and the old `.doc` format cannot be read.
- The structure of a PDF is inferred, so a heading or paragraph break can be missed. Tables come out
  as lines of text, and columns can come out in a mixed order. Review the result.
- In slides and PDF → Excel, tables are found from text that lines up in columns. Tables with merged cells or cells
  that are far apart can be split in the wrong place. Check the preview.
- A slide deck is HTML, PDF or Word, not an editable `.pptx`.
- PDF page size and orientation are set by the page. Browsers without support for this need landscape chosen by hand.
- A very complex or malicious document can make the tab slow or unresponsive.
- Browser extensions (for example grammar checkers) can read text typed into any page.

## For developers

The file has eight scripts: `config` (site name, domain and signature), `engine` (pure analysis and revision rules), `extract` (file reading), `document`
(document structure, sanitizer, PDF layout and APA 7 output), `workbook` (reads and writes `.xlsx`), `smart-layout` (PDF tables, slide planning, themes, styled tables),
`inspect` (sections, repetition, citations, APA 7 checks)
and `ui`. The styles are precompiled Tailwind CSS (MIT License). Adding a new
Tailwind class requires recompiling that stylesheet. A second, hand-written style block holds
the tabs, the preview, the bars, the filter buttons and the print layout. The logo is an inline SVG; the favicon is the same
drawing as a `data:` URI, so change both together.
The title and description tags in `<head>` spell the name out, because link previews read them without running scripts;
change them too when the name changes. `tests/package3.test.cjs` and `tests/smart-layout.test.cjs` hold the
end-to-end tests (Node.js and Playwright; run with `LC_ALL=C.UTF-8`).

## License

MIT. See [LICENSE](LICENSE). The document readers keep their own licenses.
