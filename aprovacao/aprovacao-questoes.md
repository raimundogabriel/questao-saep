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

### Questão 2 — item 30, nível médio

Arquivo de origem: `itens/item-30/medio/item.md`. Revisões: `itens/item-30/medio/revisao-tecnica.md` e `revisao-pedagogica.md`.

#### Frase de planejamento

Elaborar um item médio para avaliar C3 (Aplicar lógica de programação na resolução de problemas computacionais) para 2.4 (Codificar sistemas), padrão de desempenho 5 (Utilizando linguagens de programação), por meio do conhecimento 7 (Estrutura de dados).

#### Contexto

Um sistema de reserva de salas de reunião guarda a ocupação do dia em uma matriz chamada reserva, com 3 linhas e 3 colunas. Cada linha representa uma sala e cada coluna representa um horário, ambos numerados de 1 a 3. O valor 1 indica horário reservado e o valor 0 indica horário livre. Ao final do dia, o sistema executa o trecho de pseudocódigo apresentado a seguir.

#### Referência

Elaborado pelo autor.

#### Suporte

Matriz reserva (linha = sala; coluna = horário):

| | Horário 1 | Horário 2 | Horário 3 |
|---|---|---|---|
| Sala 1 | 1 | 1 | 0 |
| Sala 2 | 0 | 0 | 0 |
| Sala 3 | 1 | 0 | 1 |

```text
para i de 1 ate 3 faca
   livres <- 0
   para j de 1 ate 3 faca
      se reserva[i, j] = 0 entao
         livres <- livres + 1
      fimse
   fimpara
   escreva(livres, " ")
fimpara
```

Fonte: Elaborado pelo autor.

Descrição acessível: Tabela que representa a matriz reserva, com 3 linhas (Sala 1, Sala 2 e Sala 3) e 3 colunas (Horário 1, Horário 2 e Horário 3). Sala 1: Horário 1 vale 1, Horário 2 vale 1, Horário 3 vale 0. Sala 2: Horário 1 vale 0, Horário 2 vale 0, Horário 3 vale 0. Sala 3: Horário 1 vale 1, Horário 2 vale 0, Horário 3 vale 1. Abaixo, trecho de pseudocódigo: para i de 1 até 3, atribui 0 à variável livres; dentro dele, para j de 1 até 3, se reserva[i, j] for igual a 0, livres recebe livres mais 1; ao terminar o laço de j, escreve o valor de livres seguido de um espaço; e repete para o próximo i.

#### Comando

Qual sequência de valores é exibida ao final da execução do trecho?

#### Alternativas

a) 2 0 2

b) 1 4 5

c) 1 3 1

d) 1 2 2

#### Gabarito

c

#### Justificativas

a) Incorreta. O estudante pode ter escolhido esta alternativa pois contou os horários reservados (valor 1) de cada sala, invertendo a condição reserva[i, j] = 0 do trecho.

b) Incorreta. O estudante pode ter escolhido esta alternativa pois executou a contagem sem zerar livres a cada nova sala, acumulando os valores das linhas anteriores (1, depois 1 + 3 = 4, depois 4 + 1 = 5).

c) Correta. O laço externo percorre as linhas (salas) e zera livres no início de cada uma; o laço interno percorre as colunas (horários) e soma 1 para cada valor 0. Sala 1 tem um horário livre (Horário 3), Sala 2 tem três (Horários 1, 2 e 3) e Sala 3 tem um (Horário 2), o que gera a saída 1 3 1. Os estudantes que acertaram este item, provavelmente, são capazes de aplicar lógica de programação na resolução de problemas computacionais, para codificar sistemas, por meio de estrutura de dados.

d) Incorreta. O estudante pode ter escolhido esta alternativa pois percorreu a matriz por colunas, tratando o índice i como coluna e j como linha, e contou os horários livres de cada horário (1, 2 e 2) em vez de cada sala.

**Decisão do Gabriel (questão 2):** ________ **Observação:** ________

### Questão 3 — item 30, nível difícil

Arquivo de origem: `itens/item-30/dificil/item.md`. Revisões: `itens/item-30/dificil/revisao-tecnica.md` e `revisao-pedagogica.md`.

#### Frase de planejamento

Elaborar um item difícil para avaliar C3 (Aplicar lógica de programação na resolução de problemas computacionais) para 2.4 (Codificar sistemas), padrão de desempenho 5 (Utilizando linguagens de programação), por meio do conhecimento 7 (Estrutura de dados).

#### Contexto

Um servidor de relatórios atende requisições guardadas em uma fila. Cada requisição é um registro com os campos codigo e tempo, que indica as unidades de tempo de processamento que ainda faltam. No início do expediente, a fila contém, do início para o fim, as requisições (R1, 8), (R2, 4), (R3, 6) e (R4, 2). O servidor processa a fila com o trecho de pseudocódigo apresentado a seguir.

#### Referência

Elaborado pelo autor.

#### Suporte

```text
// desenfileirar(f): remove e retorna o registro do início da fila f
// enfileirar(f, r): insere o registro r no fim da fila f
// vazia(f): retorna verdadeiro se a fila f não tem registros
enquanto nao vazia(fila) faca
   r <- desenfileirar(fila)
   se r.tempo > 5 entao
      r.tempo <- r.tempo - 5
      enfileirar(fila, r)
   senao
      escreva(r.codigo, " ")
   fimse
fimenquanto
```

Fonte: Elaborado pelo autor.

Descrição acessível: Trecho de pseudocódigo com três linhas de comentário e um laço. Comentários: desenfileirar(f) remove e retorna o registro do início da fila f; enfileirar(f, r) insere o registro r no fim da fila f; vazia(f) retorna verdadeiro se a fila f não tem registros. Laço: enquanto a fila não estiver vazia, r recebe o registro retirado do início da fila; se r.tempo for maior que 5, r.tempo recebe r.tempo menos 5 e r é inserido no fim da fila; senão, escreve r.codigo seguido de um espaço.

#### Comando

Em que ordem os códigos das requisições são exibidos?

#### Alternativas

a) R1 R2 R3 R4

b) R2 R4 R1 R3

c) R2 R4 R3 R1

d) R4 R2 R3 R1

#### Gabarito

b

#### Justificativas

a) Incorreta. O estudante pode ter escolhido esta alternativa pois considerou que a requisição com tempo maior que 5 volta ao início da fila e é processada até terminar, antes da seguinte, mantendo a ordem original de chegada.

