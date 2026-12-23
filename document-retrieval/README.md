# Engineering document retrieval

How do you find a turbine drawing when you don’t know the filename and there isn’t a single word on the page?

## What would an engineer remember?

A shop location. A turbine manufacturer. Maybe the repair. Rarely the name someone gave the report twenty years ago.

I built a local Python prototype that leaves the originals in place. It stores extracted text, labels and the reasons for each match separately. That let me test retrieval on small batches. Connecting to SharePoint, enforcing each user’s permissions and indexing the full archive were outside the scope of the prototype.

## Read what the file already knows

Is there usable text?

PyMuPDF checks the selected pages for embedded text. If I can read the original characters, I avoid introducing recognition errors. For scanned PDFs, OCRmyPDF runs optical character recognition (OCR) on a limited set of pages. Direct Tesseract handles images and provides a fallback on rendered PDF pages.

Did the first read fail?

Running two OCR engines on every legible report would duplicate work. In automatic mode, a failure, fewer than 80 characters, low OCR confidence or a short, uncertain result can trigger PaddleOCR. It records the words, their locations on the page and confidence scores so I can inspect what it read.

What would a PDF lose?

A screenshot of a budget hides the formulas behind the totals. I read worksheet names, formulas and saved cell values directly, without recalculating them. Separate readers handle Word tables, slides, CSVs and plain text. For messages I keep fields and attachment names; for shortcuts I read metadata without opening the target.

## Show the passage that earned the match

I wanted the results to answer a practical question: which of these files is worth opening? A generic summary was less useful than seeing the exact words that brought a report to the top.

Python compares phrases, locations, vendors, equipment and years. For “Charlotte Siemens,” a report containing both the workshop and manufacturer offers more evidence than a general Siemens manual. The score orders results for that query; it doesn’t measure how sure the classifier is.

[All projects](../)
