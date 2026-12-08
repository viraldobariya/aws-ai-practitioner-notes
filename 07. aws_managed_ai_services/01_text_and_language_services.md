# Text & Language Services: Comprehend, Translate, and Textract

## Amazon Comprehend

Comprehend is a fully managed, serverless Natural Language Processing (NLP) service — you hand it unstructured text, and it finds the structure and meaning inside it. Out of the box, without any training on your part, it can detect the **language** of a piece of text, extract **key phrases** and named **entities** (people, places, brands, events, dates), run **sentiment analysis** (positive, negative, neutral, or mixed), perform **syntax analysis** (tokens and parts of speech), and automatically **group a collection of documents by topic**.

A concrete, everyday use case: feeding a stream of customer support emails into Comprehend to find out what specifically correlates with a negative experience — a recurring phrase, a particular product mentioned, a tone shift — without anyone manually tagging a single email. Another: taking a large, unsorted pile of articles or documents and letting Comprehend's topic modeling organize them by subject automatically.

### Custom Classification

Comprehend's built-in sentiment/entity/language detection works with zero setup, but real businesses usually also need **their own categories** — not "positive vs. negative" but "billing issue vs. technical issue vs. refund request." Custom Classification lets you train a classifier on documents you've labeled yourself: you store labeled training data in S3, Comprehend trains a custom classifier model from it, and from then on new documents get sorted into *your* categories. It supports multiple document types (plain text, PDF, Word, even images), and offers two analysis modes — **real-time** (a single document, synchronous, good for inline routing as a ticket comes in) and **async/batch** (many documents at once, for processing a backlog).

### Named Entity Recognition (NER) vs. Custom Entity Recognition

Plain NER — included in the base service — extracts **general-purpose** entities: people, places, organizations, dates, and similarly standard categories. It knows nothing about your specific business. **Custom Entity Recognition** is the business-specific version: you train Comprehend to recognize terms or phrases that matter only to you — a policy number format, a product SKU pattern, a specific phrase that signals a customer escalation — by giving it a list of example entities plus documents containing them, the same real-time-or-async choice as Custom Classification applies here too.

**Production insight:** Custom Classification and Custom Entity Recognition are the right tool when the categories or terms genuinely are specific to your domain and won't change often. If the "categories" are closer to open-ended, flexible instructions ("classify this ticket's urgency and explain why"), a Bedrock foundation model with a well-written prompt is often faster to iterate on than retraining a Comprehend custom model every time the taxonomy shifts.

## Amazon Translate

Translate is AWS's neural machine translation service: accurate, natural-sounding translation between languages, at scale, usable for both real-time calls and large batch jobs. The two headline use cases are **localizing content** — websites, apps, documentation — for an international audience, and translating large volumes of text efficiently as a backend step in a pipeline (for example, translating incoming support tickets into one common language before they hit a Comprehend sentiment/classification step, so the rest of the pipeline only has to handle one language).

**Production insight:** machine translation quality varies a lot by language pair and domain — a well-resourced pair like English↔Spanish is usually excellent out of the box, while low-resource languages or heavily technical/legal text may need a human review pass before anything customer-facing goes out. Translate also supports custom terminology (a glossary of terms that must always translate a specific way — your own product names, for instance), which is worth knowing about before assuming you'll need a bespoke solution for brand-name consistency.

## Amazon Textract

Textract is OCR plus structure: it extracts text, handwriting, and data from scanned documents — PDFs, images, forms, tables — and, critically, returns it as **structured data**, not just a flat wall of extracted text. Feed it a driver's license and ask for the date of birth, and you get back a clean key-value pair, not a paragraph you have to regex your way through. It specifically understands **forms** (key-value pairs) and **tables** (rows/columns), which plain OCR tools generally don't preserve.

The canonical use cases line up with exactly the kind of document-heavy processes every large organization has: financial services (invoices, loan applications, financial reports), healthcare (medical records, insurance claims), and the public sector (tax forms, ID documents, passports). A concrete pipeline: scan an invoice → Textract extracts vendor name, line items, and total as structured fields → those fields populate an accounting system automatically, with no manual data entry.

**Production insight:** Textract's accuracy on tables and forms is genuinely strong on clean, well-scanned documents, but it degrades the same way any OCR does on poor-quality scans, unusual layouts, or handwriting outside its training distribution — budget for a human review step (Amazon Augmented AI, covered in `05_recommendations_and_human_in_the_loop.md`, plugs in here directly) rather than assuming 100% automation from day one on anything customer- or compliance-sensitive.
