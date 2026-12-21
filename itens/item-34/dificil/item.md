# Item 34 — Difícil

## Frase de planejamento

Elaborar um item difícil para avaliar C4 (Utilizar técnicas de modelagem e linguagem na manipulação de banco de dados) para 1.1 (Realizar interação com banco de dados), padrão de desempenho 3 (Seguindo procedimentos de normalização e padronização de dados), por meio do conhecimento 11 (Normalização de dados).

## Contexto

Uma loja virtual de móveis de escritório registra as vendas na tabela ITEM_VENDA, apresentada a seguir, que já está na Primeira Forma Normal (1FN). Pelas regras de negócio, cada pedido tem uma data; cada produto tem descrição e preço de lista; em cada pedido, o vendedor pode negociar um valor diferente do preço de lista para cada produto, e a quantidade é definida por produto em cada pedido. Nas alternativas, PK indica atributo da chave primária e FK indica chave estrangeira; dois atributos marcados com PK na mesma tabela formam uma chave primária composta.

## Referência

Elaborado pelo autor.

## Suporte

Tabela ITEM_VENDA (chave primária composta por num_pedido e cod_produto):

| num_pedido (PK) | cod_produto (PK) | data_pedido | desc_produto | preco_lista | valor_negociado | quantidade |
|---|---|---|---|---|---|---|
| 501 | P10 | 02/03/2026 | Cadeira ergonômica | 900,00 | 850,00 | 2 |
| 501 | P20 | 02/03/2026 | Mesa de escritório | 1.200,00 | 1.200,00 | 1 |
| 502 | P10 | 05/03/2026 | Cadeira ergonômica | 900,00 | 800,00 | 6 |

Fonte: Elaborado pelo autor.

Descrição acessível: Tabela ITEM_VENDA com sete colunas (num_pedido e cod_produto, que juntas formam a chave primária; data_pedido; desc_produto; preco_lista; valor_negociado; quantidade) e três registros. Registro 1: num_pedido 501, cod_produto P10, data_pedido 02/03/2026, desc_produto Cadeira ergonômica, preco_lista 900,00, valor_negociado 850,00, quantidade 2. Registro 2: num_pedido 501, cod_produto P20, data_pedido 02/03/2026, desc_produto Mesa de escritório, preco_lista 1.200,00, valor_negociado 1.200,00, quantidade 1. Registro 3: num_pedido 502, cod_produto P10, data_pedido 05/03/2026, desc_produto Cadeira ergonômica, preco_lista 900,00, valor_negociado 800,00, quantidade 6.

## Comando

Qual organização de tabelas, com chaves primárias (PK) e estrangeiras (FK), coloca essa estrutura na Segunda Forma Normal (2FN)?

## Alternativas

a) PEDIDO(num_pedido PK, data_pedido); PRODUTO(cod_produto PK, desc_produto, valor_negociado); ITEM_VENDA(num_pedido PK FK, cod_produto PK FK, preco_lista, quantidade)

b) PEDIDO(num_pedido PK, data_pedido); PRODUTO(cod_produto PK, desc_produto, preco_lista, valor_negociado); ITEM_VENDA(num_pedido PK FK, cod_produto PK FK, quantidade)

c) PEDIDO(num_pedido PK, data_pedido); PRODUTO(cod_produto PK, desc_produto, preco_lista, quantidade); ITEM_VENDA(num_pedido PK FK, cod_produto PK FK, valor_negociado)

d) PEDIDO(num_pedido PK, data_pedido); PRODUTO(cod_produto PK, desc_produto, preco_lista); ITEM_VENDA(num_pedido PK FK, cod_produto PK FK, valor_negociado, quantidade)

## Gabarito

d

## Justificativas

a) Incorreta. O estudante pode ter escolhido esta alternativa pois trocou os dois preços de lugar: levou para PRODUTO o valor negociado, que muda a cada pedido (P10 sai por 850,00 no pedido 501 e por 800,00 no 502), e deixou em ITEM_VENDA o preço de lista, que depende só do produto.

b) Incorreta. O estudante pode ter escolhido esta alternativa pois tratou os dois preços como atributos do produto, sem perceber que o valor negociado depende do par pedido e produto e, por isso, não pode ficar em PRODUTO.

c) Incorreta. O estudante pode ter escolhido esta alternativa pois confundiu a quantidade vendida com um atributo do produto, como um estoque, embora a quantidade de P10 seja 2 no pedido 501 e 6 no pedido 502.

d) Correta. Na chave composta (num_pedido, cod_produto), data_pedido depende só de num_pedido, e desc_produto e preco_lista dependem só de cod_produto; essas dependências parciais violam a 2FN e levam esses atributos para PEDIDO e PRODUTO. Já valor_negociado e quantidade variam para o mesmo produto em pedidos diferentes, dependem da chave inteira e permanecem em ITEM_VENDA, com as duas chaves estrangeiras. Os estudantes que acertaram este item, provavelmente, são capazes de utilizar técnicas de modelagem e linguagem na manipulação de banco de dados, para realizar interação com banco de dados, por meio de normalização de dados.
