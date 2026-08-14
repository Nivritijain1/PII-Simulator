Privacy-First PII Redaction Engine
A cost-aware, modular DOCX PII redaction engine for prospectuses and ticket/document logs.
Supported PII
PERSON, EMAIL, PHONE, ORGANIZATION/company names, physical/mailing addresses, SSNs, credit-card numbers, DOBs and IPv4 addresses.
Processing pipeline
Parse once: extract body paragraphs, tables, headers/footers and embedded images.
Detect: deterministic validators (regex + semantic checks), optional spaCy PERSON/ORG NER escalation, and OCR for images.
Validate/conflict-resolve: numeric values are not redacted merely because they contain digits; credit cards use Luhn validation; phone candidates require phone-like structure/context; DOB requires DOB context; addresses are extracted as bounded spans; overlapping detections use a semantic priority order.
Replace: the selected cryptographic strategy creates an internal stable/random identity, while a semantic replacement generator creates readable synthetic PII. Raw cryptographic tokens are never written to the document.
Image edit: simple OCR regions use the local editor; complex/low-confidence regions can be escalated to an explicitly injected approved/private GenAI backend. GenAI is never contacted automatically by this package.
Verify: edited images are OCR-scanned again and original detected PII is checked for leakage. The output DOCX is reopened to validate package readability.
Four supported redaction strategies
Exactly four owner-selectable strategies are supported:
`hmac_sha256` — recommended default; deterministic, fast and cost-effective.
`hmac_sha512` — deterministic alternative.
`aes_256_gcm` — reversible authenticated encryption; requires a 32-byte key from secure key management.
`csprng` — cryptographically secure random pseudonymization; useful when unlinkability is more important than deterministic mapping.
No MD5, SHA-1, plain SHA-256, Base64 or custom cryptography is used as a redaction strategy.
Detection logic (high-precision decision tree)
The detector is intentionally not a "regex everything" design. Each text span goes through ordered validators:
Exact deterministic identifiers — email and IPv4 syntax validation.
Strong numeric validators — SSN structure, credit-card Luhn validation plus grouping/card context, and phone structure plus phone-context validation.
Contextual dates — DOB is detected only when a date occurs in the same short clause as a DOB/birth label; ordinary report dates and fiscal years are not DOB.
Bounded addresses — labelled addresses are extracted only up to a postal/PIN code and are anchored to street/locality markers; unlabelled addresses require a stricter structural pattern.
PERSON — deterministic detection requires an explicit person label/honorific; generic title-case text is delegated to optional NER.
ORGANIZATION — legal-suffix detection requires a proper-cased entity sequence; generic prose and section-heading fragments are rejected.
Overlap resolution — validated types outrank weaker numeric interpretations; within the same type, the longest/highest-confidence span wins.
This ordering is specifically designed for prospectuses, where large quantities of years, share counts, reference numbers, financial values, headings and legal boilerplate make naive numeric/NER matching prone to false positives.
Numeric privacy policy
Random numbers, years, page numbers, order/ticket/reference numbers and financial values are not automatically treated as PII. They are redacted only when a supported PII detector and validation rule identifies them as a configured PII type. `numeric_sensitivity_audit()` records candidate numeric patterns for evaluation without redacting them.
Image privacy policy
Images are inventoried during the initial document parse. OCR produces text, confidence and bounding boxes. The same PII detector used for document text is used on OCR output. Only complex/low-confidence regions should be escalated to an approved/private GenAI image editor. A production GenAI adapter must be injected explicitly; this code does not silently upload document images to a network service.
Evaluation
The package includes `pii_redactor.evaluation` for per-type TP/FP/FN/TN, precision, recall, accuracy and F1. Final document-level metrics require an annotated ground-truth set. The CLI therefore does not fabricate accuracy/precision/recall numbers.
Current regression validation
After the latest fixes:
```text
41 passed
```
The regression suite covers fiscal-year false positives, phone-context validation, credit-card/phone overlap, bounded address spans, PERSON/ORG contextual detection, all nine required PII categories, and actual DOCX rewriting.
Usage
```bash
export PII_REDACTOR_SECRET='use-a-secret-manager-in-production'
python -m pii_redactor.cli \
  --input input.docx \
  --output redacted.docx \
  --report report.json \
  --strategy hmac_sha256 \
  --images
```
For AES-256-GCM, provide a secure 32-byte base64url key through `PII_REDACTOR_AES_KEY`.
The optional `en_core_web_sm` spaCy model can improve PERSON/ORG recall. When it is unavailable, the deterministic contextual layer remains active; it does not silently classify every title-cased phrase as a person.
Ensemble detection and zero-leakage policy
The detector uses defense in depth rather than relying on one model: deterministic regex/parsers, structural validators (including Luhn for cards and an IP parser), contextual rules, optional spaCy NER, overlap resolution, and a local adjudication layer. An optional secondary API/LLM adjudicator can be injected for ambiguous candidates; it is disabled by default so sensitive document content is not sent to a network service unless the operator explicitly enables such a backend.
The nine required PII types are PERSON, EMAIL, PHONE, ORGANIZATION, ADDRESS, SSN, CREDIT_CARD, DOB, and IP. Numeric strings are not redacted merely because they contain digits. Years, fiscal periods, page numbers, financial amounts, share counts, order/ticket/reference numbers and similar values require an independent supported PII signal. If an organization or identifier outside the nine required classes is intentionally treated as sensitive, that policy must be documented and evaluated separately.
The redaction stage preserves semantic type (for example, an email becomes a synthetic email) while using one of four selectable cryptographic identity strategies: HMAC-SHA256, HMAC-SHA512, AES-256-GCM, or CSPRNG pseudonymization. No cryptographic method is described as “unhackable”; keys/secrets must be supplied through secure configuration.
Images are OCR'd locally, PII candidates are detected using the same detector family, and simple OCR regions are edited locally. A GenAI editor is an explicit optional adapter and is not called automatically for every image. Every edited image is OCR-verified. The final DOCX is also parsed and scanned again; the pipeline reports PASS only when no original validated PII value remains detectable in the output and all edited images pass their verification gate.
Evaluation policy
Accuracy, precision and recall for the real prospectus require an annotated ground-truth set. The CLI therefore does not fabricate these metrics. The included evaluation utilities support TP/FP/FN/TN and per-type precision, recall, accuracy and F1. A controlled nine-category smoke benchmark is included to validate that all required classes are reachable, while the real-document acceptance gate is post-redaction zero-leakage verification.

