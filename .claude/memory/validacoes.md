# Validações

Uma linha por verificação. Status: `OK`, `Não conforme`, `Pendente`.

| Data | Item | Esperado | Encontrado | Status | Correção sugerida |
|---|---|---|---|---|---|
| 2026-12-21 | Repositório | Estrutura de pastas para itens, modelos e memória | Repositório vazio (sem commits) | OK após este commit | Estrutura criada no commit inicial |
| 2026-12-21 | 30, 31, 33, 34, 35 | Cruzamento válido na matriz ativa | C3×2.4 (7, 8); C4×1.1 (10, 11); C4×2.2 (12) | OK | Nenhuma |
| 2026-12-21 | 34 | Cruzamento sem repetir item já aprovado | Mesmo cruzamento de um item aprovado de outro elaborador | Pendente | Confirmar com o responsável pela tabela ou variar o tema |
| 2026-12-21 | 30, 31, 33, 34, 35 | Dificuldade definida na tabela | Vazia | Pendente | Gabriel define a dificuldade |
| 2026-12-21 | Estrutura (auditoria) | Árvore igual à descrita no README | Igual: .claude/, docs/, itens/, agentes/, assets/ | OK | Nenhuma |
| 2026-12-21 | Estrutura (auditoria) | Um diretório `itens/item-NN/` por item do Gabriel na tabela | item-30, 31, 33, 34, 35; nenhum a mais ou a menos | OK | Nenhuma |
| 2026-12-21 | Estrutura (auditoria) | Cada item com `item.md`, `metadados.yml`, as duas revisões e `assets/` | Todos presentes; `item.md` e revisões só com o número do item trocado no modelo | OK | Nenhuma (itens ainda não redigidos) |
| 2026-12-21 | Estrutura (auditoria) | `metadados.yml` bate com a tabela | Bate com a versão da tabela modificada às 14:54 (Rio) | OK | Nenhuma |
| 2026-12-21 | Estrutura (auditoria) | `metadados.yml` completo | Faltam dificuldade, padrão de desempenho e tema nos 5 itens | Pendente | Gabriel define |
| 2026-12-21 | Estrutura (auditoria) | Modelo `_modelo/metadados.yml` com os mesmos campos dos itens | Faltavam `capacidade_descricao` e `subfuncao_descricao`; conhecimentos em outro formato | Não conforme, corrigido | Modelo alinhado aos itens neste commit |
| 2026-12-21 | Estrutura (auditoria) | `agentes/` com os arquivos que o README cita | `revisor-tecnico.md` e `revisor-pedagogico.md` não existem | Pendente | Gabriel fornece os prompts |
| 2026-12-21 | Estrutura (auditoria) | `docs/fontes.md` com a versão da tabela usada | Data da tabela desatualizada (ela mudou às 14:54) | Não conforme, corrigido | Data atualizada neste commit |
| 2026-12-21 | Estrutura (auditoria) | Assets citados existem | Nenhum asset citado ainda; só `.gitkeep` | OK | Nenhuma |
| 2026-12-21 | 30 fácil | C3 × 2.4 × 7, Aplicar; gabarito único | Pilha; teste de mesa simulado; gabarito a | OK | Nenhuma |
| 2026-12-21 | 30 médio | idem; relaciona 2+ informações | Matriz 3×3 com laços aninhados; simulado; gabarito c | OK | Nenhuma |
| 2026-12-21 | 30 difícil | idem; vários dados, alternativas próximas | Fila de registros com reinserção; simulado; gabarito b; seis repetições | OK (atenção ao tempo) | Gabriel confere se cabe em 3 min |
| 2026-12-21 | 31 fácil | C3 × 2.4 × 8, Aplicar; gabarito único | Busca sequencial; simulado; gabarito c | OK (atenção) | Distrator d é o menos atrativo; trocar se o Gabriel quiser |
| 2026-12-21 | 31 médio | idem; relaciona 2+ informações | Uma passagem da bolha; simulado; gabarito c | OK | Nenhuma |
| 2026-12-21 | 31 difícil | idem; vários dados, alternativas próximas | Busca binária; simulado com as três hipóteses de erro; gabarito c | OK | Nenhuma |
| 2026-12-21 | 33 fácil | C4 × 1.1 × 10, Aplicar; gabarito único | GRANT SELECT, INSERT; gabarito b | OK | Nenhuma |
| 2026-12-21 | 33 médio | idem; relaciona 2+ informações | UPDATE executado em banco de teste; gabarito b | OK (atenção) | Alternativas começam com o mesmo trecho SQL, como no item 11 aprovado |
| 2026-12-21 | 33 difícil | idem; vários dados, alternativas próximas | CREATE TABLE executado em banco de teste com 6 casos; gabarito a | OK (atenção) | Alternativas longas (~185 caracteres) |
| 2026-12-21 | 34 fácil | C4 × 1.1 × 11, Aplicar; tema diferente do item 11 (3FN) | 1FN, telefones multivalorados; gabarito a | OK | Nenhuma |
| 2026-12-21 | 34 médio | idem; relaciona 2+ informações | 2FN com chave composta; gabarito b | OK | Nenhuma |
| 2026-12-21 | 34 difícil | idem; vários dados, alternativas próximas | 2FN, preço de lista × valor negociado; extensões iguais; gabarito d | OK | Nenhuma |
| 2026-12-21 | 35 fácil | C4 × 2.2 × 12, Aplicar; gabarito único | Parâmetros de conexão por ambiente; gabarito d | OK (atenção) | Pode ser lido como Lembrar; aceitável em Fácil |
| 2026-12-21 | 35 médio | idem; relaciona 2+ informações | Ordem de scripts DDL na implantação; gabarito c | Pendente | Gabriel confirma se o conhecimento 12 cobre a criação da estrutura do banco na implantação |
| 2026-12-21 | 35 difícil | idem; vários dados, alternativas próximas | Limite de conexões simultâneas; gabarito b | OK | Nenhuma |
| 2026-12-21 | 15 versões (estrutura) | Cada versão com item.md, metadados.yml, as duas revisões e assets/ | Presentes em itens/item-NN/{facil,medio,dificil}/ | OK | Nenhuma |
| 2026-12-21 | 15 versões (forma) | Comando com ?, sem termos proibidos; 4 alternativas ordenadas, sem ponto final; fórmula do gabarito; 3 distratores no padrão SISBIA | Conferido por script nos 15 arquivos | OK | Nenhuma |

