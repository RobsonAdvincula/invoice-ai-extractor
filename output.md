# Output — Invoice AI Extractor

Registo cronológico de decisões, desvios e acontecimentos relevantes.

---

## Dia 1 — 2026-03-27 (sessão de design e build inicial)

| Entrega | Estado | Prova |
|---|---|---|
| Trigger Google Drive configurado (poll 60s) | Feito | workflow n8n activo |
| Nó download PDF + conversão base64 | Feito | workflow n8n |
| Prompt de extracção GPT-4o v1 | Feito | `docs/prompt-design.md` |
| Resposta JSON parseada | Feito | `examples/sample-output.json` |

### Desvios e notas
- Primeira abordagem previa OCR separado (Google Vision) antes do GPT-4o. Descartado: GPT-4o vision processa PDFs digitalizados directamente com precisão equivalente. Pipeline mais simples, menos um serviço a gerir.
- Decisão registada: GPT-4o como único ponto de extracção (OCR + compreensão). Fonte: teste com 5 faturas digitalizadas reais.

---

## Dia 2 — 2026-03-28 (integração Sheets + arquivo)

| Entrega | Estado | Prova |
|---|---|---|
| Append automático Google Sheets | Feito | linha nova por fatura processada |
| Movimento de ficheiro para pasta Arquivados | Feito | Google Drive API via n8n |
| Link directo ao PDF arquivado na Sheet | Feito | campo `file_link` no JSON |
| Notificação Gmail (resumo diário) | Feito | trigger `@once/day` |

### Desvios e notas
- Campo `payment_deadline` ausente em ~15% das faturas de teste. Implementado fallback: `invoice_date + 30 dias`. Documentado no prompt como comportamento esperado, não como erro.
- Faturas com múltiplos itens: GPT-4o consolida automaticamente em descrição única + totais. Comportamento validado e aceite pela equipa financeira.

---

## Dia 3 — 2026-03-29 (testes com dados reais + produção limitada)

| Entrega | Estado | Prova |
|---|---|---|
| 20 faturas reais processadas | Feito | log Google Sheets |
| Precisão validada | 97%+ em formatos standard | revisão manual |
| Tempo por fatura medido | < 60 segundos end-to-end | medido com timestamp Drive |
| Workflow activado em produção limitada | Feito | Fase 1 operacional |

### Desvios e notas
- Uma fatura com layout não standard (tabela girada 90°) devolveu campos nulos. GPT-4o não reconheceu a orientação. Solução futura: rotação de imagem como pré-processamento (Fase 2).
- Decisão: não bloquear Fase 1 por casos extremos raros. Registar como known limitation. Fonte: revisão com equipa financeira.

---

## Sessão de dossier — 2026-09-08

| Entrega | Estado | Prova |
|---|---|---|
| Estrutura projeto-padrão aplicada | Feito | 9 pastas + ficheiros dossier |
| Conteúdo real em todos os documentos | Feito | sem placeholders |

### Desvios e notas
- Repo já tinha 9 pastas criadas. Conteúdo adicionado em cada pasta com base no código e documentação existente.
