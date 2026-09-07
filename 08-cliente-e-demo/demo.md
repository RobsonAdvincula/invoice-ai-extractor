# Guião de Demo — Invoice AI Extractor

> Audiência: equipa financeira / gestão
> Duração total: 10 minutos
> Data: usar sempre a versão mais recente deste documento

---

## Checklist de entrada (verificar antes de começar)

- [ ] Workflow n8n activo (toggle ON visível no painel)
- [ ] PDF de fatura de teste preparado (usar `examples/sample-output.json` como referência)
- [ ] Google Drive Pasta Pendentes aberta no browser (separador 1)
- [ ] Google Sheets "Invoices" aberta no browser (separador 2)
- [ ] Painel n8n aberto (separador 3)
- [ ] Cronómetro pronto

---

## Bloco 1 — O problema (2 minutos)

**O que mostrar:** nada ainda — só falar

**O que dizer:**
> "Hoje a equipa financeira recebe faturas de fornecedores em PDF — alguns digitais, alguns digitalizados. Alguém tem de abrir cada fatura, ler os campos, e escrever à mão numa folha de cálculo. São [X] faturas por semana. Isso é [X] horas de trabalho manual, com risco de erro de digitação. O que vamos ver hoje elimina esse processo completamente."

**Números que decidem:** < 60 segundos por fatura, 97%+ precisão, 100% da entrada manual eliminada.

---

## Bloco 2 — Demo ao vivo (6 minutos)

### Passo 1 — Mostrar a pasta "Pendentes" vazia (30 segundos)
- Abrir Google Drive → Pasta Pendentes
- Confirmar que está vazia (ou mostrar que o ficheiro de teste ainda não foi processado)

### Passo 2 — Depositar o PDF (30 segundos)
- Arrastar PDF de fatura de teste para a pasta Pendentes
- **Iniciar cronómetro**
- Dizer: "O sistema detecta o ficheiro automaticamente a cada 60 segundos. Vamos aguardar."

### Passo 3 — Mostrar o painel n8n (30 segundos, enquanto aguarda)
- Abrir separador n8n → mostrar execuções
- "Aqui vemos cada fatura processada. Em caso de erro, aparece aqui com o detalhe."

### Passo 4 — Resultado na Sheets (3 minutos)
- Quando o poll disparar (~60 segundos): mudar para separador Google Sheets
- Mostrar a nova linha adicionada automaticamente
- Destacar cada campo: fornecedor, número, data, prazo, valor, IVA, total, link
- "O link aqui abre directamente o PDF arquivado."
- **Parar cronómetro** — registar o tempo em voz alta: "X segundos."

### Passo 5 — Mostrar o arquivo (1 minuto)
- Voltar ao Google Drive → Pasta Arquivados
- Mostrar que o PDF foi movido automaticamente
- "O original fica arquivado — nunca se perde, e há um link directo a partir da folha de cálculo."

### Passo 6 — Resumo diário Gmail (30 segundos)
- (Opcional se tiver email de exemplo disponível)
- "Uma vez por dia, a equipa financeira recebe um resumo de todas as faturas processadas no dia."

---

## Bloco 3 — O que falta para ligar (2 minutos)

**Dependências do cliente:**
1. Credenciais Google (conta de serviço) autorizadas na conta do cliente
2. IDs das pastas Drive e da Sheets configurados no workflow
3. Email de notificação definido

**O que se entrega:** workflow n8n importável + documentação de configuração.

**Próximo passo se avançar:** sessão de setup com o cliente (~30 minutos).

---

## Plano B (se o sistema falhar durante a demo)

| Problema | Solução |
|---|---|
| Poll não disparou em 60 segundos | Executar manualmente no painel n8n → "Execute Workflow" |
| Erro GPT-4o (rate limit) | Mostrar execução anterior com resultado real em vez de demo ao vivo |
| Google Sheets não atualizou | Abrir `examples/sample-output.json` e mostrar o output esperado |
| Sem internet | Mostrar screenshots da execução anterior com dados reais |

---

## Métricas a citar durante a demo

| Métrica | Valor | Fonte |
|---|---|---|
| Tempo por fatura | < 60 segundos | Medido em produção |
| Precisão em formatos standard | 97%+ | Testes com 20 faturas reais |
| Formatos suportados | Digital PDF, scan, layouts mistos | Testado |
| Custo estimado (100 faturas/mês) | ~$2–$5/mês (só API OpenAI) | Calculado |
