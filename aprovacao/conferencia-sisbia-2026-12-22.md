# Conferência dos 5 rascunhos no SISBIA pelos slides SAEP_Elaboracao_de_Itens (22/12/2026)

Fonte das regras: `SAEP_Elaboracao_de_Itens.pptx` (Drive, pasta DS-ITENS, só leitura), lido inteiro em 22/12/2026: 64 slides, notas do apresentador e as telas do SISBIA (slides 52 a 59). Nos conflitos com o prompt e os agentes revisores usados antes, valeu o slide.

Os rascunhos foram lidos como estão salvos no SISBIA (abas Metadados, Contexto, Comando, Alternativas e Visualização), não pelo repositório. O item 33 tem as alternativas que o Gabriel incluiu em 22/12/2026.

## Checklist das alternativas (marcado no SISBIA com o pedido do Gabriel)

| Item | Código | Regras que valem | Marcadas | Não marcadas |
|---|---|---|---|---|
| 30 médio | SAEP_101805 | 9 de 9 | todas | nenhuma |
| 31 difícil | SAEP_101811 | 9 de 9 | todas | nenhuma |
| 33 difícil | SAEP_101815 | 7 de 9 | 7 | "Todas as alternativas são claras e objetivas em sua linguagem?" e "Todas as alternativas estão alinhadas gramaticalmente em relação ao comando?" (prefixo "Fórmula SQL:") |
| 34 difícil | SAEP_101817 | 9 de 9 | todas | nenhuma |
| 35 difícil | SAEP_101822 | 9 de 9 | todas | nenhuma |

Depois de salvar, a aba Pendências do item 35 deixou de listar "Checagem de subfunções pendentes nas alternativas"; ficaram só as do contexto e do comando. "Finalizar criação" não foi acionado.

## Checklists de Contexto e Comando (não marcados; aguardam o Gabriel)

| Item | Contexto | Comando |
|---|---|---|
| 30 | 9 de 9 valem | 5 de 5 valem |
| 31 | 9 de 9 valem | 5 de 5 valem |
| 33 | 9 de 9 valem | 4 de 5: falha "O contexto e o comando são inter-relacionados, sendo as duas partes necessárias" (tarefa anunciada no contexto) |
| 34 | 9 de 9 valem | 5 de 5 valem |
| 35 | 9 de 9 valem | 5 de 5 valem |

## Validação

| Item | Esperado | Encontrado | Status | Correção sugerida |
|---|---|---|---|---|
| 33 contexto | Contexto neutro, sem anunciar a tarefa (slides 31 e 32: "o técnico deverá elaborar uma consulta SQL..." no contexto é ERRADO) | "Uma equipe vai criar a tabela FUNCIONARIO no banco de dados de um sistema de recursos humanos, ..." | Não conforme | Trocar a primeira frase por: "O sistema de recursos humanos de uma empresa usa um banco de dados que segue o padrão ANSI da linguagem SQL." e manter o resto do texto a partir de "A tabela DEPARTAMENTO, com chave primária cod_depto, já existe." O comando continua o mesmo. |
| 33 alternativas | Opções paralelas e alinhadas ao comando (slide 33); comando "Qual comando cria a tabela...?" | As 4 opções começam com "Fórmula SQL:" | Não conforme | Tirar "Fórmula SQL: " do início das 4 opções, mantendo o itálico das palavras-chave. Se o SISBIA recusar a gravação sem o prefixo, manter como está e marcar as duas regras manualmente só se achar que valem. |
| 33 justificativas | Distratores: "O estudante pode ter escolhido essa alternativa pois..." (slides 27, 34 e 46) | Começam com "Incorreta." e a correta com "Correta." | Atenção | Apagar "Incorreta. " do início das justificativas de B, C e D e "Correta. " do início da de A. O interruptor CORRETA/INCORRETA já mostra isso. |
| 30, 31, 33, 34, 35 justificativa da correta | "O estudante que escolheu esta alternativa é capaz de <capacidade> para <subfunção> por meio de <conhecimentos>." (slides 34 e 46) | 30, 31, 34 e 35: frase automática do SISBIA com código, maiúscula e ponto antes de "para" ("...computacionais. para 2.4 - Codificar sistemas por meio de Estrutura de dados."). 33: "Os estudantes que acertaram este item, provavelmente, são capazes de..." | Atenção (conflito) | Ver frases abaixo. Conflito: a tela do SISBIA no slide 56 usa a frase automática; o texto dos slides 34 e 46 pede o modelo "O estudante que escolheu...". Valeu o slide de texto. |
| 30 alternativas | Opções numéricas em ordem crescente ou decrescente (slide 33) | A "2 0 2", B "1 4 5", C "1 3 1" (gabarito), D "1 2 2" | Atenção (inferido: a regra fala de números, aqui são sequências) | Reordenar por valor: A "1 2 2", B "1 3 1" (gabarito), C "1 4 5", D "2 0 2". O gabarito passa de C para B. |
| 35 alternativas | Ordem crescente | 60, 63, 70, 73 | OK | Nenhuma |
| 31 alternativas | Ordem de números | Sequências de meio (5 2 1; 5 6 7 8; 5 7 8; 5 8) | OK | Nenhuma; a ordem crescente não se aplica bem a sequências de tamanhos diferentes |
| Todos, distratores | "essa alternativa" (slides 27 e 34) | "esta alternativa" | OK | Opcional. A própria tela do SISBIA no slide 56 usa "esta". |
| Todos, gabarito único e distratores | Um gabarito, distratores com erro real de raciocínio | Conferido por teste de mesa (30, 31), SQLite (33) e cálculo (34, 35) | OK | Nenhuma |
| Todos, comando | Sem "assinale", "qual das alternativas", negativas ou termos absolutos (slide 30) | Nenhum caso | OK | Nenhuma |
| Todos, imagem | Imagem indispensável e com descrição (slide 37) | Nenhum item usa imagem; tabelas e pseudocódigo são texto | OK | Nenhuma |

