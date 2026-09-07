# Observabilidade — Invoice AI Extractor

> Actualizado: 2026-09-08

---

## Estado actual: observabilidade mínima (Fase 1)

Este sistema não tem observabilidade formal na Fase 1. O que existe é:

| O que existe | Onde | Limitação |
|---|---|---|
| Log de execuções n8n | Painel n8n (7 dias de retenção por defeito) | Sem persistência externa; sem alertas |
| Registo de faturas processadas | Google Sheets (linha por fatura) | Não é observabilidade — é o output do sistema |
| Resumo diário por Gmail | Email enviado uma vez/dia | Não é observabilidade — é notificação |
| Erros de execução n8n | Painel n8n (execuções falhadas) | Manual — não há alerta automático |

---

## Porquê não há observabilidade formal

Este é um workflow de automação interna com volume baixo (< 100 faturas/dia) e sem utilizadores finais a monitorizar. O custo de implementar OTel, painel e alertas na Fase 1 não é justificado pelo volume.

**O que mudaria para aplicar observabilidade formal:**
- Volume > 100 faturas/dia → latência e erros precisam de monitorização contínua
- Integração com Business Central (Fase 4) → falhas têm impacto em pagamentos
- SLA de processamento formal com a equipa financeira → necessário alertas de SLA breach

---

## O que seria necessário em Fase 2+

### Eventos de produto (sem PII)

| Evento | Dados | Para quê |
|---|---|---|
| `fatura.detectada` | timestamp, tamanho_ficheiro | medir volume e pico |
| `fatura.enviada_gpt` | timestamp, num_paginas | medir input |
| `fatura.extraida` | timestamp, campos_nulos, duracao_ms | medir qualidade e latência |
| `fatura.registada_sheets` | timestamp | confirmar escrita |
| `fatura.arquivada` | timestamp | confirmar arquivo |
| `fatura.erro` | timestamp, tipo_erro | alertas |

### Métricas mínimas para painel

| Métrica | Alvo |
|---|---|
| Faturas processadas/dia | Tendência (não há alvo fixo) |
| Taxa de campos nulos | < 5% por lote |
| Latência mediana (trigger → Sheets) | < 60 segundos |
| Erros GPT-4o (rate limit, timeout) | 0 |
| Custo OpenAI/mês | Monitorização (alerta se > $20) |

### Alertas mínimos

| Alerta | Condição |
|---|---|
| Fatura sem processar > 30 min | PDF em Pendentes há mais de 30 min sem mover |
| Erro GPT-4o repetido | 3 erros consecutivos na mesma hora |
| Campos nulos > 20% num lote | Possível mudança de layout de fornecedor |

---

## Como activar (quando justificado)

1. Configurar webhook de erro no n8n → Slack/email imediato
2. Adicionar nó de logging estruturado (JSON) antes de cada acção crítica
3. Exportar logs para sistema central (ex: Railway Logs + alertas)
4. Criar painel Google Sheets com fórmulas de agregação (volume, taxa de erro, custo estimado)
