# Decisões de Arquitectura — Invoice AI Extractor

> Actualizado: 2026-09-08
> Regra: decisões não se apagam — riscam-se com nova decisão e data.

---

## Tabela de decisões

| Data | Decisão | Motivo | Fonte |
|---|---|---|---|
| 2026-03-27 | **GPT-4o como único motor de extracção (sem OCR separado)** | Testado com 5 faturas digitalizadas: GPT-4o vision processou correctamente sem pré-processamento. Adicionar OCR separado (Google Vision) aumentaria complexidade sem ganho de precisão medido. | Teste manual com faturas reais antes de build |
| 2026-03-27 | **n8n self-hosted (não Cloud)** | Dados de faturas de fornecedores não devem sair da infra controlada pelo cliente para serviços de terceiros como n8n Cloud. Infra self-hosted já existente. | Requisito de privacidade — dados financeiros |
| 2026-03-27 | **Google Sheets como destino de Fase 1** | Implementação mais rápida (< 1 dia vs integração BC). Equipa financeira já usa Sheets. Permite validar o sistema antes de investir em integração ERP. | Decisão de escopo com cliente |
| 2026-03-27 | **Poll a 60 segundos (não webhook Drive)** | Google Drive não tem webhook nativo acessível via n8n sem setup adicional de Cloud Functions. 60s é aceitável para a equipa financeira — não há requisito de processamento instantâneo. | Limitação técnica n8n + Drive |
| 2026-03-27 | **Arquivo obrigatório (não apagar)** | Faturas são documentos contabilísticos com valor legal. Apagar após extracção eliminaria o original. Mover para pasta Arquivados preserva o original com rastreabilidade. | Requisito legal implícito — contabilidade |
| 2026-03-27 | **Campos nulos preferíveis a campos inventados** | GPT-4o pode alucinar valores plausíveis mas incorrectos. Um campo nulo é detectável e corrigível; um valor inventado mas plausível pode passar desapercebido e causar erro financeiro. | Princípio de design — fiabilidade > completude |
| 2026-03-27 | **Fallback prazo de pagamento: invoice_date + 30 dias** | ~15% das faturas de teste não tinham prazo explícito. 30 dias é a convenção de pagamento standard em Portugal. Aprovado pela equipa financeira antes de implementar. | Validação com equipa financeira + teste com 20 faturas |
| 2026-03-27 | **Notificação por resumo diário (não por fatura)** | Volumes altos (ex: 30 faturas/dia) gerariam 30 emails. Resumo diário agrupa tudo numa mensagem — menos ruído, mais acção. | Feedback implícito de usabilidade |
| 2026-03-28 | **Link directo ao PDF arquivado na linha da Sheets** | A equipa financeira precisa frequentemente de consultar o original para validar a extracção ou para enviar ao contabilista. Link directo elimina a necessidade de pesquisar no Drive. | Pedido da equipa financeira durante build |
| 2026-03-29 | **Não bloquear Fase 1 por PDFs com layout rotado** | ~2% dos casos com layout rotado devolvem campos nulos. Bloquear o go-live por 2% de casos extremos atrasaria o benefício dos 98% restantes. Known limitation documentada, solução planeada para Fase 2. | Decisão de priorização com cliente |
| 2026-03-29 | **Descrição consolidada para faturas com múltiplos itens** | Extracção linha-a-linha aumentaria complexidade do schema e do nó de Sheets. Na Fase 1, o total é o que importa para o log financeiro. Extracção detalhada planeada para Fase 3. | Decisão de escopo Fase 1 |
| 2026-09-08 | **Estrutura projeto-padrão aplicada ao dossier** | Alinhamento com o padrão Wise Pirates (referência: Medicapilar-Agente-IA). Dossier criado retroactivamente com base no código e documentação existente. | Skill `/projeto-padrao` — 2026-09-08 |
