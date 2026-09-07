# Mapa do Dossier — Invoice AI Extractor

> Extracção automática de dados de faturas PDF de fornecedores via GPT-4o + n8n.
> Fase 1 em produção. Fases 2–7 no roadmap.

---

## Ficheiros raiz

| Ficheiro | Para que serve | Quando ler |
|---|---|---|
| `plan.md` | Contrato de execução — objectivo, critérios de sucesso, estado actual | No início de qualquer sessão de trabalho |
| `output.md` | Diário cronológico — decisões, desvios, o "porquê" | Quando precisar de perceber o que aconteceu e porquê |
| `README-DOSSIER.md` | Este ficheiro — mapa do dossier | Na primeira visita |
| `README.md` | Documentação pública do projecto | Para partilhar externamente |

---

## Pastas do dossier

### `01-planeamento/`
Decisões estratégicas fechadas antes do build. Documento congelado — não se reabre.

- `plano-estrategico-2026-03-27.md` — escopo, decisões fechadas, arquitectura, métricas de sucesso

### `02-arquitectura/`
Como o sistema foi efectivamente construído (não como se planeou).

- `arquitectura.md` — diagrama mermaid do fluxo real, campos extraídos, contrato do sistema

### `03-seguranca-e-privacidade/`
Avaliação Lethal Trifecta e controlos de privacidade.

- `seguranca-assessment.md` — veredicto de segurança, OWASP LLM Top 10, o que fica em aberto

### `04-observabilidade/`
O que é monitorizado e porquê não há observabilidade formal na Fase 1.

- `observabilidade.md` — estado actual (N/A Fase 1), o que mudaria com mais volume

### `05-autenticacao/`
Este sistema não tem autenticação de utilizadores. Documento explica porquê e o que mudaria.

- `autenticacao.md` — N/A — workflow interno acedido só pelo n8n

### `06-avaliacao-baterias/`
Avaliação de qualidade da extracção — não é projecto de agente conversacional mas tem testes de qualidade.

- `baterias.md` — resultados dos testes de extracção com faturas reais

### `07-deploy-e-operacao/`
Topologia, variáveis de ambiente, comandos de operação.

- `runbook-deploy.md` — como activar, desactivar, testar e fazer redeploy do workflow

### `08-cliente-e-demo/`
Script de demo cronometrado para equipa financeira.

- `demo.md` — guião de demo de 10 minutos com checklist de entrada

### `09-decisoes-e-licoes/`
Registo datado de todas as decisões de arquitectura não-óbvias.

- `decisoes-de-arquitectura.md` — tabela com data, decisão, motivo, fonte

### `codigo/`
Snapshot da estrutura de ficheiros do repositório.

- `SNAPSHOT.md` — árvore do repo com instrução de regeneração

---

## Código e workflow

| Pasta | Conteúdo |
|---|---|
| `workflow/` | `invoice-ai-extractor.json` — workflow n8n importável |
| `docs/` | `prompt-design.md` — prompt de extracção e gestão de edge cases |
| `examples/` | `sample-output.json` — exemplos de output JSON real |
