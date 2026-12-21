# Aprovação das questões — itens 30, 31, 33, 34 e 35

Arquivo para o Gabriel aprovar as 15 questões e devolver a escolha. O passo a passo está em `docs/fluxo-aprovacao.md`. O texto de cada questão é uma cópia de 2026-12-21 do `item.md` de origem; se os dois divergirem, vale o `item.md`.

## Como devolver

1. Na folha de resposta, preencha a coluna **Decisão** de cada questão com `aprovar`, `ajustar` ou `reprovar` e, se quiser, a coluna **Observação**.
2. Em **Escolha por item**, indique a questão escolhida para o SISBIA no formato `questão N - nível X` (exemplo: `questão 3 - nível difícil`).
3. Salve e faça o commit deste arquivo, ou responda no chat com as mesmas linhas.

## Folha de resposta

| Questão | Item | Nível | Tema | Gabarito | Decisão | Observação |
|---|---|---|---|---|---|---|
| 1 | 30 | fácil | Pilha: operações empilhar, desempilhar e topo | a | | |
| 2 | 30 | médio | Matriz: contagem por linha com laços aninhados | c | | |
| 3 | 30 | difícil | Fila de registros com reinserção no fim | b | | |
| 4 | 31 | fácil | Busca sequencial com parada na primeira ocorrência | c | | |
| 5 | 31 | médio | Uma passagem do método da bolha | c | | |
| 6 | 31 | difícil | Busca binária: sequência de índices do meio | c | | |
| 7 | 33 | fácil | DCL: concessão de privilégios com GRANT | b | | |
| 8 | 33 | médio | DML: UPDATE com duas condições e percentual | b | | |
| 9 | 33 | difícil | DDL: CREATE TABLE com PRIMARY KEY, NOT NULL, UNIQUE, CHECK e REFERENCES | a | | |
| 10 | 34 | fácil | 1FN: atributo multivalorado (telefones) | a | | |
| 11 | 34 | médio | 2FN: dependência parcial em chave composta (projeto × funcionário) | b | | |
| 12 | 34 | difícil | 2FN: chave composta com preço de lista × valor negociado | d | | |
| 13 | 35 | fácil | Parâmetros de conexão do serviço de banco por ambiente | d | | |
| 14 | 35 | médio | Ordem de execução de scripts DDL na implantação | c | | |
| 15 | 35 | difícil | Parametrização de conexões simultâneas do serviço | b | | |

## Escolha por item

- Item 30 (questões 1 a 3): questão ___ - nível ________
- Item 31 (questões 4 a 6): questão ___ - nível ________
- Item 33 (questões 7 a 9): questão ___ - nível ________
- Item 34 (questões 10 a 12): questão ___ - nível ________
- Item 35 (questões 13 a 15): questão ___ - nível ________

## Questões

### Questão 1 — item 30, nível fácil

Arquivo de origem: `itens/item-30/facil/item.md`. Revisões: `itens/item-30/facil/revisao-tecnica.md` e `revisao-pedagogica.md`.

#### Frase de planejamento

Elaborar um item fácil para avaliar C3 (Aplicar lógica de programação na resolução de problemas computacionais) para 2.4 (Codificar sistemas), padrão de desempenho 5 (Utilizando linguagens de programação), por meio do conhecimento 7 (Estrutura de dados).

#### Contexto

Um editor de documentos web registra as ações do usuário em uma estrutura de dados do tipo pilha, chamada historico. O trecho de pseudocódigo a seguir reproduz uma sessão de uso do editor.

#### Referência

Elaborado pelo autor.

#### Suporte

```text
// empilhar(p, x): insere x no topo da pilha p
// desempilhar(p): remove o elemento do topo da pilha p
// topo(p): retorna o elemento do topo da pilha p, sem removê-lo
inicio
   empilhar(historico, "Digitar")
   empilhar(historico, "Apagar")
   empilhar(historico, "Recortar")
   desempilhar(historico)
   empilhar(historico, "Colar")
   desempilhar(historico)
   escreva(topo(historico))
fim
```

Fonte: Elaborado pelo autor.

Descrição acessível: Trecho de pseudocódigo com três linhas de comentário e sete instruções entre inicio e fim. Comentários: empilhar(p, x) insere x no topo da pilha p; desempilhar(p) remove o elemento do topo da pilha p; topo(p) retorna o elemento do topo da pilha p, sem removê-lo. Instruções, na ordem de execução: 1) empilhar(historico, "Digitar"); 2) empilhar(historico, "Apagar"); 3) empilhar(historico, "Recortar"); 4) desempilhar(historico); 5) empilhar(historico, "Colar"); 6) desempilhar(historico); 7) escreva(topo(historico)).

#### Comando

Ao final da execução do trecho, qual valor é exibido?

#### Alternativas

a) Apagar

b) Colar

c) Digitar

d) Recortar

#### Gabarito

a

#### Justificativas

a) Correta. Após as três primeiras instruções, a pilha contém, da base para o topo, "Digitar", "Apagar" e "Recortar". O primeiro desempilhar remove "Recortar"; o empilhar seguinte coloca "Colar" no topo; o segundo desempilhar remove "Colar". O topo passa a ser "Apagar", valor exibido por escreva(topo(historico)). Os estudantes que acertaram este item, provavelmente, são capazes de aplicar lógica de programação na resolução de problemas computacionais, para codificar sistemas, por meio de estrutura de dados.

b) Incorreta. O estudante pode ter escolhido esta alternativa pois associou o topo ao último valor empilhado na sessão, sem executar o segundo desempilhar, que remove "Colar" da pilha.

c) Incorreta. O estudante pode ter escolhido esta alternativa pois confundiu o topo com a base da pilha e indicou "Digitar", primeiro valor empilhado, que permanece no fundo da estrutura.

d) Incorreta. O estudante pode ter escolhido esta alternativa pois tratou a estrutura como fila: cada desempilhar removeria o elemento mais antigo ("Digitar" e depois "Apagar"), e o primeiro elemento restante seria "Recortar".

**Decisão do Gabriel (questão 1):** ________ **Observação:** ________
