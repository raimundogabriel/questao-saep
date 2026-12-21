# Checklist de auditoria

Marque cada ponto por item e registre o resultado em `.claude/memory/validacoes.md`.

## Estrutura (Revisor Técnico)

- [ ] O item está em `itens/item-NN/<nivel>/`, com NN igual ao número da tabela de distribuição e nivel em `facil`, `medio` ou `dificil`.
- [ ] Cada versão tem `item.md`, `metadados.yml`, `revisao-tecnica.md`, `revisao-pedagogica.md` e `assets/`.
- [ ] `metadados.yml` está completo e bate com a tabela de distribuição.
- [ ] O cruzamento capacidade × função × subfunção × conhecimento existe na matriz vigente.
- [ ] Todo arquivo citado em `item.md` existe em `assets/` e abre.
- [ ] Os identificadores (nomes de tabelas, variáveis, valores) são iguais no suporte, no comando e nas alternativas.
- [ ] O item não cita linguagem, ferramenta ou marca comercial.

## Qualidade do item (Revisor Pedagógico)

- [ ] O item avalia uma única capacidade, no nível cognitivo previsto.
- [ ] O contexto é uma situação-problema real da profissão, sem antecipar a tarefa.
- [ ] O comando é pergunta direta ou frase incompleta, sem termos proibidos.
- [ ] Há 4 alternativas, um único gabarito e distratores plausíveis.
- [ ] Alternativas com paralelismo, extensão parecida e ordenação lógica.
- [ ] Cada alternativa tem justificativa; a do gabarito explica o raciocínio, as dos distratores dizem o erro provável.
- [ ] Suporte, se houver, tem fonte e descrição acessível.
- [ ] O item pode ser respondido em até 3 minutos.
