# Item 33 — Médio

## Frase de planejamento

Elaborar um item médio para avaliar C4 (Utilizar técnicas de modelagem e linguagem na manipulação de banco de dados) para 1.1 (Realizar interação com banco de dados), padrão de desempenho 5 (Utilizando linguagem de definição e manipulação de dados de acordo com as especificações técnicas), por meio do conhecimento 10 (Linguagens DDL, DML e DCL).

## Contexto

A gerência de uma empresa de serviços de tecnologia definiu um reajuste de 10% no preço dos serviços da categoria Treinamento que custam menos de R$ 200,00. Os demais serviços mantêm o preço atual. Os serviços estão registrados na tabela SERVICO, apresentada a seguir, em um banco de dados que segue o padrão ANSI da linguagem SQL.

## Referência

Elaborado pelo autor.

## Suporte

Tabela SERVICO (PK = chave primária):

| cod_servico (PK) | descricao | categoria | preco |
|---|---|---|---|
| 1 | Treinamento básico | Treinamento | 180.00 |
| 2 | Treinamento avançado | Treinamento | 350.00 |
| 3 | Consultoria de requisitos | Consultoria | 150.00 |
| 4 | Consultoria de dados | Consultoria | 420.00 |

Fonte: Elaborado pelo autor.

Descrição acessível: Tabela SERVICO com quatro colunas (cod_servico, chave primária; descricao; categoria; preco) e quatro registros. Registro 1: cod_servico 1, descricao Treinamento básico, categoria Treinamento, preco 180.00. Registro 2: cod_servico 2, descricao Treinamento avançado, categoria Treinamento, preco 350.00. Registro 3: cod_servico 3, descricao Consultoria de requisitos, categoria Consultoria, preco 150.00. Registro 4: cod_servico 4, descricao Consultoria de dados, categoria Consultoria, preco 420.00.

## Comando

Qual comando aplica o reajuste definido pela gerência?

## Alternativas

a) UPDATE SERVICO SET preco = preco * 0.10 WHERE categoria = 'Treinamento' AND preco < 200

b) UPDATE SERVICO SET preco = preco * 1.10 WHERE categoria = 'Treinamento' AND preco < 200

c) UPDATE SERVICO SET preco = preco * 1.10 WHERE categoria = 'Treinamento' OR preco < 200

d) UPDATE SERVICO SET preco = preco + 10 WHERE categoria = 'Treinamento' AND preco < 200

## Gabarito

b

## Justificativas

a) Incorreta. O estudante pode ter escolhido esta alternativa pois multiplicou o preço por 0.10, que corresponde a 10% do valor, e não ao valor acrescido de 10%. O serviço 1 passaria de 180.00 para 18.00.

b) Correta. O reajuste de 10% corresponde a multiplicar o preço por 1.10, e as duas condições da gerência precisam valer ao mesmo tempo, o que exige o operador AND. Apenas o serviço 1 (Treinamento, 180.00) atende às duas condições e passa a 198.00. Os estudantes que acertaram este item, provavelmente, são capazes de utilizar técnicas de modelagem e linguagem na manipulação de banco de dados, para realizar interação com banco de dados, por meio de linguagens DDL, DML e DCL.

c) Incorreta. O estudante pode ter escolhido esta alternativa pois usou o operador OR para juntar as condições, o que reajusta também o serviço 2 (Treinamento de 350.00) e o serviço 3 (Consultoria de 150.00), que a gerência não incluiu.

d) Incorreta. O estudante pode ter escolhido esta alternativa pois interpretou o reajuste de 10% como um acréscimo de 10 unidades no preço. O serviço 1 passaria de 180.00 para 190.00, e não para 198.00.
