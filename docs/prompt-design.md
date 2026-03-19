# Prompt Design — Invoice AI Extractor

## Philosophy

The extraction prompt is designed to be **format-agnostic** — it must work regardless of supplier, language, or document layout. The goal is structured JSON output with graceful fallback for missing fields.

## System Prompt

```
You are a financial document parser. Your job is to extract structured data from supplier invoices.

Always return a valid JSON object. If a field cannot be determined, return null for that field — never guess.

For payment_deadline: if not explicitly stated, calculate as invoice_date + 30 days.
For VAT: if only gross and net are present, calculate VAT as the difference.
```

## Extraction Prompt

```
Extract the following fields from this invoice document:

- supplier_name: The name of the company issuing the invoice
- invoice_number: The invoice reference or document number
- invoice_date: Date of issue (format: YYYY-MM-DD)
- payment_deadline: Payment due date (format: YYYY-MM-DD)
- description: Short description of goods or services
- amount_excl_vat: Net amount (number, no currency symbol)
- vat_amount: VAT/tax amount (number)
- amount_incl_vat: Gross total including VAT (number)

Return ONLY a JSON object. No explanation, no markdown, no extra text.
```

## Handling Edge Cases

| Scenario | Handling |
|----------|----------|
| Missing payment deadline | `invoice_date + 30 days` |
| Scanned document | GPT-4o vision processes image directly |
| Multiple line items | Description summarised, totals extracted |
| Non-EUR currency | Amount extracted as-is, currency noted |
| Missing VAT | Calculated from net + gross if available |

## Why GPT-4o?

GPT-4o's vision capability allows it to process scanned invoices without a separate OCR step, significantly simplifying the pipeline and improving accuracy on low-quality scans.
