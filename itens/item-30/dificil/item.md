# Item 30 — Difícil

## Frase de planejamento

Elaborar um item difícil para avaliar C3 (Aplicar lógica de programação na resolução de problemas computacionais) para 2.4 (Codificar sistemas), padrão de desempenho 5 (Utilizando linguagens de programação), por meio do conhecimento 7 (Estrutura de dados).

## Contexto

Um servidor de relatórios atende requisições guardadas em uma fila. Cada requisição é um registro com os campos codigo e tempo, que indica as unidades de tempo de processamento que ainda faltam. No início do expediente, a fila contém, do início para o fim, as requisições (R1, 8), (R2, 4), (R3, 6) e (R4, 2). O servidor processa a fila com o trecho de pseudocódigo apresentado a seguir.

## Referência

Elaborado pelo autor.

## Suporte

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

## Comando

Em que ordem os códigos das requisições são exibidos?

## Alternativas

a) R1 R2 R3 R4

b) R2 R4 R1 R3

c) R2 R4 R3 R1

d) R4 R2 R3 R1

## Gabarito

b

## Justificativas

a) Incorreta. O estudante pode ter escolhido esta alternativa pois considerou que a requisição com tempo maior que 5 volta ao início da fila e é processada até terminar, antes da seguinte, mantendo a ordem original de chegada.

b) Correta. Teste de mesa: R1 (8) passa a 3 e vai para o fim; R2 (4) é exibida; R3 (6) passa a 1 e vai para o fim; R4 (2) é exibida; a fila fica com (R1, 3) e (R3, 1); R1 é exibida e, depois, R3. A saída é R2 R4 R1 R3. Os estudantes que acertaram este item, provavelmente, são capazes de aplicar lógica de programação na resolução de problemas computacionais, para codificar sistemas, por meio de estrutura de dados.

c) Incorreta. O estudante pode ter escolhido esta alternativa pois executou corretamente a primeira passagem, mas reordenou as requisições reinseridas pelo tempo restante (R3 com 1, antes de R1 com 3), como se a fila fosse de prioridade, e não respeitou a ordem de inserção no fim.

d) Incorreta. O estudante pode ter escolhido esta alternativa pois ordenou as requisições pelo tempo inicial, da menor para a maior (2, 4, 6 e 8), sem executar a lógica de retirada e reinserção da fila.