### Frases do modelo para a justificativa da correta

- Item 30: O estudante que escolheu esta alternativa é capaz de aplicar lógica de programação na resolução de problemas computacionais (C3) para codificar sistemas (2.4) por meio de estrutura de dados (7).
- Item 31: O estudante que escolheu esta alternativa é capaz de aplicar lógica de programação na resolução de problemas computacionais (C3) para codificar sistemas (2.4) por meio de algoritmos de busca e ordenação (8).
- Item 33: O estudante que escolheu esta alternativa é capaz de utilizar técnicas de modelagem e linguagem na manipulação de banco de dados (C4) para realizar interação com banco de dados (1.1) por meio de linguagens DDL, DML e DCL (10).
- Item 34: O estudante que escolheu esta alternativa é capaz de utilizar técnicas de modelagem e linguagem na manipulação de banco de dados (C4) para realizar interação com banco de dados (1.1) por meio de normalização de dados (11).
- Item 35: O estudante que escolheu esta alternativa é capaz de utilizar técnicas de modelagem e linguagem na manipulação de banco de dados (C4) para implantar sistemas (2.2) por meio de instalação e configurações de serviços (12).

Cada frase substitui o parágrafo que começa com "Os estudantes que acertaram". O parágrafo de raciocínio que vem antes pode ficar.

## Erro do item 33 em 21/12: itálico ou filtro de SQL?

- Os slides não têm regra sobre itálico ou palavras estrangeiras (busca em todos os slides e notas).
- O exemplo do próprio SISBIA no slide 56 (SAEP_92815) tem alternativas com SELECT e INNER JOIN em texto simples, salvas sem erro.
- Em 21/12 o texto com CREATE TABLE ... CHECK em texto simples falhou com "0 Unknown Error", que indica a resposta cortada antes de chegar ao sistema. Em 22/12 o texto com as palavras-chave em itálico e o prefixo "Fórmula SQL:" gravou.
- O itálico parte as palavras-chave no HTML (por exemplo `<em>CREATE TABLE</em>`), o que desfaz o padrão que um filtro de segurança procuraria.
- Conclusão (inferida, não confirmada): o mais provável é um filtro contra comandos SQL de criação ou alteração, e não uma regra de itálico. O suporte do SISBIA pode confirmar.

## Atualização 22/12/2026, depois da resposta do Gabriel

Pedido do Gabriel: padronizar a justificativa da correta pelo modelo dos slides, marcar os checklists de Contexto e Comando e deixar os itens prontos para ele finalizar.