Revisões das 15 versões feitas por Claude nas perspectivas dos agentes revisor técnico e pedagógico (pasta sisbia_saep). O parecer de cada versão está em `revisao-tecnica.md` e `revisao-pedagogica.md`. Falta a revisão do Gabriel.
| 2026-12-21 | Escolha do Gabriel | Uma questão por item | Questões 2, 6, 9, 12 e 15 escolhidas; coluna Decisão da folha ficou em branco | OK | Status das 5 escolhidas passou a aprovado; as 10 restantes seguem aguardando revisão como reserva |
| 2026-12-21 | Cadastro SISBIA | 5 rascunhos completos, só checklists pendentes | 30, 31, 34 e 35 completos (aba Pendências mostra só os checklists); 33 sem alternativas | OK (atenção) | Item 33: incluir alternativas por outro meio. Mídia de texto não tem campo de descrição acessível |
| 2026-12-22 | Conferência SISBIA pelos slides SAEP_Elaboracao_de_Itens | Regras dos slides e checklists do SISBIA | Checklist das alternativas marcado: 30, 31, 34, 35 com 9/9; 33 com 7/9. Detalhe em aprovacao/conferencia-sisbia-2026-12-22.md | OK (atenção no 33) | Item 33: contexto anuncia a tarefa e prefixo "Fórmula SQL:" nas opções; justificativa da correta fora do modelo dos slides nos 5 |
