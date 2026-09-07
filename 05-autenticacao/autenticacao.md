# Autenticação — Invoice AI Extractor

## Não aplicável

Este sistema não tem autenticação de utilizadores porque é um **workflow automatizado interno** — não há utilizadores humanos que acedam ao sistema directamente.

O acesso acontece da seguinte forma:
- O n8n acede ao Google Drive via **conta de serviço Google** (OAuth2 configurado nas credentials do n8n)
- O n8n acede ao Google Sheets via a mesma conta de serviço
- O n8n acede à OpenAI API via **chave de API** configurada nas credentials do n8n
- Nenhum utilizador humano faz login num interface web

---

## Controlo de acesso actual

| Serviço | Mecanismo de acesso | Onde está configurado |
|---|---|---|
| Google Drive | OAuth2 conta de serviço | Credentials n8n (não no repo) |
| Google Sheets | OAuth2 conta de serviço | Credentials n8n (não no repo) |
| OpenAI API | API key | Credentials n8n (não no repo) |
| Gmail (notificações) | OAuth2 conta de serviço | Credentials n8n (não no repo) |

Todas as credenciais residem no sistema de credentials do n8n — nunca em ficheiros no repo.

---

## O que mudaria para autenticação aplicar-se

Se o sistema evoluir para qualquer um destes cenários:

1. **Interface web para a equipa financeira** ver o status de processamento → necessário login com autenticação (email + password ou SSO)
2. **API REST para integração com Business Central** (Fase 4) → necessário autenticação API (chave de API ou OAuth2 client credentials)
3. **Multi-tenant** (vários clientes no mesmo sistema) → necessário isolamento por tenant com autenticação por organização
4. **Acesso externo a fornecedores** para submeter faturas directamente → necessário sistema de convite + autenticação segura

---

## Rotação de credenciais

| Credencial | Quando rodar | Como rodar |
|---|---|---|
| Chave OpenAI | Se suspeita de comprometimento ou anualmente | Gerar nova chave em platform.openai.com → actualizar em credentials n8n → verificar workflow activo |
| OAuth2 Google | Tokens renovados automaticamente pelo n8n | Se account de serviço comprometida: revogar em Google Cloud Console → re-autorizar no n8n |
