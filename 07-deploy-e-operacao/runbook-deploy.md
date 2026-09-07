# Runbook de Deploy e Operação — Invoice AI Extractor

> Actualizado: 2026-09-08

---

## 1. Topologia

```mermaid
flowchart LR
    Drive["Google Drive\n(conta empresa)"] -->|"conta de serviço OAuth2"| n8n["n8n self-hosted\n(infra existente)"]
    n8n -->|"API key"| OpenAI["OpenAI API\nGPT-4o"]
    n8n -->|"conta de serviço OAuth2"| Sheets["Google Sheets\n(conta empresa)"]
    n8n -->|"OAuth2"| Gmail["Gmail\n(conta empresa)"]
    n8n -->|"mover ficheiro"| DriveArquivo["Google Drive\nPasta Arquivados"]
```

**Componentes:**
- n8n: self-hosted, infra existente do cliente — sem deploy de código
- Google Drive: duas pastas (Pendentes e Arquivados)
- Google Sheets: uma spreadsheet com tab "Invoices"
- OpenAI API: GPT-4o com acesso a vision
- Gmail: conta de notificação

---

## 2. Identificadores do ambiente

| Componente | Identificador | Onde encontrar |
|---|---|---|
| Google Drive Pasta Pendentes | `GOOGLE_DRIVE_PENDING_FOLDER_ID` | URL da pasta Drive |
| Google Drive Pasta Arquivados | `GOOGLE_DRIVE_ARCHIVED_FOLDER_ID` | URL da pasta Drive |
| Google Sheets ID | `GOOGLE_SHEETS_ID` | URL da spreadsheet |
| Google Sheets Tab | `GOOGLE_SHEETS_TAB_NAME` | Nome do tab (default: "Invoices") |

---

## 3. Variáveis de ambiente (nomes e origem; nunca os valores)

| Variável | Origem | Onde está configurada |
|---|---|---|
| `OPENAI_API_KEY` | platform.openai.com | Credentials n8n → "OpenAI" |
| `GOOGLE_DRIVE_PENDING_FOLDER_ID` | Google Drive URL | Nodes do workflow n8n (hardcoded no workflow JSON) |
| `GOOGLE_DRIVE_ARCHIVED_FOLDER_ID` | Google Drive URL | Nodes do workflow n8n |
| `GOOGLE_SHEETS_ID` | Google Sheets URL | Nodes do workflow n8n |
| `GOOGLE_SHEETS_TAB_NAME` | Definido na configuração | Nodes do workflow n8n (default: "Invoices") |
| `NOTIFICATION_EMAIL` | Email da equipa financeira | Nodes Gmail do workflow n8n |

**Nota:** este sistema não usa `.env` em produção — configuração reside nas credentials e nodes do n8n.

---

## 4. Credenciais n8n (onde vivem; nunca os valores aqui)

| Credencial n8n | Tipo | Acesso a |
|---|---|---|
| OpenAI API | API Key | GPT-4o extracção |
| Google Drive | OAuth2 | Leitura pasta Pendentes + escrita Arquivados |
| Google Sheets | OAuth2 | Append de linhas |
| Gmail | OAuth2 | Envio de resumo diário |

---

## 5. Comandos do dia a dia

### Activar workflow
1. Abrir painel n8n
2. Navegar para workflow "Invoice AI Extractor"
3. Toggle "Active" → ON
4. Verificar: próxima execução agendada visível no painel

### Desactivar workflow (manutenção)
1. Abrir painel n8n
2. Toggle "Active" → OFF
3. **Confirmar** que não há execuções em curso antes de desactivar

### Importar workflow (novo ambiente)
1. Abrir n8n → Workflows → Import
2. Upload `workflow/invoice-ai-extractor.json`
3. Configurar todas as credentials nos nodes (ver secção 4)
4. Configurar IDs das pastas Drive e Sheets nos nodes
5. Activar workflow

### Testar manualmente
1. Depositar um PDF de teste na pasta Google Drive Pendentes
2. Aguardar até 60 segundos (poll interval)
3. Verificar linha adicionada na Google Sheets tab "Invoices"
4. Verificar PDF movido para pasta Arquivados
5. Verificar link `file_link` abre o PDF correcto

---

## 6. Procedimentos de incidente

### Fatura não processada (permanece em Pendentes > 5 min)

1. Verificar se workflow está activo no painel n8n
2. Verificar execuções recentes — há erros visíveis?
3. Verificar credentials Google Drive (podem ter expirado) — re-autorizar se necessário
4. Verificar quota OpenAI — verificar em platform.openai.com → Usage
5. Executar manualmente: seleccionar execução falhada → "Execute"
6. Se persistir: abrir um teste com PDF simples e verificar cada nó

### Erro de parsing JSON (GPT-4o devolveu resposta inválida)

1. Verificar o campo "Output" do nó GPT-4o na execução falhada
2. Se resposta contém markdown (```json) — ajustar prompt para "Return ONLY a JSON object, no markdown"
3. Se resposta está vazia — verificar quota OpenAI e rate limits
4. Se resposta tem campos inesperados — revisar prompt

### Google Sheets cheia / erro de append

1. Verificar permissões da conta de serviço na Sheets
2. Verificar se o tab "Invoices" existe e tem as colunas correctas
3. Verificar se a spreadsheet atingiu o limite de linhas (Google Sheets: 10M células)

---

## 7. Rotação de credenciais

| Credencial | Frequência recomendada | Processo |
|---|---|---|
| OpenAI API key | Anualmente ou se comprometida | 1. Gerar nova chave em platform.openai.com → 2. Actualizar credential n8n "OpenAI" → 3. Testar com fatura de teste → 4. Invalidar chave antiga |
| Google OAuth2 | Tokens renovados automaticamente | Se conta de serviço comprometida: revogar em Google Cloud Console → re-autorizar credential n8n |

---

## 8. Retenção de dados

| Dados | Retenção | Processo |
|---|---|---|
| PDFs arquivados (Google Drive) | Indefinida (não há cron de limpeza) | Limpeza manual anual recomendada — mover para arquivo frio |
| Linhas Google Sheets | Indefinida | Exportar e arquivar anualmente |
| Logs n8n | 7 dias (por defeito n8n) | Sem persistência externa configurada |

**Recomendação:** definir política de retenção de faturas com equipa financeira antes de Fase 4. Faturas com dados de fornecedores pessoa singular podem ser dados pessoais sujeitos a RGPD.

---

## 9. Migração futura

| Condição | Migração para |
|---|---|
| Fase 4 aprovada | Integração directa Business Central — substituir nó "Append Sheets" por API BC |
| Volume > 100 faturas/dia | Adicionar queue com retries e backoff antes do nó GPT-4o |
| n8n Cloud → self-hosted (ou vice-versa) | Exportar workflow JSON + re-importar + re-configurar credentials |