| Item | Esperado | Encontrado | Status | Correção sugerida |
|---|---|---|---|---|
| 30, 31, 33, 34, 35 justificativa da correta | Modelo dos slides 34 e 46 | Frase automática trocada pela frase do modelo (lista acima), raciocínio mantido | OK (aplicado e salvo) | Nenhuma |
| 33 contexto | Contexto neutro | Gabriel já tinha trocado a 1ª frase por "O sistema de recursos humanos de uma empresa usa um banco de dados que segue o padrão ANSI da linguagem SQL." | OK | Nenhuma |
| 33 alternativas | Sem prefixo, alinhadas ao comando | Prefixo "Fórmula SQL:" e "Correta./Incorreta." já removidos pelo Gabriel; gravação com itálico nas palavras-chave aceita | OK | Nenhuma |
| 30 ordem das opções | Ordem crescente (inferido) | Mantida A "2 0 2", B "1 4 5", C "1 3 1" (gabarito), D "1 2 2" | Atenção (não aplicado) | Opcional: reordenar e o gabarito passa para B |

Checklists no SISBIA: Contexto 9 de 9, Comando 5 de 5 e Alternativas 9 de 9 nos cinco itens. Depois de recarregar, a aba Pendências dos itens 33, 34 e 35 ficou vazia e o botão "Finalizar criação" ficou disponível; nos itens 30 e 31 cada marcação e cada gravação mostraram mensagem de sucesso. "Finalizar criação" não foi acionado: fica com o Gabriel.

## Conferência com o prompt atualizado (23/12/2026)

Fonte: `prompt_saep_melhorado.md` (Drive, pasta sisbia_saep), alterado por Procópio em 22/12/2026 às 14:13 UTC, lido em 23/12/2026. Os agentes revisores foram alterados no mesmo minuto. Base desta conferência: os textos dos rascunhos como estavam no SISBIA em 22/12 às 10h30 (horário de Brasília) e os arquivos do repositório; o SISBIA não foi aberto.

Regra nova verificada (seção 7): "Ordenação lógica obrigatória: ordene as alternativas por critério explícito (alfabético, numérico crescente/decrescente, cronológico, ordem de aparição no texto ou tamanho crescente/decrescente)."

| Item | Esperado | Encontrado | Status | Correção sugerida |
|---|---|---|---|---|
| 30 ordem | Critério explícito | A "2 0 2", B "1 4 5", C "1 3 1", D "1 2 2": ordem numérica decrescente (202, 145, 131, 122) | OK | Nenhuma. A troca para crescente (gabarito B) fica opcional, não obrigatória |
| 31 ordem | Critério explícito | "5 2 1", "5 6 7 8", "5 7 8", "5 8": crescente comparando valor a valor (o segundo valor sobe: 2, 6, 7, 8) | OK | Nenhuma |
| 33 ordem | Critério explícito | Textos com o mesmo tamanho (184 e 185 caracteres); em ordem alfabética crescente do texto (A ">", B ">=", C "NOT NULL,", D "UNIQUE,") | Atenção (critério existe, mas é pouco visível) | Nenhuma obrigatória |
| 34 ordem | Critério explícito | Textos com 164 caracteres; em ordem alfabética decrescente pela lista de atributos de PRODUTO | Atenção (critério existe, mas é pouco visível) | Nenhuma obrigatória |
| 35 ordem | Critério explícito | 60, 63, 70, 73: crescente | OK | Nenhuma |
| 30, 31, 34, 35 suporte | Seção 5: suporte com "Fonte:" e "Descrição acessível:" | No SISBIA (leitura de 22/12) o suporte tem "Referência: Elaborado pelo autor." e não tem a descrição acessível; o texto existe no repositório | Não conforme com o prompt (os slides só exigem descrição para imagem) | Incluir no fim do bloco do suporte a linha "Descrição acessível:" já escrita em itens/item-30/medio, item-31/dificil, item-34/dificil e item-35/dificil (arquivo item.md de cada um) |
| 5 itens, justificativa da correta | Seção 8: "Os estudantes que acertaram este item, provavelmente, são capazes de..." | Modelo dos slides ("O estudante que escolheu esta alternativa é capaz de..."), escolha do Gabriel em 22/12 | Divergência registrada, mantida a escolha do Gabriel | Nenhuma |
| 5 itens, distratores | Seção 8: começar com "Incorreta." | Começam com "O estudante pode ter escolhido esta alternativa pois", como nos slides e na tela do SISBIA | Divergência registrada | Nenhuma (o interruptor CORRETA/INCORRETA do SISBIA já marca) |
| 30, 31, 35 pontuação | Pergunta com números: maiúscula e sem ponto final | Números sem ponto final | OK | Nenhuma |

Conclusão: os cinco itens seguem um critério explícito de ordenação, então nenhum gabarito precisa mudar. O único ponto novo que falta nos rascunhos é a descrição acessível do suporte nos itens 30, 31, 34 e 35.