b) Correta. Teste de mesa: R1 (8) passa a 3 e vai para o fim; R2 (4) é exibida; R3 (6) passa a 1 e vai para o fim; R4 (2) é exibida; a fila fica com (R1, 3) e (R3, 1); R1 é exibida e, depois, R3. A saída é R2 R4 R1 R3. Os estudantes que acertaram este item, provavelmente, são capazes de aplicar lógica de programação na resolução de problemas computacionais, para codificar sistemas, por meio de estrutura de dados.

c) Incorreta. O estudante pode ter escolhido esta alternativa pois executou corretamente a primeira passagem, mas reordenou as requisições reinseridas pelo tempo restante (R3 com 1, antes de R1 com 3), como se a fila fosse de prioridade, e não respeitou a ordem de inserção no fim.

d) Incorreta. O estudante pode ter escolhido esta alternativa pois ordenou as requisições pelo tempo inicial, da menor para a maior (2, 4, 6 e 8), sem executar a lógica de retirada e reinserção da fila.

**Decisão do Gabriel (questão 3):** ________ **Observação:** ________

### Questão 4 — item 31, nível fácil

Arquivo de origem: `itens/item-31/facil/item.md`. Revisões: `itens/item-31/facil/revisao-tecnica.md` e `revisao-pedagogica.md`.

#### Frase de planejamento

Elaborar um item fácil para avaliar C3 (Aplicar lógica de programação na resolução de problemas computacionais) para 2.4 (Codificar sistemas), padrão de desempenho 5 (Utilizando linguagens de programação), por meio do conhecimento 8 (Algoritmos de busca e ordenação).

#### Contexto

O sistema de caixa de uma loja guarda, em um vetor chamado codigos, os códigos dos produtos lidos em uma venda, na ordem de leitura. Para localizar um produto na venda, o sistema executa o trecho de pseudocódigo apresentado a seguir.

#### Referência

Elaborado pelo autor.

#### Suporte

Vetor codigos:

| Índice | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| Valor | 305 | 112 | 478 | 112 | 590 |

```text
alvo <- 112
i <- 1
achou <- falso
enquanto (i <= 5) e (nao achou) faca
   se codigos[i] = alvo entao
      achou <- verdadeiro
   senao
      i <- i + 1
   fimse
fimenquanto
escreva(i)
```

Fonte: Elaborado pelo autor.

Descrição acessível: Tabela do vetor codigos com 5 posições. Índice 1, valor 305; índice 2, valor 112; índice 3, valor 478; índice 4, valor 112; índice 5, valor 590. Abaixo, trecho de pseudocódigo: alvo recebe 112; i recebe 1; achou recebe falso; enquanto i for menor ou igual a 5 e achou for falso, se codigos[i] for igual a alvo, achou recebe verdadeiro, senão i recebe i mais 1; ao final do laço, escreve o valor de i.

#### Comando

Qual valor é exibido ao final da execução do trecho?

#### Alternativas

a) 4

b) 3

c) 2

d) 1

#### Gabarito

c

#### Justificativas

a) Incorreta. O estudante pode ter escolhido esta alternativa pois considerou que a busca percorre o vetor inteiro e guarda a última ocorrência do valor 112, sem perceber que a condição (nao achou) encerra o laço na primeira ocorrência.

b) Incorreta. O estudante pode ter escolhido esta alternativa pois considerou que i é incrementado também na repetição em que o valor é encontrado, sem notar que o incremento fica no senao.

c) Correta. Na primeira repetição, codigos[1] vale 305, diferente de 112, e i passa a 2. Na segunda, codigos[2] vale 112, achou recebe verdadeiro e i não é incrementado. O laço termina e o valor exibido é 2. Os estudantes que acertaram este item, provavelmente, são capazes de aplicar lógica de programação na resolução de problemas computacionais, para codificar sistemas, por meio de algoritmos de busca e ordenação.

d) Incorreta. O estudante pode ter escolhido esta alternativa pois tratou i como um contador de comparações sem sucesso (apenas a do valor 305) e não como a posição em que o alvo foi encontrado, que o trecho mantém em i ao encerrar o laço.

**Decisão do Gabriel (questão 4):** ________ **Observação:** ________

### Questão 5 — item 31, nível médio

Arquivo de origem: `itens/item-31/medio/item.md`. Revisões: `itens/item-31/medio/revisao-tecnica.md` e `revisao-pedagogica.md`.

#### Frase de planejamento

Elaborar um item médio para avaliar C3 (Aplicar lógica de programação na resolução de problemas computacionais) para 2.4 (Codificar sistemas), padrão de desempenho 5 (Utilizando linguagens de programação), por meio do conhecimento 8 (Algoritmos de busca e ordenação).

#### Contexto

Um sistema de logística organiza os prazos de entrega, em dias, das encomendas de uma rota. Os prazos ficam em um vetor chamado prazos, com índices de 1 a 5. Durante a organização, o sistema executa uma vez o trecho de pseudocódigo apresentado a seguir.

#### Referência

Elaborado pelo autor.

#### Suporte

Vetor prazos antes da execução:

| Índice | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| Valor | 7 | 4 | 9 | 2 | 6 |

```text
para j de 1 ate 4 faca
   se prazos[j] > prazos[j + 1] entao
      aux <- prazos[j]
      prazos[j] <- prazos[j + 1]
      prazos[j + 1] <- aux
   fimse
fimpara
```

Fonte: Elaborado pelo autor.

Descrição acessível: Tabela do vetor prazos antes da execução, com 5 posições. Índice 1, valor 7; índice 2, valor 4; índice 3, valor 9; índice 4, valor 2; índice 5, valor 6. Abaixo, trecho de pseudocódigo: para j de 1 até 4, se prazos[j] for maior que prazos[j + 1], os dois valores trocam de posição, usando a variável aux.

#### Comando

Após a execução do trecho, qual é o conteúdo do vetor prazos, do índice 1 ao 5?

#### Alternativas

a) 2, 4, 6, 7, 9

b) 2, 4, 9, 7, 6

c) 4, 7, 2, 6, 9

d) 7, 9, 4, 6, 2

#### Gabarito

c

#### Justificativas

a) Incorreta. O estudante pode ter escolhido esta alternativa pois considerou que uma única passagem pelo vetor deixa todos os valores em ordem crescente, sem executar as comparações do trecho.

b) Incorreta. O estudante pode ter escolhido esta alternativa pois aplicou o procedimento de ordenação por seleção, trocando o menor valor (2) com o da primeira posição (7), em vez de comparar e trocar elementos vizinhos.