Address privacy policy (v1.5.0)
Complete detected address spans are replaced as a single entity with a geographically unrelated synthetic address in Human mode. The replacement does not intentionally preserve the original street, locality, city, district, state, PIN/ZIP, country, landmark, or house number. Repeated occurrences of the same source address remain consistent within a run.
The API health endpoint reports `version: 1.4.0` and `address_strategy: geographically_unrelated_synthetic`, which can be used to confirm that the updated backend is running rather than an older process.
v1.5.0 detector fixes
Address spans now anchor at the first house/plot number in comma-separated numeric lists, so values such as `11/3, 11/4 and 11/5` are included in one complete address span.
Organization name tokens now support all-caps prefixes in mixed-case legal names, so `KSH International Limited` is detected as one organization rather than leaking `KSH`.
Full all-caps legal organization names remain supported.
Regression suite: 41 tests passed.
v1.5.0 high-recall name/entity detector
The PERSON detector is now an evidence-fusion layer rather than a single name regex. It combines explicit labels (`Contact Person`, `Director`, `Promoter`, `Company Secretary`, `Father's Name`, etc.), people-specific prospectus sections such as `Our Promoters` and `Board of Directors`, role-context across neighboring table text, slash/comma-separated list continuation, capitalization, and an optional English-frequency signal (`wordfreq`).
Important: an uncommon/non-English-looking word is not sufficient by itself to classify text as a person or other PII. This avoids the unsafe rule “rare word = PII”. A candidate must also have structural/contextual evidence or NER support. This keeps random financial names, product terms, section headings, and arbitrary numbers from becoming false positives.
The same normalized source entity is mapped through the single pseudonymizer registry, so repeated `PERSON` or `ORGANIZATION` occurrences receive the same replacement throughout the document and OCR image layer.
Prospectus blocks specifically covered
`OUR PROMOTERS: A, B, C, D ...` — every name in the bounded promoter section is scanned.
`Contact Person: A / B / C` — every slash-separated person is scanned.
`Director: A, B` and neighboring role/value table cells.
`Company Secretary: A ... and B` — person-shaped values are extracted without swallowing role labels.
`Book Running Lead Managers` — organization names continue through the normal complete-entity organization detector.
Logo/image handling
OCR can detect text inside a logo but cannot detect a purely graphical logo. v1.5.0 therefore adds a conservative standalone-logo gate: when an embedded image is small/transparent, contains a validated organization signal, and contains little other OCR text, the entire asset is replaced with a neutral synthetic logo. Full-page scans and ID-card images are not replaced wholesale; their detected PII regions continue to be masked by geometry.
Image OCR reliability (v1.5.0)
The image path is now a first-class part of the same redaction pipeline rather than a separate OCR implementation. Embedded DOCX images are extracted once, locally preprocessed, OCR'd with Tesseract using two layout passes (`--psm 6` and `--psm 11`), deduplicated by word/bounding box, and reconstructed into visual line spans before the normal PII detector runs. This is important for multi-word entities such as `KSH INTERNATIONAL LIMITED`, email addresses, slash-separated contact lists, and other text that cannot be reliably classified one OCR word at a time.
The OCR coordinate system is kept identical to the image being edited. Earlier versions could upscale once for preprocessing and then upscale a second time inside OCR, producing bounding boxes larger than the actual output image. v1.5.0 removes that mismatch. The local editor clamps/normalizes boxes, masks only the detected region, fits the synthetic replacement text, and re-embeds the edited PNG/JPEG back into the DOCX.
Windows OCR behavior
The backend does not silently download an OCR executable. `TesseractOCR` discovers `TESSERACT_CMD`, then `tesseract` on `PATH`, then common Windows installation locations. `START_BACKEND.bat` prints whether OCR is `READY` or `NOT AVAILABLE`. If it is unavailable, the API reports `image_ocr_unavailable` instead of claiming that images were successfully checked.
Set `TESSERACT_CMD` when Tesseract is installed outside the common locations, for example:
```bat
set TESSERACT_CMD=C:\Program Files\Tesseract-OCR\tesseract.exe
```
No image is sent to a third-party OCR service by the default configuration.
Image verification
Every image that is OCR'd is processed through a second OCR pass after editing. The API reports, per image:
OCR status (`ok`, `unavailable`, or `error`)
OCR token count
PII detections
editor used (`local` or explicitly injected `genai`)
verification result
any original detected values that remain visible to OCR
`redaction_pass` cannot claim success when OCR is unavailable.

Image redaction v1.4
The image layer now uses local OCR plus geometry-aware label/value binding. It handles identity-card layouts where `Name`, `Father`, `DOB`, PAN/government-ID and address values occur on separate OCR lines. Edited images are re-embedded into the original DOCX media parts and OCR-verified after editing. The default image path is local; no image is sent to a GenAI service.
v1.6.0 detector fixes
Detects Indian Corporate Identity Numbers (CIN) using the strict 21-character CIN structure and explicit/company context; arbitrary 21-digit numbers are not redacted.
Table-aware PERSON detection uses header/column semantics, including `Name of the Shareholder`, `Contact Person`, and `Book Running Lead Managers`.
Promoter sections are parsed as separator-delimited entries so long promoter lists are not truncated after the first few names.
Website domains are detected and replaced with synthetic domains; when a matching organization has already been detected, the website replacement uses the same synthetic company identity.
Repeated organizations/persons are keyed by normalized source value so casing differences map to the same replacement.
