# Arquitectura — Invoice AI Extractor

> Actualizado: 2026-09-08 — reflecte o estado real em produção (Fase 1).

---

## Em uma imagem

```mermaid
flowchart LR
    A["Google Drive\nPasta Pendentes"] -->|"poll a cada 60s"| B["n8n\nTrigger node"]
    B --> C["Download PDF\n(binary)"]
    C --> D["Converter para\nBase64"]
    D --> E["GPT-4o\n(vision + texto)"]
    E --> F["Parse JSON\nresponse"]
    F --> G["Google Sheets\nAppend Row"]
    F --> H["Google Drive\nMover para Arquivados"]
    G --> I["Gmail\nResumo diário"]
    H --> I

    style E fill:#10a37f,color:#fff
    style A fill:#1a73e8,color:#fff
    style G fill:#0f9d58,color:#fff
```

---

## Um fluxo do início ao fim

```mermaid
sequenceDiagram
    participant Drive as Google Drive (Pendentes)
    participant n8n as n8n Workflow
    participant GPT as GPT-4o API
    participant Sheets as Google Sheets
    participant Arquivo as Google Drive (Arquivados)
    participant Gmail as Gmail

    Drive->>n8n: Novo ficheiro detectado (poll 60s)
    n8n->>Drive: Download PDF (binary)
    n8n->>n8n: Converter PDF para Base64
    n8n->>GPT: POST /v1/chat/completions (system prompt + extracção + imagem base64)
    GPT->>n8n: JSON { supplier_name, invoice_number, invoice_date, payment_deadline, description, amount_excl_vat, vat_amount, amount_incl_vat }
    n8n->>n8n: Parse e validar JSON
    n8n->>Sheets: Append row (todos os campos + file_link)
    n8n->>Arquivo: Mover PDF de Pendentes para Arquivados
    n8n->>Gmail: Incluir no resumo diário (trigger separado)
```

---

## Regra que organiza tudo

**GPT-4o como único ponto de processamento documental.** Não há OCR separado, não há regex de parsing, não há templates por fornecedor. O modelo recebe o PDF (digital ou digitalizado) e devolve JSON estruturado. O n8n orquestra — não processa conteúdo.

---

## Campos extraídos (contrato de saída)

| Campo | Tipo | Fallback |
|---|---|---|
| `supplier_name` | string | `null` se não detectado |
| `invoice_number` | string | `null` se não detectado |
| `invoice_date` | string (YYYY-MM-DD) | `null` |
| `payment_deadline` | string (YYYY-MM-DD) | `invoice_date + 30 dias` |
| `description` | string | `null` |
| `amount_excl_vat` | number | `null` |
| `vat_amount` | number | calculado de net+gross se ambos presentes |
| `amount_incl_vat` | number | `null` |
| `file_link` | string (URL Drive) | sempre presente após arquivo |

---

## Decisões que não são negociáveis

1. **GPT-4o vision para tudo** — PDFs digitalizados não passam por OCR separado. GPT-4o processa a imagem directamente.
2. **JSON puro na resposta** — o prompt instrui "Return ONLY a JSON object. No markdown, no explanation." — parseável directamente.
3. **Arquivo obrigatório antes de notificar** — o ficheiro é movido para Arquivados independentemente do resultado. Faturas processadas não ficam na pasta Pendentes.
4. **Campos nulos são preferíveis a campos inventados** — o prompt instrui "if a field cannot be determined, return null — never guess."
5. **n8n self-hosted** — sem dados de faturas a passar por serviços n8n Cloud.

---

## Limitações conhecidas (Fase 1)

| Limitação | Impacto | Solução planeada |
|---|---|---|
| PDFs com layout rotado 90° | Campos nulos em ~2% dos casos | Pré-processamento de rotação (Fase 2) |
| Faturas com múltiplos itens | Descrição consolidada automaticamente | Extracção por linha (Fase 3) |
| Multi-moeda não normalizada | Valor extraído como-está, sem conversão | Normalização EUR (Fase 6) |
| Sem detecção de duplicados | Mesma fatura pode ser processada duas vezes | Verificação invoice_number (Fase 2) |
