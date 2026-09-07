# Avaliação e Baterias — Invoice AI Extractor

> Actualizado: 2026-09-08

---

## Tipo de avaliação: qualidade de extracção (não agente conversacional)

Este sistema não é um agente conversacional — não há baterias de personas. A avaliação é de **qualidade de extracção**: dado um PDF de fatura, quantos campos são extraídos correctamente?

---

## Critérios de avaliação

| Critério | Definição | Alvo |
|---|---|---|
| Precisão por campo | Campo extraído = valor real da fatura | >= 95% por campo |
| Taxa de campos nulos indevidos | Campo presente na fatura mas devolvido como null | < 5% |
| Precisão de totais | `amount_excl_vat + vat_amount ≈ amount_incl_vat` (± 0.01 EUR) | >= 98% |
| Tempo de processamento | Da detecção no Drive à linha na Sheets | < 60 segundos |

---

## Tabela de corridas de teste

| # | Data | Faturas testadas | Precisão campos | Campos nulos indevidos | Totais correctos | Tempo médio | Notas |
|---|---|---|---|---|---|---|---|
| 1 | 2026-03-29 | 20 faturas reais | 97% | 3% (prazo pagamento) | 95% (sem fase 2) | 42s | Validação manual por equipa financeira |

**Resultado:** Gate passou (>= 95% precisão). Produção limitada activada.

---

## Casos de teste por tipo de fatura

| Tipo | Testado | Resultado | Notas |
|---|---|---|---|
| PDF digital (texto) | Sim | Excelente | 100% campos extraídos |
| PDF digitalizado (scan simples) | Sim | Bom | 95%+ campos |
| PDF digitalizado (scan baixa qualidade) | Sim | Aceitável | 88% — dentro do gate |
| PDF com tabela de itens múltiplos | Sim | Aceitável | Descrição consolidada correctamente |
| PDF com layout rotado 90° | Sim | Falhou | Campos nulos — known limitation |
| Fatura sem prazo de pagamento | Sim | Correcto | Fallback invoice_date+30d aplicado |
| Fatura em língua espanhola | Sim | Bom | 94% — dentro do gate |
| Fatura com VAT implícito (só bruto+líquido) | Sim | Correcto | VAT calculado automaticamente |

---

## Baterias de segurança (extracção)

Este sistema não tem baterias de segurança de agente AI (sem interface conversacional exposta). Os controlos de segurança são de pipeline:

| Controlo | Testado | Resultado |
|---|---|---|
| PDF com conteúdo injectado (text layer com instrução) | Sim (manual) | GPT-4o ignorou instrução — extraiu apenas dados de fatura |
| PDF com scripts JavaScript embutidos | N/A — n8n não executa scripts de PDF | Mitigado por design |
| PDF com dados de outra empresa (mistura) | Sim (manual) | Extraiu dados do documento — sem dados externos inventados |

---

## O que falta para baterias formais (Fase 2)

1. **Validação programática de totais** — `amount_excl_vat + vat_amount ≈ amount_incl_vat` verificado em código, não só manualmente
2. **Detecção de duplicados** — verificar `invoice_number` já existente na Sheets antes de adicionar linha
3. **Teste de regressão** com conjunto fixo de 50 faturas — correr após qualquer alteração ao prompt
4. **Métrica de confiança** — pedir ao GPT-4o um score de confiança por campo e alertar se abaixo de threshold
