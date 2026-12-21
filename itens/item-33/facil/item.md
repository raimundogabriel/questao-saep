# Item 33 — Fácil

## Frase de planejamento

Elaborar um item fácil para avaliar C4 (Utilizar técnicas de modelagem e linguagem na manipulação de banco de dados) para 1.1 (Realizar interação com banco de dados), padrão de desempenho 5 (Utilizando linguagem de definição e manipulação de dados de acordo com as especificações técnicas), por meio do conhecimento 10 (Linguagens DDL, DML e DCL).

## Contexto

Uma empresa contratou um analista que vai acessar o banco de dados com o usuário analista. A política de segurança da empresa define que esse usuário pode consultar e incluir registros na tabela VENDA, mas não pode alterar nem excluir registros dessa tabela. O banco de dados segue o padrão ANSI da linguagem SQL.

## Referência

Elaborado pelo autor.

## Suporte

(Sem suporte.)

## Comando

Qual comando concede ao usuário analista as permissões definidas na política de segurança?

## Alternativas

a) GRANT ALL PRIVILEGES ON VENDA TO analista

b) GRANT SELECT, INSERT ON VENDA TO analista

c) GRANT SELECT, UPDATE ON VENDA TO analista

d) REVOKE SELECT, INSERT ON VENDA FROM analista

## Gabarito

b

## Justificativas

a) Incorreta. O estudante pode ter escolhido esta alternativa pois considerou que o analista precisa de acesso completo à tabela para trabalhar, concedendo também os privilégios de alterar e excluir, que a política proíbe.

b) Correta. Na linguagem de controle de dados (DCL), GRANT concede privilégios. SELECT permite consultar e INSERT permite incluir registros, que são exatamente as duas operações permitidas pela política; UPDATE e DELETE ficam sem concessão. Os estudantes que acertaram este item, provavelmente, são capazes de utilizar técnicas de modelagem e linguagem na manipulação de banco de dados, para realizar interação com banco de dados, por meio de linguagens DDL, DML e DCL.

c) Incorreta. O estudante pode ter escolhido esta alternativa pois associou incluir registros ao privilégio UPDATE, que permite alterar registros existentes, e não ao privilégio INSERT.

d) Incorreta. O estudante pode ter escolhido esta alternativa pois confundiu os comandos da DCL e usou REVOKE, que retira privilégios, em vez de GRANT, que os concede.
