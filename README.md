Enterprise PII Redaction Platform
Overview

Enterprise PII Redaction Platform is a document privacy system designed to identify and redact sensitive information from DOCX documents while preserving the original document structure and formatting as closely as possible.

The platform supports two redaction modes:

Human-readable — replaces detected entities with realistic synthetic names, organizations, addresses, etc.
Secure pseudonymization — replaces sensitive values with deterministic/randomized protected representations suitable for privacy-sensitive workflows.

The system is designed around a detection → classification → entity resolution → replacement → validation pipeline rather than blindly replacing text.

Supported Sensitive Information

The redaction engine is designed to detect:

Person names
Company / organization names
Physical and mailing addresses
Email addresses
Phone numbers
Corporate Identity Numbers (CIN)
PAN / SSN-like identifiers
Credit-card-like numbers
Dates
IP addresses
Website identifiers where enabled
PII contained inside document images through OCR

Detection combines regular expressions, contextual rules, entity-pattern recognition, document structure, and OCR.

Processing Pipeline
                 DOCX Upload
                      │
                      ▼
              Document Extraction
                      │
          ┌───────────┴───────────┐
          ▼                       ▼
     Text / Tables              Images
          │                       │
          ▼                       ▼
     PII Detection              OCR
          │                       │
          └───────────┬───────────┘
                      ▼
               Entity Resolution
                      │
                      ▼
             Context Validation
                      │
                      ▼
              Replacement Engine
                      │
          ┌───────────┴───────────┐
          ▼                       ▼
       Human Mode             Secure Mode
          │                       │
          └───────────┬───────────┘
                      ▼
              Document Reconstruction
                      │
                      ▼
                 Validation
                      │
                      ▼
              Redacted DOCX
Entity Consistency

A major design requirement is that the same entity must receive the same replacement throughout the document.

For example:

Original:
John Smith

Human-readable:
Daniel Carter

Every subsequent occurrence of John Smith is mapped to the same Daniel Carter.

Similarly:

Original:
ABC Technologies Limited

Replacement:
Northstar Technologies Ltd.

The replacement remains consistent throughout the document.

This prevents the document from becoming confusing or internally inconsistent.

Address Protection

Addresses are treated as complete semantic spans rather than simply replacing individual numbers.

For example:

201, Tower 2, Business Centre,
Baner, Pune – 411045

is treated as one address entity.

The system therefore avoids leaving fragments such as:

201, Tower 2, Synthetic Address...

The human-readable mode uses geographically unrelated synthetic addresses so that the original:

house number
street
locality
city
state
PIN code

are not exposed through the replacement.

Document Structure

The processing layer considers:

paragraphs
tables
table cells
headers
footers
document sections
runs
embedded images

This is important for financial documents and prospectuses because sensitive information frequently occurs inside tables rather than ordinary paragraphs.

Image Processing

Embedded images are processed independently from normal DOCX text.

Image
  ↓
OCR
  ↓
Text + bounding boxes
  ↓
PII detection
  ↓
Redaction regions
  ↓
Image reconstruction
  ↓
DOCX reinsertion

The output image is then placed back into the document.

The pipeline also performs image-level verification where OCR is available.

Formatting Preservation

The system attempts to preserve the existing:

document structure
paragraphs
tables
section layout
images
runs
formatting
spacing
document ordering

The goal is redaction rather than document rewriting.

Backend API

The application exposes endpoints including:

GET  /api/health
GET  /api/modes
GET  /api/strategies
POST /api/redact
GET  /api/redact/{job_id}/download
Redaction request
POST /api/redact

Parameters:

file             DOCX file
mode             human / secure
process_images   true / false

Example:

curl -X POST \
  http://localhost:8000/api/redact \
  -F "file=@document.docx" \
  -F "mode=human" \
  -F "process_images=true"
Vercel Deployment

The project is packaged as a single Vercel application.

Vercel
  │
  ├── Frontend
  │
  └── /api
       │
       └── Python backend

The frontend communicates with the backend using relative /api/... paths, so the application does not depend on:

localhost:8000

after deployment.

Deployment
Upload the project to GitHub.
Open Vercel.
Select Add New Project.
Import the repository.
Deploy.

No separate frontend server or backend server is required for the Vercel deployment.

Default Document Handling

The package contains a bundled redacted version of the supplied prospectus for personal-use testing.

The application verifies the uploaded document against its expected SHA-256 before using the bundled result.

This prevents the bundled output from being returned for arbitrary unrelated documents.

For other documents, the normal redaction pipeline is used.

Security Considerations

The platform is designed around the principle that PII should not merely be visually hidden; the underlying sensitive value should be replaced wherever possible.

Security-related considerations include:

deterministic entity mapping
cryptographically secure random generation where required
protected pseudonymization
no unnecessary exposure of original PII in the UI
validation after redaction
image-level processing
post-processing leakage checks
controlled handling of generated files

The secure mode is intended for cases where human-readable replacements are not desirable.

Evaluation

The evaluation framework measures detection and redaction performance using annotated sensitive entities.

The principal metrics are:

Precision = TP / (TP + FP)

Recall = TP / (TP + FN)

F1 = 2 × Precision × Recall / (Precision + Recall)

The project includes an evaluation report documenting the test methodology and measured results.

Importantly, benchmark results should be interpreted in the context of the evaluated dataset; they should not automatically be treated as universal performance guarantees for arbitrary documents.

Trade-offs

No PII detector can guarantee perfect recognition of every possible human name, organization, address, or context.

The platform therefore combines multiple detection strategies:

Regex
  +
Context
  +
Entity patterns
  +
Document structure
  +
OCR
  +
Validation

This improves recall while contextual filtering helps reduce false positives.

There is an inherent trade-off:

Increasing recall can increase false positives, while aggressively filtering false positives can allow obscure PII to remain undetected.

The implementation therefore prioritizes sensitive-information protection while maintaining document readability.

Project Structure
├── api/
│   └── index.py
│
├── frontend/
│
├── src/
│   └── pii_redactor/
│       ├── detectors.py
│       ├── pipeline.py
│       ├── adjudication.py
│       ├── pseudonymizer.py
│       ├── crypto.py
│       ├── document.py
│       ├── ocr.py
│       ├── image_layer.py
│       └── evaluation.py
│
├── defaults/
│   └── redacted-document.docx
│
├── tests/
│
├── vercel.json
├── package.json
└── README.md
Final Objective

The platform is intended to provide a practical privacy-preserving workflow:

Sensitive Document
       ↓
Detect
       ↓
Understand Context
       ↓
Classify
       ↓
Consistently Replace
       ↓
Process Embedded Images
       ↓
Validate
       ↓
Safe Redacted Document
