# Plano Estratégico — Invoice AI Extractor

> Estado: CONGELADO — criado 2026-03-27. Se houver revisão de escopo, criar novo documento com nova data.

---

## Objectivo e critério de sucesso

**Objectivo:** Eliminar 100% da entrada manual de dados de faturas de fornecedores em PDF, com extracção automática de campos estruturados via GPT-4o e registo automático em Google Sheets.

**Critério de sucesso (escrito antes do primeiro teste):**

| Nível | Métrica | Alvo |
|---|---|---|
| Primária | Precisão de extracção em formatos standard | >= 95% em 20 faturas reais |
| Guarda | Tempo por fatura end-to-end | < 60 segundos |
| Segurança | Faturas processadas com erro sem alerta | 0 |

**Gate:** abaixo de 95% de precisão → prompt revisto e re-testado antes de produção. Não se ajusta o gate depois de ver os resultados.

---

## Decisões fechadas

| # | Decisão | Escolha | Nota |
|---|---|---|---|
| D1 | Modelo de extracção | GPT-4o (visão + texto) | Único modelo testado que processa PDFs digitalizados sem OCR separado |
| D2 | OCR separado | Não — GPT-4o vision suficiente | Validado com 5 faturas digitalizadas antes de fechar |
| D3 | Destino de dados Fase 1 | Google Sheets | Mais rápido de implementar; substituído por BC na Fase 4 |
| D4 | Trigger | Google Drive poll a 60 segundos | Sem webhook Drive disponível em n8n; 60s aceitável para equipa financeira |
| D5 | Arquivo | Mover para pasta "Arquivados" após extracção | Não apagar — auditoria exige conservar originais |
| D6 | Fallback prazo de pagamento | invoice_date + 30 dias se não presente | Regra financeira standard; aprovada por equipa financeira |
| D7 | Notificação | Gmail resumo diário | Não notificação por fatura — evita ruído em dias de alto volume |
| D8 | Stack | n8n (self-hosted) + GPT-4o + Google Drive + Google Sheets | Stack já em uso; zero infraestrutura nova |

---

## Arquitectura (estado planeado = estado actual Fase 1)

```mermaid
flowchart LR
    A[Google Drive\nPasta Pendentes] -->|poll 60s| B[n8n Trigger]
    B --> C[Download PDF]
    C --> D[Base64]
    D --> E[GPT-4o\nvisão + texto]
    E --> F[Parse JSON]
    F --> G[Google Sheets\nAppend row]
    F --> H[Mover para\nArquivados]
    G --> I[Gmail\nResumo diário]
    H --> I
```

**Campos extraídos:**
- `supplier_name`, `invoice_number`, `invoice_date`, `payment_deadline`
- `description`, `amount_excl_vat`, `vat_amount`, `amount_incl_vat`, `file_link`

---

## Fronteiras legais e de privacidade

- Faturas de fornecedores contêm dados de empresa (NIF, morada, valores). Não contêm dados pessoais de consumidores.
- Dados processados via OpenAI API — cobertos pelos termos de uso empresariais da OpenAI (não usados para treino por defeito com chaves de API).
- Google Drive e Sheets: dados residem em conta Google da empresa. Acesso restrito à equipa financeira.
- RGPD: faturas com dados de fornecedores pessoa singular devem ser tratadas como dados pessoais. Identificar se aplicável antes de Fase 4 (integração BC).

---

## Custo estimado (Fase 1)

| Componente | Custo estimado |
|---|---|
| GPT-4o por fatura (input ~2k tokens + imagem) | ~$0.02–$0.05 por fatura |
| n8n self-hosted | Incluído na infra existente |
| Google Drive/Sheets | Incluído em Google Workspace |
| **Total para 100 faturas/mês** | **~$2–$5/mês** |

---

## Roadmap de fases (para decisão futura, não escopo actual)

| Fase | Descrição | Pré-requisito |
|---|---|---|
| Fase 1 | Extracção + log Sheets | **CONCLUÍDA** |
| Fase 2 | Validação VAT + detecção duplicados | Aprovação equipa financeira |
| Fase 3 | Alerta em tempo real (Slack/email) por fatura com erro | Fase 2 estável |
| Fase 4 | Integração Business Central | API BC disponível |
| Fase 5 | Dashboard métricas de extracção | Fase 4 ou volume justifica |
| Fase 6 | Suporte multi-moeda | Requisito cliente |
| Fase 7 | Revisão humana assistida (baixa confiança) | Fase 5 |
