# Item 30 — Fácil

## Frase de planejamento

Elaborar um item fácil para avaliar C3 (Aplicar lógica de programação na resolução de problemas computacionais) para 2.4 (Codificar sistemas), padrão de desempenho 5 (Utilizando linguagens de programação), por meio do conhecimento 7 (Estrutura de dados).

## Contexto

Um editor de documentos web registra as ações do usuário em uma estrutura de dados do tipo pilha, chamada historico. O trecho de pseudocódigo a seguir reproduz uma sessão de uso do editor.

## Referência

Elaborado pelo autor.

## Suporte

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

## Comando

Ao final da execução do trecho, qual valor é exibido?

## Alternativas

a) Apagar

b) Colar

c) Digitar

d) Recortar

## Gabarito

a

## Justificativas

a) Correta. Após as três primeiras instruções, a pilha contém, da base para o topo, "Digitar", "Apagar" e "Recortar". O primeiro desempilhar remove "Recortar"; o empilhar seguinte coloca "Colar" no topo; o segundo desempilhar remove "Colar". O topo passa a ser "Apagar", valor exibido por escreva(topo(historico)). Os estudantes que acertaram este item, provavelmente, são capazes de aplicar lógica de programação na resolução de problemas computacionais, para codificar sistemas, por meio de estrutura de dados.

b) Incorreta. O estudante pode ter escolhido esta alternativa pois associou o topo ao último valor empilhado na sessão, sem executar o segundo desempilhar, que remove "Colar" da pilha.

c) Incorreta. O estudante pode ter escolhido esta alternativa pois confundiu o topo com a base da pilha e indicou "Digitar", primeiro valor empilhado, que permanece no fundo da estrutura.

d) Incorreta. O estudante pode ter escolhido esta alternativa pois tratou a estrutura como fila: cada desempilhar removeria o elemento mais antigo ("Digitar" e depois "Apagar"), e o primeiro elemento restante seria "Recortar".
