# Snapshot do Código — Invoice AI Extractor

> Gerado: 2026-09-08
> Commit de referência: `3884076` (Initial commit: Invoice AI Extractor — GPT-4o + n8n workflow)
> Para regenerar: `git archive HEAD | tar -t`

---

## Árvore de ficheiros

```
invoice-ai-extractor/
├── .env.example                          ← variáveis de ambiente necessárias (nomes, sem valores)
├── README.md                             ← documentação pública do projecto
│
├── workflow/
│   └── invoice-ai-extractor.json        ← workflow n8n completo (importável)
│
├── docs/
│   └── prompt-design.md                 ← system prompt + extraction prompt + edge cases
│
├── examples/
│   └── sample-output.json               ← 3 exemplos de output JSON real
│
├── 01-planeamento/
│   └── plano-estrategico-2026-03-27.md
├── 02-arquitectura/
│   └── arquitectura.md
├── 03-seguranca-e-privacidade/
│   └── seguranca-assessment.md
├── 04-observabilidade/
│   └── observabilidade.md
├── 05-autenticacao/
│   └── autenticacao.md
├── 06-avaliacao-baterias/
│   └── baterias.md
├── 07-deploy-e-operacao/
│   └── runbook-deploy.md
├── 08-cliente-e-demo/
│   └── demo.md
├── 09-decisoes-e-licoes/
│   └── decisoes-de-arquitectura.md
└── codigo/
    └── SNAPSHOT.md                       ← este ficheiro
```

---

## Ficheiros chave e o que contêm

| Ficheiro | Conteúdo relevante |
|---|---|
| `workflow/invoice-ai-extractor.json` | Workflow n8n completo: Trigger Drive, Download PDF, Base64, GPT-4o, Parse JSON, Append Sheets, Mover arquivo, Gmail |
| `docs/prompt-design.md` | System prompt + extraction prompt + tabela de edge cases + razão para escolha de GPT-4o |
| `examples/sample-output.json` | 3 exemplos com todos os campos: Acme Supplies, TechSoft Solutions, Global Logistics PT |
| `.env.example` | `OPENAI_API_KEY`, `GOOGLE_DRIVE_PENDING_FOLDER_ID`, `GOOGLE_DRIVE_ARCHIVED_FOLDER_ID`, `GOOGLE_SHEETS_ID`, `GOOGLE_SHEETS_TAB_NAME`, `NOTIFICATION_EMAIL` |

---

## Instruções para regenerar

```bash
# Árvore completa com tamanhos
git archive HEAD | tar -t

# Só os ficheiros relevantes (excluindo .git e dossier)
find . -not -path "./.git/*" -not -path "./0*" -not -path "./codigo/*" -type f | sort

# Ver diff desde o último snapshot
git diff 3884076 HEAD --name-only
```