c) Correta. Teste de mesa: j = 1 compara 7 e 4 e troca (4, 7, 9, 2, 6); j = 2 compara 7 e 9 e não troca; j = 3 compara 9 e 2 e troca (4, 7, 2, 9, 6); j = 4 compara 9 e 6 e troca (4, 7, 2, 6, 9). O maior valor chega à última posição. Os estudantes que acertaram este item, provavelmente, são capazes de aplicar lógica de programação na resolução de problemas computacionais, para codificar sistemas, por meio de algoritmos de busca e ordenação.

d) Incorreta. O estudante pode ter escolhido esta alternativa pois inverteu o sentido da comparação, trocando os vizinhos quando prazos[j] é menor que prazos[j + 1], o que leva o menor valor para a última posição.

**Decisão do Gabriel (questão 5):** ________ **Observação:** ________

### Questão 6 — item 31, nível difícil

Arquivo de origem: `itens/item-31/dificil/item.md`. Revisões: `itens/item-31/dificil/revisao-tecnica.md` e `revisao-pedagogica.md`.

#### Frase de planejamento

Elaborar um item difícil para avaliar C3 (Aplicar lógica de programação na resolução de problemas computacionais) para 2.4 (Codificar sistemas), padrão de desempenho 5 (Utilizando linguagens de programação), por meio do conhecimento 8 (Algoritmos de busca e ordenação).

#### Contexto

Um sistema de controle fiscal guarda os números das notas emitidas no mês em ordem crescente, em um vetor chamado notas, com índices de 1 a 9. Para localizar a nota 140, o sistema executa o trecho de pseudocódigo apresentado a seguir, em que div representa a divisão inteira, que descarta a parte fracionária do resultado.

#### Referência

Elaborado pelo autor.

#### Suporte

Vetor notas:

| Índice | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|
| Valor | 104 | 109 | 113 | 118 | 122 | 127 | 131 | 140 | 146 |

```text
alvo <- 140
ini <- 1
fim <- 9
achou <- falso
enquanto (ini <= fim) e (nao achou) faca
   meio <- (ini + fim) div 2
   escreva(meio, " ")
   se notas[meio] = alvo entao
      achou <- verdadeiro
   senao
      se notas[meio] < alvo entao
         ini <- meio + 1
      senao
         fim <- meio - 1
      fimse
   fimse
fimenquanto
```

Fonte: Elaborado pelo autor.

Descrição acessível: Tabela do vetor notas com 9 posições. Índice 1, valor 104; índice 2, valor 109; índice 3, valor 113; índice 4, valor 118; índice 5, valor 122; índice 6, valor 127; índice 7, valor 131; índice 8, valor 140; índice 9, valor 146. Abaixo, trecho de pseudocódigo: alvo recebe 140; ini recebe 1; fim recebe 9; achou recebe falso; enquanto ini for menor ou igual a fim e achou for falso, meio recebe a divisão inteira de ini mais fim por 2 e o valor de meio é escrito seguido de um espaço; se notas[meio] for igual a alvo, achou recebe verdadeiro; senão, se notas[meio] for menor que alvo, ini recebe meio mais 1; caso contrário, fim recebe meio menos 1.

#### Comando

Qual sequência de valores de meio é exibida durante a busca?

#### Alternativas

a) 5 2 1

b) 5 6 7 8

c) 5 7 8

d) 5 8

#### Gabarito

c

#### Justificativas

a) Incorreta. O estudante pode ter escolhido esta alternativa pois inverteu a decisão do trecho e descartou a metade direita quando notas[meio] é menor que o alvo (fim recebe meio menos 1), seguindo para os índices 2 e 1, onde a nota 140 não está.

b) Incorreta. O estudante pode ter escolhido esta alternativa pois, depois da primeira comparação no índice 5, passou a examinar as posições seguintes uma a uma, como em uma busca sequencial, em vez de recalcular o meio da nova faixa.

c) Correta. Teste de mesa: ini = 1 e fim = 9 geram meio = 5 (122, menor que 140), e ini passa a 6; ini = 6 e fim = 9 geram meio = 7 (131, menor que 140), e ini passa a 8; ini = 8 e fim = 9 geram meio = 8 (140), e a busca termina. A saída é 5 7 8. Os estudantes que acertaram este item, provavelmente, são capazes de aplicar lógica de programação na resolução de problemas computacionais, para codificar sistemas, por meio de algoritmos de busca e ordenação.

d) Incorreta. O estudante pode ter escolhido esta alternativa pois arredondou para cima o resultado de (6 + 9) / 2 = 7,5, obtendo 8, sem aplicar a divisão inteira definida no contexto.

**Decisão do Gabriel (questão 6):** ________ **Observação:** ________

### Questão 7 — item 33, nível fácil

Arquivo de origem: `itens/item-33/facil/item.md`. Revisões: `itens/item-33/facil/revisao-tecnica.md` e `revisao-pedagogica.md`.

#### Frase de planejamento

Elaborar um item fácil para avaliar C4 (Utilizar técnicas de modelagem e linguagem na manipulação de banco de dados) para 1.1 (Realizar interação com banco de dados), padrão de desempenho 5 (Utilizando linguagem de definição e manipulação de dados de acordo com as especificações técnicas), por meio do conhecimento 10 (Linguagens DDL, DML e DCL).

#### Contexto

Uma empresa contratou um analista que vai acessar o banco de dados com o usuário analista. A política de segurança da empresa define que esse usuário pode consultar e incluir registros na tabela VENDA, mas não pode alterar nem excluir registros dessa tabela. O banco de dados segue o padrão ANSI da linguagem SQL.

#### Referência

Elaborado pelo autor.

#### Suporte

(Sem suporte.)

#### Comando

Qual comando concede ao usuário analista as permissões definidas na política de segurança?

#### Alternativas

a) GRANT ALL PRIVILEGES ON VENDA TO analista

b) GRANT SELECT, INSERT ON VENDA TO analista

c) GRANT SELECT, UPDATE ON VENDA TO analista

d) REVOKE SELECT, INSERT ON VENDA FROM analista

#### Gabarito

b

#### Justificativas

a) Incorreta. O estudante pode ter escolhido esta alternativa pois considerou que o analista precisa de acesso completo à tabela para trabalhar, concedendo também os privilégios de alterar e excluir, que a política proíbe.

b) Correta. Na linguagem de controle de dados (DCL), GRANT concede privilégios. SELECT permite consultar e INSERT permite incluir registros, que são exatamente as duas operações permitidas pela política; UPDATE e DELETE ficam sem concessão. Os estudantes que acertaram este item, provavelmente, são capazes de utilizar técnicas de modelagem e linguagem na manipulação de banco de dados, para realizar interação com banco de dados, por meio de linguagens DDL, DML e DCL.

