# Item 31 — Médio

## Frase de planejamento

Elaborar um item médio para avaliar C3 (Aplicar lógica de programação na resolução de problemas computacionais) para 2.4 (Codificar sistemas), padrão de desempenho 5 (Utilizando linguagens de programação), por meio do conhecimento 8 (Algoritmos de busca e ordenação).

## Contexto

Um sistema de logística organiza os prazos de entrega, em dias, das encomendas de uma rota. Os prazos ficam em um vetor chamado prazos, com índices de 1 a 5. Durante a organização, o sistema executa uma vez o trecho de pseudocódigo apresentado a seguir.

## Referência

Elaborado pelo autor.

## Suporte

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

## Comando

Após a execução do trecho, qual é o conteúdo do vetor prazos, do índice 1 ao 5?

## Alternativas

a) 2, 4, 6, 7, 9

b) 2, 4, 9, 7, 6

c) 4, 7, 2, 6, 9

d) 7, 9, 4, 6, 2

## Gabarito

c

## Justificativas

a) Incorreta. O estudante pode ter escolhido esta alternativa pois considerou que uma única passagem pelo vetor deixa todos os valores em ordem crescente, sem executar as comparações do trecho.

b) Incorreta. O estudante pode ter escolhido esta alternativa pois aplicou o procedimento de ordenação por seleção, trocando o menor valor (2) com o da primeira posição (7), em vez de comparar e trocar elementos vizinhos.

c) Correta. Teste de mesa: j = 1 compara 7 e 4 e troca (4, 7, 9, 2, 6); j = 2 compara 7 e 9 e não troca; j = 3 compara 9 e 2 e troca (4, 7, 2, 9, 6); j = 4 compara 9 e 6 e troca (4, 7, 2, 6, 9). O maior valor chega à última posição. Os estudantes que acertaram este item, provavelmente, são capazes de aplicar lógica de programação na resolução de problemas computacionais, para codificar sistemas, por meio de algoritmos de busca e ordenação.

d) Incorreta. O estudante pode ter escolhido esta alternativa pois inverteu o sentido da comparação, trocando os vizinhos quando prazos[j] é menor que prazos[j + 1], o que leva o menor valor para a última posição.
