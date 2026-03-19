# Invoice AI Extractor

> Automatically extract structured data from supplier invoices (PDF) using GPT-4o and n8n — zero manual entry.

![n8n](https://img.shields.io/badge/n8n-workflow-orange)
![GPT-4o](https://img.shields.io/badge/OpenAI-GPT--4o-blue)
![Google Drive](https://img.shields.io/badge/Google-Drive-green)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

---

## The Problem

Finance teams spend hours every week manually typing supplier invoice data into spreadsheets. Invoices arrive in different formats, from different suppliers, scanned or digital — and someone has to read every one.

## The Solution

A fully automated workflow that:

1. Watches a Google Drive folder for new PDFs
2. Sends the document to GPT-4o for intelligent extraction
3. Populates a Google Sheets row automatically
4. Archives the file and inserts a direct link

**Time per invoice: under 60 seconds. Human effort: zero.**

---

## Architecture

```mermaid
flowchart LR
    A[📁 Google Drive\nPending Folder] -->|New PDF detected\nevery 60s| B[n8n Trigger]
    B --> C[Download PDF]
    C --> D[Convert to Base64]
    D --> E[GPT-4o\nData Extraction]
    E --> F{Scanned\nor Digital?}
    F -->|Digital| G[Extract text layer]
    F -->|Scanned| H[OCR fallback]
    G --> I[Parse JSON response]
    H --> I
    I --> J[📊 Google Sheets\nAppend row]
    I --> K[📁 Move to\nArchived Folder]
    J --> L[✅ Done]
    K --> L
```

---

## Extracted Fields

| Field | Description |
|-------|-------------|
| `supplier_name` | Supplier company name |
| `invoice_number` | Document reference number |
| `invoice_date` | Date of issue |
| `payment_deadline` | Due date (fallback: invoice date + 30d) |
| `description` | Line item or service description |
| `amount_excl_vat` | Net amount |
| `vat_amount` | VAT value |
| `amount_incl_vat` | Gross total |
| `file_link` | Direct link to archived PDF |

---

## Stack

| Component | Tool |
|-----------|------|
| Workflow orchestration | [n8n](https://n8n.io) |
| AI extraction | OpenAI GPT-4o |
| Document storage | Google Drive |
| Output | Google Sheets |
| Notifications | Gmail |

---

## Setup

### Prerequisites
- n8n instance (self-hosted or cloud)
- OpenAI API key (GPT-4o access)
- Google Cloud project with Drive + Sheets API enabled
- Two Google Drive folders: `Pending` and `Archived`

### 1. Clone and configure

```bash
git clone https://github.com/RobsonAdvincula/invoice-ai-extractor.git
cd invoice-ai-extractor
cp .env.example .env
```

Edit `.env` with your credentials:

```env
OPENAI_API_KEY=your_openai_api_key
GOOGLE_DRIVE_PENDING_FOLDER_ID=your_folder_id
GOOGLE_DRIVE_ARCHIVED_FOLDER_ID=your_folder_id
GOOGLE_SHEETS_ID=your_spreadsheet_id
```

### 2. Import the workflow

1. Open your n8n instance
2. Go to **Workflows → Import**
3. Upload `workflow/invoice-ai-extractor.json`
4. Connect your credentials in each node

### 3. Activate

Toggle the workflow to **Active**. Drop a PDF into the pending folder — it processes automatically.

---

## Example Output

```json
{
  "supplier_name": "Acme Supplies Lda",
  "invoice_number": "FAT-2024-00892",
  "invoice_date": "2024-11-15",
  "payment_deadline": "2024-12-15",
  "description": "Office equipment and maintenance services",
  "amount_excl_vat": 1250.00,
  "vat_amount": 287.50,
  "amount_incl_vat": 1537.50,
  "file_link": "https://drive.google.com/file/d/example"
}
```

See `/examples` for more sample outputs.

---

## Prompt Design

The extraction prompt is engineered to handle:
- Multiple invoice layouts and languages
- Missing fields (graceful fallback logic)
- Scanned documents with imperfect OCR
- VAT calculation verification

See [`docs/prompt-design.md`](docs/prompt-design.md) for the full prompt and reasoning.

---

## Results

- **Processing time:** < 60 seconds per invoice
- **Accuracy:** 97%+ on standard invoice formats
- **Formats supported:** Digital PDF, scanned PDF, mixed layouts
- **Manual effort eliminated:** 100% for data entry

---

## License

MIT — free to use, adapt, and build on.

---

*Built by [Robson Advincula](https://linkedin.com/in/robsonadvincula) — AI & Automation Consultant*