c) Incorreta. O estudante pode ter escolhido esta alternativa pois associou incluir registros ao privilégio UPDATE, que permite alterar registros existentes, e não ao privilégio INSERT.

d) Incorreta. O estudante pode ter escolhido esta alternativa pois confundiu os comandos da DCL e usou REVOKE, que retira privilégios, em vez de GRANT, que os concede.

**Decisão do Gabriel (questão 7):** ________ **Observação:** ________

### Questão 8 — item 33, nível médio

Arquivo de origem: `itens/item-33/medio/item.md`. Revisões: `itens/item-33/medio/revisao-tecnica.md` e `revisao-pedagogica.md`.

#### Frase de planejamento

Elaborar um item médio para avaliar C4 (Utilizar técnicas de modelagem e linguagem na manipulação de banco de dados) para 1.1 (Realizar interação com banco de dados), padrão de desempenho 5 (Utilizando linguagem de definição e manipulação de dados de acordo com as especificações técnicas), por meio do conhecimento 10 (Linguagens DDL, DML e DCL).

#### Contexto

A gerência de uma empresa de serviços de tecnologia definiu um reajuste de 10% no preço dos serviços da categoria Treinamento que custam menos de R$ 200,00. Os demais serviços mantêm o preço atual. Os serviços estão registrados na tabela SERVICO, apresentada a seguir, em um banco de dados que segue o padrão ANSI da linguagem SQL.

#### Referência

Elaborado pelo autor.

#### Suporte

Tabela SERVICO (PK = chave primária):

| cod_servico (PK) | descricao | categoria | preco |
|---|---|---|---|
| 1 | Treinamento básico | Treinamento | 180.00 |
| 2 | Treinamento avançado | Treinamento | 350.00 |
| 3 | Consultoria de requisitos | Consultoria | 150.00 |
| 4 | Consultoria de dados | Consultoria | 420.00 |

Fonte: Elaborado pelo autor.

Descrição acessível: Tabela SERVICO com quatro colunas (cod_servico, chave primária; descricao; categoria; preco) e quatro registros. Registro 1: cod_servico 1, descricao Treinamento básico, categoria Treinamento, preco 180.00. Registro 2: cod_servico 2, descricao Treinamento avançado, categoria Treinamento, preco 350.00. Registro 3: cod_servico 3, descricao Consultoria de requisitos, categoria Consultoria, preco 150.00. Registro 4: cod_servico 4, descricao Consultoria de dados, categoria Consultoria, preco 420.00.

#### Comando

Qual comando aplica o reajuste definido pela gerência?

#### Alternativas

a) UPDATE SERVICO SET preco = preco * 0.10 WHERE categoria = 'Treinamento' AND preco < 200

b) UPDATE SERVICO SET preco = preco * 1.10 WHERE categoria = 'Treinamento' AND preco < 200

c) UPDATE SERVICO SET preco = preco * 1.10 WHERE categoria = 'Treinamento' OR preco < 200

d) UPDATE SERVICO SET preco = preco + 10 WHERE categoria = 'Treinamento' AND preco < 200

#### Gabarito

b

#### Justificativas

a) Incorreta. O estudante pode ter escolhido esta alternativa pois multiplicou o preço por 0.10, que corresponde a 10% do valor, e não ao valor acrescido de 10%. O serviço 1 passaria de 180.00 para 18.00.

b) Correta. O reajuste de 10% corresponde a multiplicar o preço por 1.10, e as duas condições da gerência precisam valer ao mesmo tempo, o que exige o operador AND. Apenas o serviço 1 (Treinamento, 180.00) atende às duas condições e passa a 198.00. Os estudantes que acertaram este item, provavelmente, são capazes de utilizar técnicas de modelagem e linguagem na manipulação de banco de dados, para realizar interação com banco de dados, por meio de linguagens DDL, DML e DCL.

c) Incorreta. O estudante pode ter escolhido esta alternativa pois usou o operador OR para juntar as condições, o que reajusta também o serviço 2 (Treinamento de 350.00) e o serviço 3 (Consultoria de 150.00), que a gerência não incluiu.

d) Incorreta. O estudante pode ter escolhido esta alternativa pois interpretou o reajuste de 10% como um acréscimo de 10 unidades no preço. O serviço 1 passaria de 180.00 para 190.00, e não para 198.00.

**Decisão do Gabriel (questão 8):** ________ **Observação:** ________

### Questão 9 — item 33, nível difícil

Arquivo de origem: `itens/item-33/dificil/item.md`. Revisões: `itens/item-33/dificil/revisao-tecnica.md` e `revisao-pedagogica.md`.

#### Frase de planejamento

Elaborar um item difícil para avaliar C4 (Utilizar técnicas de modelagem e linguagem na manipulação de banco de dados) para 1.1 (Realizar interação com banco de dados), padrão de desempenho 5 (Utilizando linguagem de definição e manipulação de dados de acordo com as especificações técnicas), por meio do conhecimento 10 (Linguagens DDL, DML e DCL).

#### Contexto

Uma equipe vai criar a tabela FUNCIONARIO no banco de dados de um sistema de recursos humanos, que segue o padrão ANSI da linguagem SQL. A tabela DEPARTAMENTO, com chave primária cod_depto, já existe. As regras de negócio são as seguintes: a matrícula identifica cada funcionário; o CPF é obrigatório e não pode se repetir; o salário deve ser maior que zero; vários funcionários podem pertencer ao mesmo departamento; um funcionário recém-contratado pode ficar sem departamento até ser lotado, mas o departamento informado precisa existir na tabela DEPARTAMENTO.

#### Referência

Elaborado pelo autor.

#### Suporte

(Sem suporte.)

#### Comando

Qual comando cria a tabela FUNCIONARIO de acordo com essas regras de negócio?

#### Alternativas

a) CREATE TABLE FUNCIONARIO (matricula INTEGER PRIMARY KEY, cpf CHAR(11) NOT NULL UNIQUE, salario DECIMAL(10,2) CHECK (salario > 0), cod_depto INTEGER REFERENCES DEPARTAMENTO (cod_depto))

b) CREATE TABLE FUNCIONARIO (matricula INTEGER PRIMARY KEY, cpf CHAR(11) NOT NULL UNIQUE, salario DECIMAL(10,2) CHECK (salario >= 0), cod_depto INTEGER REFERENCES DEPARTAMENTO (cod_depto))

c) CREATE TABLE FUNCIONARIO (matricula INTEGER PRIMARY KEY, cpf CHAR(11) NOT NULL, salario DECIMAL(10,2) CHECK (salario > 0), cod_depto INTEGER UNIQUE REFERENCES DEPARTAMENTO (cod_depto))

