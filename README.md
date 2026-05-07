# WeasyPrint PDF Creation Skill

A reusable skill + starter kit for creating polished PDFs from HTML/CSS templates using [WeasyPrint](https://weasyprint.org/).

Best for:

- invoices
- reports
- proposals
- one-page briefs
- printable docs
- source-controlled PDF templates

Not best for:

- editing arbitrary existing PDFs
- OCR/scanned documents
- JavaScript-heavy dashboard capture

## Install as a skill

With skills.sh:

```bash
npx skills add https://github.com/slapash/weasyprint-pdf-skill --skill weasyprint-pdf-creation
```

Or clone/read directly:

```bash
git clone https://github.com/slapash/weasyprint-pdf-skill.git
```

## Quick demo

```bash
python3 -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
python scripts/render_pdf.py \
  --template templates/invoice.html \
  --data data/sample-invoice.json \
  --out outputs/invoice.pdf
python scripts/qa_pdf.py outputs/invoice.pdf --expect-pages 1 --must-contain 'Total due' --must-contain 'PAYMENT'
```

Open:

```text
outputs/invoice.pdf
```

## Repo contents

```text
SKILL.md                 # Hermes/skills.sh skill instructions
requirements.txt         # pinned Python deps
scripts/render_pdf.py    # Jinja2 + WeasyPrint renderer
scripts/qa_pdf.py        # lightweight PDF QA helper
templates/invoice.html   # playful print-safe invoice template
data/sample-invoice.json # sample data
outputs/.gitkeep         # render target folder
```

## Why this exists

Most PDF workflows are either ugly markdown exports, fragile browser screenshots, or low-level PDF drawing code.

This workflow keeps the nice part of web design — HTML/CSS — but renders through a print-first engine:

```text
HTML template + print CSS + data → WeasyPrint → PDF → QA
```

## License

MIT
