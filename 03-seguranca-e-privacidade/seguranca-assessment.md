# Assessment de Segurança — Invoice AI Extractor

> Actualizado: 2026-09-08

---

## Lethal Trifecta (Palo Alto)

| Vértice | Presente? | Onde | Mitigação |
|---|---|---|---|
| Acesso a dados privados | Sim | Faturas de fornecedores com NIF, valores, dados bancários potenciais | Acesso à pasta Drive restrito à conta de serviço n8n; dados não saem do ecossistema Google excepto para OpenAI API |
| Exposição a conteúdo não confiável | Sim | PDFs de fornecedores externos — conteúdo não controlado | GPT-4o recebe PDF como imagem/texto para extracção; não executa conteúdo; prompt instrui "Return ONLY JSON" |
| Comunicação/escrita externa | Sim (limitada) | Append Google Sheets + Gmail resumo diário | Escrita em destinos predefinidos e fixos; sem acção dinâmica baseada em conteúdo da fatura |

**Veredicto: ISOLADO**

Dois vértices presentes com mitigações. O terceiro (escrita externa) é limitado a destinos fixos controlados (Sheets específica, Gmail predefinido). Não há execução de código, não há acção dinâmica baseada em instruções contidas na fatura.

**O que seria necessário para SANDBOX:** isolamento completo do processo GPT-4o (sem acesso a rede durante inferência), verificação criptográfica de cada campo extraído, e auditoria de PII em cada linha antes de escrever na Sheets.

---

## OWASP LLM Top 10

| Risco | Controlo | Estado |
|---|---|---|
| LLM01 Prompt injection | Fatura processada como imagem/dados — não como instrução. Prompt usa system role separado de user content. | Mitigado por design |
| LLM02 Sensitive info disclosure | GPT-4o não tem contexto de sessões anteriores (sem memória). Cada fatura é uma chamada isolada. | Mitigado |
| LLM05 Improper output handling | Output do GPT-4o é parseado como JSON estrito. Campos fora do schema são ignorados. | Mitigado |
| LLM06 Excessive agency | GPT-4o só extrai — não executa acções. As acções (append Sheets, mover Drive) são do n8n com credenciais fixas. | Mitigado |
| LLM07 System prompt leakage | System prompt não é exposto ao exterior. Workflow n8n não retorna o prompt em nenhuma saída. | Mitigado |
| LLM09 Misinformation | Campos `null` preferíveis a campos inventados — prompt instrui "never guess". Revisão manual de campos nulos recomendada. | Parcialmente mitigado — sem validação programática de totais (Fase 2) |
| LLM10 Unbounded consumption | Volume limitado por poll interval de 60s e pelo número de PDFs na pasta. Sem endpoint público exposto. | Mitigado para Fase 1 |

---

## Scan de credenciais (2026-09-08)

- `.env.example` no repo — contém apenas nomes de variáveis, sem valores
- `.env` não rastreado pelo git (verificar `.gitignore`)
- Chaves OpenAI e Google configuradas nas credentials do n8n (não no repo)
- Resultado: sem credenciais expostas no código ou histórico git

---

## O que fica em aberto

1. **Validação de totais** — o GPT-4o pode extrair um valor errado sem detecção automática. Fase 2 implementa verificação programática: `amount_excl_vat + vat_amount ≈ amount_incl_vat`.
2. **Retenção de dados** — política de retenção de PDFs arquivados não definida. Faturas com dados de fornecedores pessoa singular podem ser dados pessoais.
3. **Auditoria de acesso** — sem log de quem acedeu à Google Sheet com dados extraídos.
4. **Rate limit OpenAI** — sem circuit breaker se OpenAI rate limit for atingido. Faturas ficam na pasta Pendentes sem processamento silencioso.

---

## Privacidade — facto vs intenção

| Regra | Estado | Evidência |
|---|---|---|
| Dados de faturas não saem do ecossistema cliente excepto OpenAI API | INTENÇÃO — coberto pelos termos OpenAI mas sem verificação técnica | Termos de uso OpenAI API |
| PDFs arquivados acessíveis só a utilizadores autorizados | INTENÇÃO — depende de configuração de permissões Google Drive | Não verificado programaticamente |
| Campos extraídos não contêm mais dados do que o necessário | VERIFICADO — schema fixo de 8 campos definidos no prompt | `docs/prompt-design.md` |
| OpenAI não usa dados de faturas para treino | INTENÇÃO — coberto por termos API mas não verificável tecnicamente | Política OpenAI API |
