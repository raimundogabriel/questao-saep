# Item 30 — Médio

## Frase de planejamento

Elaborar um item médio para avaliar C3 (Aplicar lógica de programação na resolução de problemas computacionais) para 2.4 (Codificar sistemas), padrão de desempenho 5 (Utilizando linguagens de programação), por meio do conhecimento 7 (Estrutura de dados).

## Contexto

Um sistema de reserva de salas de reunião guarda a ocupação do dia em uma matriz chamada reserva, com 3 linhas e 3 colunas. Cada linha representa uma sala e cada coluna representa um horário, ambos numerados de 1 a 3. O valor 1 indica horário reservado e o valor 0 indica horário livre. Ao final do dia, o sistema executa o trecho de pseudocódigo apresentado a seguir.

## Referência

Elaborado pelo autor.

## Suporte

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

## Comando

Qual sequência de valores é exibida ao final da execução do trecho?

## Alternativas

a) 2 0 2

b) 1 4 5

c) 1 3 1

d) 1 2 2

## Gabarito

c

## Justificativas

a) Incorreta. O estudante pode ter escolhido esta alternativa pois contou os horários reservados (valor 1) de cada sala, invertendo a condição reserva[i, j] = 0 do trecho.

b) Incorreta. O estudante pode ter escolhido esta alternativa pois executou a contagem sem zerar livres a cada nova sala, acumulando os valores das linhas anteriores (1, depois 1 + 3 = 4, depois 4 + 1 = 5).

c) Correta. O laço externo percorre as linhas (salas) e zera livres no início de cada uma; o laço interno percorre as colunas (horários) e soma 1 para cada valor 0. Sala 1 tem um horário livre (Horário 3), Sala 2 tem três (Horários 1, 2 e 3) e Sala 3 tem um (Horário 2), o que gera a saída 1 3 1. Os estudantes que acertaram este item, provavelmente, são capazes de aplicar lógica de programação na resolução de problemas computacionais, para codificar sistemas, por meio de estrutura de dados.

d) Incorreta. O estudante pode ter escolhido esta alternativa pois percorreu a matriz por colunas, tratando o índice i como coluna e j como linha, e contou os horários livres de cada horário (1, 2 e 2) em vez de cada sala.