d) CREATE TABLE FUNCIONARIO (matricula INTEGER PRIMARY KEY, cpf CHAR(11) UNIQUE, salario DECIMAL(10,2) CHECK (salario > 0), cod_depto INTEGER NOT NULL REFERENCES DEPARTAMENTO (cod_depto))

#### Gabarito

a

#### Justificativas

a) Correta. PRIMARY KEY em matricula identifica cada funcionário; NOT NULL UNIQUE em cpf torna o CPF obrigatório e sem repetição; CHECK (salario > 0) recusa salário zero ou negativo; cod_depto aceita valor nulo, o que permite o funcionário sem lotação, e REFERENCES DEPARTAMENTO (cod_depto) garante que o departamento informado exista, sem impedir que vários funcionários tenham o mesmo departamento. Os estudantes que acertaram este item, provavelmente, são capazes de utilizar técnicas de modelagem e linguagem na manipulação de banco de dados, para realizar interação com banco de dados, por meio de linguagens DDL, DML e DCL.

b) Incorreta. O estudante pode ter escolhido esta alternativa pois atendeu às regras de CPF e de departamento, mas escreveu a restrição do salário com >=, o que aceita salário igual a zero, contrariando a regra de salário maior que zero.

c) Incorreta. O estudante pode ter escolhido esta alternativa pois aplicou UNIQUE na coluna errada: em cod_depto, a restrição impede que dois funcionários pertençam ao mesmo departamento, e cpf, sem UNIQUE, passa a aceitar valores repetidos.

d) Incorreta. O estudante pode ter escolhido esta alternativa pois aplicou NOT NULL na coluna errada: cpf passa a aceitar valor nulo, contrariando a obrigatoriedade do CPF, e cod_depto passa a exigir departamento, impedindo o cadastro do funcionário ainda não lotado.

**Decisão do Gabriel (questão 9):** ________ **Observação:** ________

### Questão 10 — item 34, nível fácil

Arquivo de origem: `itens/item-34/facil/item.md`. Revisões: `itens/item-34/facil/revisao-tecnica.md` e `revisao-pedagogica.md`.

#### Frase de planejamento

Elaborar um item fácil para avaliar C4 (Utilizar técnicas de modelagem e linguagem na manipulação de banco de dados) para 1.1 (Realizar interação com banco de dados), padrão de desempenho 3 (Seguindo procedimentos de normalização e padronização de dados), por meio do conhecimento 11 (Normalização de dados).

#### Contexto

Uma empresa de manutenção de sistemas registra os clientes na tabela CLIENTE, apresentada a seguir. Pela regra de negócio, um cliente pode ter vários telefones de contato. Nas alternativas, PK indica atributo da chave primária e FK indica chave estrangeira; dois atributos marcados com PK na mesma tabela formam uma chave primária composta.

#### Referência

Elaborado pelo autor.

#### Suporte

Tabela CLIENTE (PK = chave primária):

| cod_cliente (PK) | nome | telefones |
|---|---|---|
| 101 | Padaria Central | (21) 3333-1010, (21) 98888-2020 |
| 102 | Farmácia Bem-Estar | (21) 3444-5050 |
| 103 | Livraria Nova Página | (21) 3555-7070, (21) 97777-8080 |

Fonte: Elaborado pelo autor.

Descrição acessível: Tabela CLIENTE com três colunas (cod_cliente, chave primária; nome; telefones) e três registros. Registro 1: cod_cliente 101, nome Padaria Central, telefones (21) 3333-1010 e (21) 98888-2020, guardados juntos na mesma célula e separados por vírgula. Registro 2: cod_cliente 102, nome Farmácia Bem-Estar, telefones (21) 3444-5050. Registro 3: cod_cliente 103, nome Livraria Nova Página, telefones (21) 3555-7070 e (21) 97777-8080, guardados juntos na mesma célula e separados por vírgula.

#### Comando

Qual organização de tabelas, com chaves primárias (PK) e estrangeiras (FK), coloca essa estrutura na Primeira Forma Normal (1FN)?

#### Alternativas

a) CLIENTE(cod_cliente PK, nome); TELEFONE(cod_cliente PK FK, telefone PK)

b) CLIENTE(cod_cliente PK, nome); TELEFONE(cod_cliente PK FK, telefones)

c) CLIENTE(cod_cliente PK, nome, cod_telefone FK); TELEFONE(cod_telefone PK, telefone)

d) CLIENTE(cod_cliente PK, nome, telefones); TELEFONE(cod_cliente PK FK, telefone PK)

#### Gabarito

a

#### Justificativas

a) Correta. A coluna telefones guarda vários valores na mesma célula, o que viola a 1FN, que exige valores atômicos. A solução leva cada telefone para uma linha da tabela TELEFONE, com chave primária composta por cod_cliente e telefone, e cod_cliente como chave estrangeira para CLIENTE. Assim, um cliente pode ter quantos telefones precisar, cada um em um registro próprio. Os estudantes que acertaram este item, provavelmente, são capazes de utilizar técnicas de modelagem e linguagem na manipulação de banco de dados, para realizar interação com banco de dados, por meio de normalização de dados.

b) Incorreta. O estudante pode ter escolhido esta alternativa pois separou os telefones em outra tabela, mas manteve a coluna telefones com a lista de números do cliente em um único registro, o que preserva o valor multivalorado que viola a 1FN.

c) Incorreta. O estudante pode ter escolhido esta alternativa pois criou a tabela TELEFONE, mas colocou a chave estrangeira em CLIENTE. Com cod_telefone FK em CLIENTE, cada cliente fica ligado a um único telefone, o que contraria a regra de negócio.

d) Incorreta. O estudante pode ter escolhido esta alternativa pois criou corretamente a tabela TELEFONE, mas manteve a coluna telefones em CLIENTE, conservando o valor multivalorado e duplicando os dados de contato.

**Decisão do Gabriel (questão 10):** ________ **Observação:** ________

### Questão 11 — item 34, nível médio

Arquivo de origem: `itens/item-34/medio/item.md`. Revisões: `itens/item-34/medio/revisao-tecnica.md` e `revisao-pedagogica.md`.

#### Frase de planejamento

Elaborar um item médio para avaliar C4 (Utilizar técnicas de modelagem e linguagem na manipulação de banco de dados) para 1.1 (Realizar interação com banco de dados), padrão de desempenho 3 (Seguindo procedimentos de normalização e padronização de dados), por meio do conhecimento 11 (Normalização de dados).

