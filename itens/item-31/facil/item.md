# Item 31 — Fácil

## Frase de planejamento

Elaborar um item fácil para avaliar C3 (Aplicar lógica de programação na resolução de problemas computacionais) para 2.4 (Codificar sistemas), padrão de desempenho 5 (Utilizando linguagens de programação), por meio do conhecimento 8 (Algoritmos de busca e ordenação).

## Contexto

O sistema de caixa de uma loja guarda, em um vetor chamado codigos, os códigos dos produtos lidos em uma venda, na ordem de leitura. Para localizar um produto na venda, o sistema executa o trecho de pseudocódigo apresentado a seguir.

## Referência

Elaborado pelo autor.

## Suporte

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

## Comando

Qual valor é exibido ao final da execução do trecho?

## Alternativas

a) 4

b) 3

c) 2

d) 1

## Gabarito

c

## Justificativas

a) Incorreta. O estudante pode ter escolhido esta alternativa pois considerou que a busca percorre o vetor inteiro e guarda a última ocorrência do valor 112, sem perceber que a condição (nao achou) encerra o laço na primeira ocorrência.

b) Incorreta. O estudante pode ter escolhido esta alternativa pois considerou que i é incrementado também na repetição em que o valor é encontrado, sem notar que o incremento fica no senao.

c) Correta. Na primeira repetição, codigos[1] vale 305, diferente de 112, e i passa a 2. Na segunda, codigos[2] vale 112, achou recebe verdadeiro e i não é incrementado. O laço termina e o valor exibido é 2. Os estudantes que acertaram este item, provavelmente, são capazes de aplicar lógica de programação na resolução de problemas computacionais, para codificar sistemas, por meio de algoritmos de busca e ordenação.

d) Incorreta. O estudante pode ter escolhido esta alternativa pois tratou i como um contador de comparações sem sucesso (apenas a do valor 305) e não como a posição em que o alvo foi encontrado, que o trecho mantém em i ao encerrar o laço.
