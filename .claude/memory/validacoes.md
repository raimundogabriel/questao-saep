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