#### Contexto

O setor de projetos de uma empresa de software registra a alocação de funcionários na tabela ALOCACAO, apresentada a seguir, que já está na Primeira Forma Normal (1FN). Pela regra de negócio, cada projeto tem um nome, e um funcionário pode atuar em vários projetos, com carga horária semanal definida para cada projeto em que atua. Nas alternativas, PK indica atributo da chave primária e FK indica chave estrangeira; dois atributos marcados com PK na mesma tabela formam uma chave primária composta.

#### Referência

Elaborado pelo autor.

#### Suporte

Tabela ALOCACAO (chave primária composta por cod_projeto e matricula):

| cod_projeto (PK) | matricula (PK) | nome_projeto | horas_semanais |
|---|---|---|---|
| P01 | 2301 | Portal do Cliente | 20 |
| P01 | 2305 | Portal do Cliente | 10 |
| P02 | 2301 | Aplicativo de Vendas | 15 |
| P03 | 2308 | Painel Financeiro | 30 |

Fonte: Elaborado pelo autor.

Descrição acessível: Tabela ALOCACAO com quatro colunas (cod_projeto e matricula, que juntas formam a chave primária; nome_projeto; horas_semanais) e quatro registros. Registro 1: cod_projeto P01, matricula 2301, nome_projeto Portal do Cliente, horas_semanais 20. Registro 2: cod_projeto P01, matricula 2305, nome_projeto Portal do Cliente, horas_semanais 10. Registro 3: cod_projeto P02, matricula 2301, nome_projeto Aplicativo de Vendas, horas_semanais 15. Registro 4: cod_projeto P03, matricula 2308, nome_projeto Painel Financeiro, horas_semanais 30.

#### Comando

Qual organização de tabelas, com chaves primárias (PK) e estrangeiras (FK), coloca essa estrutura na Segunda Forma Normal (2FN)?

#### Alternativas

a) PROJETO(cod_projeto PK, nome_projeto); ALOCACAO(cod_projeto FK, matricula PK, horas_semanais)

b) PROJETO(cod_projeto PK, nome_projeto); ALOCACAO(cod_projeto PK FK, matricula PK, horas_semanais)

c) PROJETO(cod_projeto PK, nome_projeto); ALOCACAO(cod_projeto PK FK, matricula PK, nome_projeto, horas_semanais)

d) PROJETO(cod_projeto PK, nome_projeto, horas_semanais); ALOCACAO(cod_projeto PK FK, matricula PK)

#### Gabarito

b

#### Justificativas

a) Incorreta. O estudante pode ter escolhido esta alternativa pois retirou nome_projeto corretamente, mas deixou só matricula como chave primária de ALOCACAO, o que impede um funcionário em vários projetos, como a matrícula 2301, alocada em P01 e P02.

b) Correta. A chave primária é composta por cod_projeto e matricula. O atributo nome_projeto depende só de cod_projeto (dependência parcial), o que viola a 2FN, e por isso vai para a tabela PROJETO. O atributo horas_semanais depende do par projeto e funcionário (P01 tem 20 horas para 2301 e 10 horas para 2305) e permanece em ALOCACAO, com cod_projeto como chave estrangeira. Os estudantes que acertaram este item, provavelmente, são capazes de utilizar técnicas de modelagem e linguagem na manipulação de banco de dados, para realizar interação com banco de dados, por meio de normalização de dados.

c) Incorreta. O estudante pode ter escolhido esta alternativa pois criou a tabela PROJETO, mas manteve nome_projeto também em ALOCACAO, conservando a dependência parcial da chave composta e a repetição do nome do projeto.

d) Incorreta. O estudante pode ter escolhido esta alternativa pois levou horas_semanais para PROJETO, como se a carga horária dependesse só do projeto, embora o mesmo projeto P01 tenha cargas diferentes para cada funcionário.

**Decisão do Gabriel (questão 11):** ________ **Observação:** ________

### Questão 12 — item 34, nível difícil

Arquivo de origem: `itens/item-34/dificil/item.md`. Revisões: `itens/item-34/dificil/revisao-tecnica.md` e `revisao-pedagogica.md`.

#### Frase de planejamento

Elaborar um item difícil para avaliar C4 (Utilizar técnicas de modelagem e linguagem na manipulação de banco de dados) para 1.1 (Realizar interação com banco de dados), padrão de desempenho 3 (Seguindo procedimentos de normalização e padronização de dados), por meio do conhecimento 11 (Normalização de dados).

#### Contexto

Uma loja virtual de móveis de escritório registra as vendas na tabela ITEM_VENDA, apresentada a seguir, que já está na Primeira Forma Normal (1FN). Pelas regras de negócio, cada pedido tem uma data; cada produto tem descrição e preço de lista; em cada pedido, o vendedor pode negociar um valor diferente do preço de lista para cada produto, e a quantidade é definida por produto em cada pedido. Nas alternativas, PK indica atributo da chave primária e FK indica chave estrangeira; dois atributos marcados com PK na mesma tabela formam uma chave primária composta.

#### Referência

Elaborado pelo autor.

#### Suporte

Tabela ITEM_VENDA (chave primária composta por num_pedido e cod_produto):

| num_pedido (PK) | cod_produto (PK) | data_pedido | desc_produto | preco_lista | valor_negociado | quantidade |
|---|---|---|---|---|---|---|
| 501 | P10 | 02/03/2026 | Cadeira ergonômica | 900,00 | 850,00 | 2 |
| 501 | P20 | 02/03/2026 | Mesa de escritório | 1.200,00 | 1.200,00 | 1 |
| 502 | P10 | 05/03/2026 | Cadeira ergonômica | 900,00 | 800,00 | 6 |

Fonte: Elaborado pelo autor.

Descrição acessível: Tabela ITEM_VENDA com sete colunas (num_pedido e cod_produto, que juntas formam a chave primária; data_pedido; desc_produto; preco_lista; valor_negociado; quantidade) e três registros. Registro 1: num_pedido 501, cod_produto P10, data_pedido 02/03/2026, desc_produto Cadeira ergonômica, preco_lista 900,00, valor_negociado 850,00, quantidade 2. Registro 2: num_pedido 501, cod_produto P20, data_pedido 02/03/2026, desc_produto Mesa de escritório, preco_lista 1.200,00, valor_negociado 1.200,00, quantidade 1. Registro 3: num_pedido 502, cod_produto P10, data_pedido 05/03/2026, desc_produto Cadeira ergonômica, preco_lista 900,00, valor_negociado 800,00, quantidade 6.

#### Comando

