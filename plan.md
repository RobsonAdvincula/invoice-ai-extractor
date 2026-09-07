# Plan: Invoice AI Extractor — extracção automática de faturas de fornecedores

> Criado: 2026-03-27 · Estimado: 3 dias · Estado actual: Fase 1 em produção limitada

## Estado a 2026-09-08 (actualização)

### Resumo em números
| Medida | Valor | Prova |
|---|---|---|
| Tempo de processamento por fatura | < 60 segundos | medido em produção |
| Precisão em formatos standard | 97%+ | testes manuais com amostras reais |
| Entradas manuais eliminadas | 100% (Fase 1) | log Google Sheets |
| Formatos suportados | PDF digital, PDF digitalizado, layouts mistos | `docs/prompt-design.md` |
| Fase 1 (extracção + log) | Concluída — produção limitada | workflow activo |
| Fase 2–7 | Por fazer | ver secção "O que falta" |

### Por dia do plano: o que ficou feito
| Dia | Estado | Notas |
|---|---|---|
| Dia 1 (2026-03-27) | Feito | Workflow n8n desenhado, prompt engenharia, trigger Google Drive |
| Dia 2 (2026-03-28) | Feito | Integração GPT-4o, Google Sheets append, arquivo do ficheiro |
| Dia 3 (2026-03-29) | Feito | Testes com faturas reais, ajuste de prompt, notificação Gmail |
| Produção limitada | Em curso | Fase 1 activa; Fases 2–7 pendentes de aprovação |

### Desvios face às assunções
| Assunção | O que aconteceu |
|---|---|
| OCR separado necessário para PDFs digitalizados | GPT-4o vision processa directamente sem OCR separado — pipeline simplificado |
| Prazo de pagamento sempre presente | ~15% das faturas não têm prazo explícito — fallback invoice_date+30d implementado |

### O que falta
1. Fase 2 — Validação cruzada de totais (VAT check programático)
2. Fase 3 — Alerta de duplicado (invoice_number já registado na Sheet)
3. Fase 4 — Integração Business Central / ERP
4. Fase 5 — Dashboard de métricas de extracção
5. Fase 6 — Suporte multi-moeda com normalização
6. Fase 7 — Revisão humana assistida para campos com baixa confiança

---

## Objectivo

Eliminar 100% da entrada manual de dados de faturas PDF de fornecedores: o n8n detecta novos ficheiros no Google Drive, o GPT-4o extrai campos estruturados, e o resultado é registado automaticamente no Google Sheets em menos de 60 segundos.

## Critério de sucesso (escrito antes dos testes)

| Nível | Métrica | Alvo |
|---|---|---|
| Primária | Precisão de extracção em formatos standard | >= 95% |
| Guarda | Tempo por fatura end-to-end | < 60 segundos |
| Segurança | Faturas perdidas (não processadas sem erro) | 0 |
| Guarda 2 | Campos em branco indevidos | < 5% por lote |

**Gate:** se a precisão ficar abaixo de 95% em 20 faturas de teste reais, o prompt é revisto antes de qualquer deploy em produção.

## Assunções

| # | Assunção | Consequência se errada |
|---|---|---|
| 1 | GPT-4o vision suficiente para digitalizar PDFs sem OCR separado | Necessário adicionar nó OCR (ex: Google Vision API) antes do GPT-4o |
| 2 | Equipa financeira deposita faturas manualmente na pasta Drive | Necessário automatizar a recepção por email ou integração ERP |
| 3 | Google Sheets suficiente como destino de dados (Fase 1) | Fase 4 substitui por integração directa Business Central |
| 4 | Volume < 100 faturas/dia (dentro de limites GPT-4o rate) | Necessário implementar queue com retries e backoff |
| 5 | Todas as faturas em EUR | Fase 6 trata multi-moeda |

## Decisões que ficam para o cliente

| Decisão | Prazo | Recomendação |
|---|---|---|
| Destino final dos dados (BC vs Sheets permanente) | Fase 4 | Integração BC elimina reentrada |
| Critério de arquivo (pasta por ano, por fornecedor?) | Antes Fase 2 | Por mês/fornecedor facilita auditoria |
| Quem revê faturas de baixa confiança | Antes Fase 7 | Equipa financeira designada |

## Por dia do plano

| Dia | O que fica feito | Estado |
|---|---|---|
| Dia 1 | Trigger Drive, download PDF, envio GPT-4o, resposta JSON | Feito |
| Dia 2 | Append Sheets, arquivo, notificação Gmail | Feito |
| Dia 3 | Testes produção, ajuste prompt, documentação | Feito |
| Fase 2 | Validação VAT + detecção duplicados | Por fazer |
| Fase 3–7 | Roadmap aprovado com cliente | Por fazer |
