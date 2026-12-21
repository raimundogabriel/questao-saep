# Fluxo de aprovação das questões

Cada questão passa pelas etapas abaixo. O status de cada versão fica no campo `status` do seu `metadados.yml`, com os valores do modelo.

| Etapa | Quem faz | O que acontece | Status no `metadados.yml` |
|---|---|---|---|
| 1. Elaboração | Claude ou Gabriel | Versão redigida em `itens/item-NN/<nivel>/item.md` | em andamento |
| 2. Revisão técnica | Claude, na perspectiva do Revisor Técnico | Parecer em `revisao-tecnica.md` | em andamento |
| 3. Revisão pedagógica | Claude, na perspectiva do Revisor Pedagógico | Parecer em `revisao-pedagogica.md` | aguardando revisão |
| 4. Aprovação | Gabriel | Decisão em `aprovacao/aprovacao-questoes.md`: aprovar, ajustar ou reprovar | aguardando revisão |
| 5. Escolha | Gabriel | Uma questão por item, no formato `questão N - nível X` | — |
| 6. Cadastro | Gabriel | Questão escolhida cadastrada no SISBIA; código anotado em `codigo_sisbia` | aprovado |

## Depois da devolução

- **aprovar:** o `status` da versão passa a `aprovado` e a decisão é registrada em `.claude/memory/validacoes.md`.
- **ajustar:** a versão volta para `em andamento`, é corrigida conforme a observação e passa de novo pelas etapas 2 a 4.
- **reprovar:** a versão volta para `a fazer`; uma nova versão do mesmo nível é redigida e segue o fluxo desde a etapa 1.
- **escolha:** a questão escolhida de cada item é registrada em `.claude/memory/decisoes.md`. As demais versões aprovadas ficam no repositório como reserva.

## Numeração

As questões são numeradas de 1 a 15, na ordem dos itens e dos níveis (fácil, médio, difícil):

| Questões | Item |
|---|---|
| 1 a 3 | 30 |
| 4 a 6 | 31 |
| 7 a 9 | 33 |
| 10 a 12 | 34 |
| 13 a 15 | 35 |