Qual organização de tabelas, com chaves primárias (PK) e estrangeiras (FK), coloca essa estrutura na Segunda Forma Normal (2FN)?

#### Alternativas

a) PEDIDO(num_pedido PK, data_pedido); PRODUTO(cod_produto PK, desc_produto, valor_negociado); ITEM_VENDA(num_pedido PK FK, cod_produto PK FK, preco_lista, quantidade)

b) PEDIDO(num_pedido PK, data_pedido); PRODUTO(cod_produto PK, desc_produto, preco_lista, valor_negociado); ITEM_VENDA(num_pedido PK FK, cod_produto PK FK, quantidade)

c) PEDIDO(num_pedido PK, data_pedido); PRODUTO(cod_produto PK, desc_produto, preco_lista, quantidade); ITEM_VENDA(num_pedido PK FK, cod_produto PK FK, valor_negociado)

d) PEDIDO(num_pedido PK, data_pedido); PRODUTO(cod_produto PK, desc_produto, preco_lista); ITEM_VENDA(num_pedido PK FK, cod_produto PK FK, valor_negociado, quantidade)

#### Gabarito

d

#### Justificativas

a) Incorreta. O estudante pode ter escolhido esta alternativa pois trocou os dois preços de lugar: levou para PRODUTO o valor negociado, que muda a cada pedido (P10 sai por 850,00 no pedido 501 e por 800,00 no 502), e deixou em ITEM_VENDA o preço de lista, que depende só do produto.

b) Incorreta. O estudante pode ter escolhido esta alternativa pois tratou os dois preços como atributos do produto, sem perceber que o valor negociado depende do par pedido e produto e, por isso, não pode ficar em PRODUTO.

c) Incorreta. O estudante pode ter escolhido esta alternativa pois confundiu a quantidade vendida com um atributo do produto, como um estoque, embora a quantidade de P10 seja 2 no pedido 501 e 6 no pedido 502.

d) Correta. Na chave composta (num_pedido, cod_produto), data_pedido depende só de num_pedido, e desc_produto e preco_lista dependem só de cod_produto; essas dependências parciais violam a 2FN e levam esses atributos para PEDIDO e PRODUTO. Já valor_negociado e quantidade variam para o mesmo produto em pedidos diferentes, dependem da chave inteira e permanecem em ITEM_VENDA, com as duas chaves estrangeiras. Os estudantes que acertaram este item, provavelmente, são capazes de utilizar técnicas de modelagem e linguagem na manipulação de banco de dados, para realizar interação com banco de dados, por meio de normalização de dados.

**Decisão do Gabriel (questão 12):** ________ **Observação:** ________

### Questão 13 — item 35, nível fácil

Arquivo de origem: `itens/item-35/facil/item.md`. Revisões: `itens/item-35/facil/revisao-tecnica.md` e `revisao-pedagogica.md`.

#### Frase de planejamento

Elaborar um item fácil para avaliar C4 (Utilizar técnicas de modelagem e linguagem na manipulação de banco de dados) para 2.2 (Implantar sistemas), padrão de desempenho 3 (Estabelecendo configuração e parametrização do sistema de acordo com as especificações do sistema), por meio do conhecimento 12 (Instalação e configurações de serviços).

#### Contexto

Uma equipe está implantando um sistema de vendas. O serviço de banco de dados foi instalado em dois servidores, um no ambiente de homologação e outro no ambiente de produção, com os parâmetros apresentados a seguir. O arquivo de configuração da aplicação que será publicada em produção ainda contém os parâmetros de conexão usados nos testes de homologação.

#### Referência

Elaborado pelo autor.

#### Suporte

Parâmetros do serviço de banco de dados por ambiente:

| Ambiente | Endereço do servidor | Porta do serviço | Nome do banco |
|---|---|---|---|
| Homologação | 10.0.5.10 | 6100 | vendas_hml |
| Produção | 10.0.5.20 | 6200 | vendas_prod |

Fonte: Elaborado pelo autor.

Descrição acessível: Tabela com quatro colunas (Ambiente; Endereço do servidor; Porta do serviço; Nome do banco) e duas linhas. Linha 1: ambiente Homologação, endereço do servidor 10.0.5.10, porta do serviço 6100, nome do banco vendas_hml. Linha 2: ambiente Produção, endereço do servidor 10.0.5.20, porta do serviço 6200, nome do banco vendas_prod.

#### Comando

Quais parâmetros de conexão devem constar no arquivo de configuração da aplicação publicada em produção?

#### Alternativas

a) servidor=10.0.5.10; porta=6100; banco=vendas_hml

b) servidor=10.0.5.10; porta=6200; banco=vendas_prod

c) servidor=10.0.5.20; porta=6100; banco=vendas_prod

d) servidor=10.0.5.20; porta=6200; banco=vendas_prod

#### Gabarito

d

#### Justificativas

a) Incorreta. O estudante pode ter escolhido esta alternativa pois manteve no arquivo os parâmetros de homologação, considerando que a configuração validada nos testes vale também para o ambiente de produção.

b) Incorreta. O estudante pode ter escolhido esta alternativa pois atualizou a porta e o nome do banco para os valores de produção, mas manteve o endereço do servidor de homologação, o que faria a aplicação procurar o banco de produção no servidor errado.

c) Incorreta. O estudante pode ter escolhido esta alternativa pois atualizou o endereço do servidor e o nome do banco, mas manteve a porta de homologação, o que impede a conexão com o serviço de produção, que atende na porta 6200.

d) Correta. Para a aplicação em produção acessar o serviço de banco de dados correto, os três parâmetros de conexão precisam corresponder ao ambiente de produção: servidor 10.0.5.20, porta 6200 e banco vendas_prod. Os estudantes que acertaram este item, provavelmente, são capazes de utilizar técnicas de modelagem e linguagem na manipulação de banco de dados, para implantar sistemas, por meio de instalação e configurações de serviços.

**Decisão do Gabriel (questão 13):** ________ **Observação:** ________

### Questão 14 — item 35, nível médio

Arquivo de origem: `itens/item-35/medio/item.md`. Revisões: `itens/item-35/medio/revisao-tecnica.md` e `revisao-pedagogica.md`.

#### Frase de planejamento

Elaborar um item médio para avaliar C4 (Utilizar técnicas de modelagem e linguagem na manipulação de banco de dados) para 2.2 (Implantar sistemas), padrão de desempenho 2 (Seguindo procedimentos de implantação: compatibilidade, instalação, migração de dados), por meio do conhecimento 12 (Instalação e configurações de serviços).

#### Contexto

