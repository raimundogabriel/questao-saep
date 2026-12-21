# Item 35 — Médio

## Frase de planejamento

Elaborar um item médio para avaliar C4 (Utilizar técnicas de modelagem e linguagem na manipulação de banco de dados) para 2.2 (Implantar sistemas), padrão de desempenho 2 (Seguindo procedimentos de implantação: compatibilidade, instalação, migração de dados), por meio do conhecimento 12 (Instalação e configurações de serviços).

## Contexto

Na implantação de um sistema de entregas, a equipe vai criar as tabelas do banco de dados no ambiente de produção executando os quatro scripts apresentados a seguir, escritos no padrão ANSI da linguagem SQL. O serviço de banco de dados recusa a criação de uma tabela que referencia, por chave estrangeira, uma tabela ainda inexistente.

## Referência

Elaborado pelo autor.

## Suporte

```text
S1: CREATE TABLE PEDIDO (num_pedido INTEGER PRIMARY KEY, cod_cliente INTEGER REFERENCES CLIENTE (cod_cliente))
S2: CREATE TABLE CIDADE (cod_cidade INTEGER PRIMARY KEY, cod_regiao INTEGER REFERENCES REGIAO (cod_regiao))
S3: CREATE TABLE REGIAO (cod_regiao INTEGER PRIMARY KEY, nome VARCHAR(40))
S4: CREATE TABLE CLIENTE (cod_cliente INTEGER PRIMARY KEY, cod_cidade INTEGER REFERENCES CIDADE (cod_cidade))
```

Fonte: Elaborado pelo autor.

Descrição acessível: Quatro scripts de criação de tabelas. S1 cria a tabela PEDIDO, com chave primária num_pedido e a coluna cod_cliente, que referencia a tabela CLIENTE. S2 cria a tabela CIDADE, com chave primária cod_cidade e a coluna cod_regiao, que referencia a tabela REGIAO. S3 cria a tabela REGIAO, com chave primária cod_regiao e a coluna nome, sem referência a outra tabela. S4 cria a tabela CLIENTE, com chave primária cod_cliente e a coluna cod_cidade, que referencia a tabela CIDADE.

## Comando

Em que ordem os scripts devem ser executados para que as quatro tabelas sejam criadas sem recusa?

## Alternativas

a) S1, S2, S3, S4

b) S1, S4, S2, S3

c) S3, S2, S4, S1

d) S3, S4, S2, S1

## Gabarito

c

## Justificativas

a) Incorreta. O estudante pode ter escolhido esta alternativa pois seguiu a numeração dos scripts, sem verificar as chaves estrangeiras. S1 seria recusado, porque CLIENTE ainda não existe.

b) Incorreta. O estudante pode ter escolhido esta alternativa pois inverteu a dependência e criou primeiro as tabelas que referenciam outras, ordem que serve para excluir tabelas, e não para criá-las. S1 seria recusado logo no início.

c) Correta. REGIAO não referencia outra tabela e é criada primeiro (S3). CIDADE referencia REGIAO (S2), CLIENTE referencia CIDADE (S4) e PEDIDO referencia CLIENTE (S1). Nessa ordem, cada tabela referenciada já existe quando a chave estrangeira é criada. Os estudantes que acertaram este item, provavelmente, são capazes de utilizar técnicas de modelagem e linguagem na manipulação de banco de dados, para implantar sistemas, por meio de instalação e configurações de serviços.

d) Incorreta. O estudante pode ter escolhido esta alternativa pois identificou que REGIAO deve vir primeiro, mas executou S4 antes de S2. CLIENTE seria recusada, porque referencia CIDADE, que ainda não existe.
