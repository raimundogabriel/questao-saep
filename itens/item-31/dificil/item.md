# Item 31 — Difícil

## Frase de planejamento

Elaborar um item difícil para avaliar C3 (Aplicar lógica de programação na resolução de problemas computacionais) para 2.4 (Codificar sistemas), padrão de desempenho 5 (Utilizando linguagens de programação), por meio do conhecimento 8 (Algoritmos de busca e ordenação).

## Contexto

Um sistema de controle fiscal guarda os números das notas emitidas no mês em ordem crescente, em um vetor chamado notas, com índices de 1 a 9. Para localizar a nota 140, o sistema executa o trecho de pseudocódigo apresentado a seguir, em que div representa a divisão inteira, que descarta a parte fracionária do resultado.

## Referência

Elaborado pelo autor.

## Suporte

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

## Comando

Qual sequência de valores de meio é exibida durante a busca?

## Alternativas

a) 5 2 1

b) 5 6 7 8

c) 5 7 8

d) 5 8

## Gabarito

c

## Justificativas

a) Incorreta. O estudante pode ter escolhido esta alternativa pois inverteu a decisão do trecho e descartou a metade direita quando notas[meio] é menor que o alvo (fim recebe meio menos 1), seguindo para os índices 2 e 1, onde a nota 140 não está.

b) Incorreta. O estudante pode ter escolhido esta alternativa pois, depois da primeira comparação no índice 5, passou a examinar as posições seguintes uma a uma, como em uma busca sequencial, em vez de recalcular o meio da nova faixa.

c) Correta. Teste de mesa: ini = 1 e fim = 9 geram meio = 5 (122, menor que 140), e ini passa a 6; ini = 6 e fim = 9 geram meio = 7 (131, menor que 140), e ini passa a 8; ini = 8 e fim = 9 geram meio = 8 (140), e a busca termina. A saída é 5 7 8. Os estudantes que acertaram este item, provavelmente, são capazes de aplicar lógica de programação na resolução de problemas computacionais, para codificar sistemas, por meio de algoritmos de busca e ordenação.

d) Incorreta. O estudante pode ter escolhido esta alternativa pois arredondou para cima o resultado de (6 + 9) / 2 = 7,5, obtendo 8, sem aplicar a divisão inteira definida no contexto.