Na implantação de um sistema de entregas, a equipe vai criar as tabelas do banco de dados no ambiente de produção executando os quatro scripts apresentados a seguir, escritos no padrão ANSI da linguagem SQL. O serviço de banco de dados recusa a criação de uma tabela que referencia, por chave estrangeira, uma tabela ainda inexistente.

#### Referência

Elaborado pelo autor.

#### Suporte

```text
S1: CREATE TABLE PEDIDO (num_pedido INTEGER PRIMARY KEY, cod_cliente INTEGER REFERENCES CLIENTE (cod_cliente))
S2: CREATE TABLE CIDADE (cod_cidade INTEGER PRIMARY KEY, cod_regiao INTEGER REFERENCES REGIAO (cod_regiao))
S3: CREATE TABLE REGIAO (cod_regiao INTEGER PRIMARY KEY, nome VARCHAR(40))
S4: CREATE TABLE CLIENTE (cod_cliente INTEGER PRIMARY KEY, cod_cidade INTEGER REFERENCES CIDADE (cod_cidade))
```

Fonte: Elaborado pelo autor.

Descrição acessível: Quatro scripts de criação de tabelas. S1 cria a tabela PEDIDO, com chave primária num_pedido e a coluna cod_cliente, que referencia a tabela CLIENTE. S2 cria a tabela CIDADE, com chave primária cod_cidade e a coluna cod_regiao, que referencia a tabela REGIAO. S3 cria a tabela REGIAO, com chave primária cod_regiao e a coluna nome, sem referência a outra tabela. S4 cria a tabela CLIENTE, com chave primária cod_cliente e a coluna cod_cidade, que referencia a tabela CIDADE.

#### Comando

Em que ordem os scripts devem ser executados para que as quatro tabelas sejam criadas sem recusa?

#### Alternativas

a) S1, S2, S3, S4

b) S1, S4, S2, S3

c) S3, S2, S4, S1

d) S3, S4, S2, S1

#### Gabarito

c

#### Justificativas

a) Incorreta. O estudante pode ter escolhido esta alternativa pois seguiu a numeração dos scripts, sem verificar as chaves estrangeiras. S1 seria recusado, porque CLIENTE ainda não existe.

b) Incorreta. O estudante pode ter escolhido esta alternativa pois inverteu a dependência e criou primeiro as tabelas que referenciam outras, ordem que serve para excluir tabelas, e não para criá-las. S1 seria recusado logo no início.

c) Correta. REGIAO não referencia outra tabela e é criada primeiro (S3). CIDADE referencia REGIAO (S2), CLIENTE referencia CIDADE (S4) e PEDIDO referencia CLIENTE (S1). Nessa ordem, cada tabela referenciada já existe quando a chave estrangeira é criada. Os estudantes que acertaram este item, provavelmente, são capazes de utilizar técnicas de modelagem e linguagem na manipulação de banco de dados, para implantar sistemas, por meio de instalação e configurações de serviços.

d) Incorreta. O estudante pode ter escolhido esta alternativa pois identificou que REGIAO deve vir primeiro, mas executou S4 antes de S2. CLIENTE seria recusada, porque referencia CIDADE, que ainda não existe.

**Decisão do Gabriel (questão 14):** ________ **Observação:** ________

### Questão 15 — item 35, nível difícil

Arquivo de origem: `itens/item-35/dificil/item.md`. Revisões: `itens/item-35/dificil/revisao-tecnica.md` e `revisao-pedagogica.md`.

#### Frase de planejamento

Elaborar um item difícil para avaliar C4 (Utilizar técnicas de modelagem e linguagem na manipulação de banco de dados) para 2.2 (Implantar sistemas), padrão de desempenho 3 (Estabelecendo configuração e parametrização do sistema de acordo com as especificações do sistema), por meio do conhecimento 12 (Instalação e configurações de serviços).

#### Contexto

Na implantação de um sistema de vendas, o serviço de banco de dados do ambiente de produção será configurado pelo parâmetro max_conexoes, que define o número de conexões simultâneas aceitas. O serviço reserva 3 conexões para rotinas internas de manutenção, e essas conexões são contadas dentro do valor de max_conexoes. A demanda de conexões prevista para cada período do dia é apresentada a seguir.

#### Referência

Elaborado pelo autor.

#### Suporte

Demanda de conexões ao serviço de banco de dados:

| Origem | Período | Conexões simultâneas |
|---|---|---|
| Aplicação web (3 instâncias, até 20 conexões cada) | 8h às 22h | até 60 |
| Aplicação web (1 instância, até 20 conexões) | 22h às 8h | até 20 |
| Rotina de relatórios | 1h às 5h | até 10 |

Fonte: Elaborado pelo autor.

Descrição acessível: Tabela com três colunas (Origem; Período; Conexões simultâneas) e três linhas. Linha 1: aplicação web com 3 instâncias de até 20 conexões cada, das 8h às 22h, até 60 conexões. Linha 2: aplicação web com 1 instância de até 20 conexões, das 22h às 8h, até 20 conexões. Linha 3: rotina de relatórios, da 1h às 5h, até 10 conexões.

#### Comando

Qual é o menor valor de max_conexoes que atende à demanda prevista sem recusar conexões?

#### Alternativas

a) 60

b) 63

c) 70

d) 73

#### Gabarito

b

#### Justificativas

a) Incorreta. O estudante pode ter escolhido esta alternativa pois considerou o pico de 60 conexões da aplicação web, mas não incluiu as 3 conexões que o serviço reserva para manutenção dentro do limite.

b) Correta. Das 8h às 22h, a demanda é de 60 conexões da aplicação mais 3 reservadas, total de 63. Da 1h às 5h, a demanda é de 20 conexões da aplicação, 10 dos relatórios e 3 reservadas, total de 33. O maior total é 63, e esse é o menor valor que atende aos dois períodos. Os estudantes que acertaram este item, provavelmente, são capazes de utilizar técnicas de modelagem e linguagem na manipulação de banco de dados, para implantar sistemas, por meio de instalação e configurações de serviços.

c) Incorreta. O estudante pode ter escolhido esta alternativa pois somou as 60 conexões diurnas com as 10 da rotina de relatórios, sem notar que os períodos não coincidem, e também esqueceu as 3 conexões reservadas.

d) Incorreta. O estudante pode ter escolhido esta alternativa pois somou todas as demandas de pico como se ocorressem ao mesmo tempo (60 + 10 + 3), sem verificar que a rotina de relatórios roda quando só uma instância da aplicação está ativa.

**Decisão do Gabriel (questão 15):** ________ **Observação:** ________
