# Registro de decisões

| Data | Decisão | Motivo | Quem decidiu |
|---|---|---|---|
| 2026-12-21 | Criar a estrutura inicial do repositório (itens, modelos, memória versionada) | Pedido do Gabriel: "pode criar a estrutura do repo e commitar" | Gabriel |
| 2026-12-21 | Memória e registros ficam no repositório, não no Google Drive | Pedido do Gabriel: Drive só leitura | Gabriel |
| 2026-12-21 | Frase do gabarito segue o prompt e os agentes revisores ("Os estudantes que acertaram este item, provavelmente, são capazes de...") e não a do PPTX | Conflito entre fontes; vale o arquivo mais recente | Regra do canal (versão mais recente) |
| 2026-12-21 | Metadados e regras extraídas do material de referência podem ficar no repositório público | Pedido do Gabriel: "pode enviar tudo para o repo mesmo publico" | Gabriel |
| 2026-12-21 | Três versões por item (fácil, médio, difícil) em `itens/item-NN/facil/`, `medio/` e `dificil/`, cada uma uma cópia completa de `_modelo/`; a raiz do item guarda só o `metadados.yml` com o cruzamento comum | Pedido do Gabriel: "monte 3 questões para cada item, uma de nivel facil, outra de nivel medio e outra de nivel dificil e deve seguir extritamente a estrutura que esta no repo". Assim nenhum campo novo foi criado e cada versão pode ser cadastrada sozinha no SISBIA | Claude, a partir do pedido do Gabriel |
| 2026-12-21 | Item 34 sem 3FN: fácil em 1FN e médio e difícil em 2FN | O item 11 (aprovado, outro elaborador, mesmo cruzamento) já usa 3FN | Claude |
| 2026-12-21 | Padrão de desempenho: 2.4 → 5; 1.1 (item 33) → 5; 1.1 (item 34) → 3; 2.2 (item 35) → 3 no fácil e no difícil, 2 no médio | Escolha pelo conteúdo de cada versão; o Gabriel pode trocar | Claude (proposta) |
| 2026-12-21 | Numerar as questões de 1 a 15 (item 30 = 1 a 3, 31 = 4 a 6, 33 = 7 a 9, 34 = 10 a 12, 35 = 13 a 15), commitar uma por vez e criar `docs/fluxo-aprovacao.md` e `aprovacao/aprovacao-questoes.md` | Pedido do Gabriel: "faça o commit de todas as questçoes em sequencia faça fluxos de aprovação e monte um arquivo com cada questão para eu aprovar e devolver com a escolha, exemplo: questão 1 - nivel dificil" | Gabriel |
| 2026-12-21 | Questões escolhidas para o SISBIA: item 30 = questão 2 (médio), item 31 = questão 6 (difícil), item 33 = questão 9 (difícil), item 34 = questão 12 (difícil), item 35 = questão 15 (difícil) | Escolha do Gabriel em `aprovacao/aprovacao-questoes.md` (commit 1b494c7). As outras 10 ficam como reserva | Gabriel |
