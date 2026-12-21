# questao-saep

Repositório de trabalho do Gabriel para a elaboração de itens (questões objetivas) no padrão SAEP/SISBIA, curso Técnico em Desenvolvimento de Sistemas.

Aqui ficam a estrutura dos itens, os modelos, os registros de revisão e a memória das decisões do trabalho. O conteúdo das questões é escrito pelo autor; este repositório não substitui o cadastro oficial no SISBIA.

## Estrutura

```
.
├── README.md
├── .claude/
│   ├── memory/               # memória versionada do trabalho (regras, decisões, validações, pendências)
│   └── memory-handoffs/      # atualizações de memória preparadas para aplicar via Claude Code ou commit manual
├── docs/
│   ├── fontes.md             # quais documentos servem de referência e em que versão
│   ├── regras-elaboracao.md  # regras extraídas das fontes, para os cruzamentos dos itens
│   └── checklist-auditoria.md
├── itens/
│   ├── _modelo/              # modelo a copiar para cada item novo
│   └── item-NN/              # um diretório por item atribuído ao Gabriel
│       ├── item.md           # o item (contexto, suporte, comando, alternativas, gabarito, justificativas)
│       ├── metadados.yml     # metadados de cadastro
│       ├── revisao-tecnica.md
│       ├── revisao-pedagogica.md
│       └── assets/           # imagens e arquivos de suporte do item
├── agentes/                  # prompts dos agentes revisores (técnico e pedagógico)
└── assets/                   # arquivos compartilhados entre itens
```

## Como criar um item

1. Copie `itens/_modelo/` para `itens/item-NN/` (NN = número do item na tabela de distribuição).
2. Preencha `metadados.yml` antes de redigir o item.
3. Escreva o item em `item.md`.
4. Registre as revisões técnica e pedagógica nos arquivos de revisão.
5. Anote o resultado em `.claude/memory/validacoes.md`.

## Regras do repositório

- Os documentos de referência no Google Drive são só leitura: nada é alterado lá.
- Toda mudança e todo registro de memória ficam neste repositório.
- Cada validação é registrada na tabela `Item | Esperado | Encontrado | Status | Correção sugerida`.
