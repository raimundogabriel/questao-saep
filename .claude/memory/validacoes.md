# Validações

Uma linha por verificação. Status: `OK`, `Não conforme`, `Pendente`.

| Data | Item | Esperado | Encontrado | Status | Correção sugerida |
|---|---|---|---|---|---|
| 2026-12-21 | Repositório | Estrutura de pastas para itens, modelos e memória | Repositório vazio (sem commits) | OK após este commit | Estrutura criada no commit inicial |
| 2026-12-21 | 30, 31, 33, 34, 35 | Cruzamento válido na matriz ativa | C3×2.4 (7, 8); C4×1.1 (10, 11); C4×2.2 (12) | OK | Nenhuma |
| 2026-12-21 | 34 | Cruzamento sem repetir item já aprovado | Mesmo cruzamento de um item aprovado de outro elaborador | Pendente | Confirmar com o responsável pela tabela ou variar o tema |
| 2026-12-21 | 30, 31, 33, 34, 35 | Dificuldade definida na tabela | Vazia | Pendente | Gabriel define a dificuldade |
| 2026-12-21 | 30, 31, 33, 34, 35 | `metadados.yml` igual à TABELA DE ITENS (versão modificada em 2026-12-21 17:54 UTC) | Capacidade, função, subfunção, conhecimento e elaborador iguais; dificuldade e código SISBIA seguem vazios na tabela | OK | Nenhuma |
| 2026-12-21 | 30, 31, 33, 34, 35 | Descrições de capacidade, subfunção e conhecimento iguais às de `prompt_saep_melhorado.md` | Todas iguais (C3, C4; 1.1, 2.2, 2.4; conhecimentos 7, 8, 10, 11, 12); nível Aplicar confere | OK | Nenhuma |
| 2026-12-21 | 30, 31, 33, 34, 35 | Cada item com `item.md`, `metadados.yml`, duas revisões e `assets/` | Todos presentes; `item.md` ainda é o modelo vazio, sem referência a imagem ou arquivo | OK | Reconferir assets quando os itens forem redigidos |
| 2026-12-21 | 30, 31, 33, 34, 35 | Arquivos citados nos READMEs e metadados existem | `docs/regras-elaboracao.md`, `.claude/memory/*` e `itens/item-NN/` existem; `agentes/revisor-tecnico.md` e `agentes/revisor-pedagogico.md` citados em `agentes/README.md` não existem | Pendente | Colar os prompts dos revisores (já na pendência aberta) |
| 2026-12-21 | `_modelo` | Modelo de metadados no mesmo formato dos itens preenchidos | Modelo sem `capacidade_descricao` e `subfuncao_descricao`, e `conhecimentos` como lista de números | Corrigido | Modelo alinhado ao formato dos itens neste commit |
| 2026-12-21 | Fontes | Toda fonte citada no prompt registrada em `docs/fontes.md` | `docs/fontes.md` listava 4 ausentes; o prompt cita 9 arquivos que não estão em nenhuma das duas contas do Drive | Corrigido | Lista completa de ausentes em `docs/fontes.md` |
| 2026-12-21 | 34 | Cruzamento sem repetir item já aprovado | Os 5 itens do Gabriel repetem cruzamentos da primeira rodada da tabela (30=7, 31=8 e 36, 33=10, 34=11, 35=12), o que sugere uma segunda rodada intencional | Pendente | Confirmar com o responsável pela tabela; se for segunda rodada, variar tema e contexto em relação ao item da primeira |
| 2026-12-21 | 30, 31, 33, 34, 35 | Cruzamentos e conhecimentos iguais aos da matriz SAEP 2021 (arquivo enviado pelo Gabriel em 2026-12-21, abas Visualização, Detalhamento e Relacionamento) | C3×2.4 → 7, 8; C4×1.1 → 9, 10, 11; C4×2.2 → 12; nomes dos conhecimentos iguais; C3 e C4 com nível Aplicar | OK | Nenhuma |
| 2026-12-21 | 30, 31, 33, 34, 35 | Resumo do prompt igual à matriz | Prompt bate com a matriz em capacidades, níveis (C6 e C8 Analisar, C7 Criar), cruzamentos e catálogo | OK | Nenhuma |
