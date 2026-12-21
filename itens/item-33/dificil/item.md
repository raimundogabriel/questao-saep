# Item 33 — Difícil

## Frase de planejamento

Elaborar um item difícil para avaliar C4 (Utilizar técnicas de modelagem e linguagem na manipulação de banco de dados) para 1.1 (Realizar interação com banco de dados), padrão de desempenho 5 (Utilizando linguagem de definição e manipulação de dados de acordo com as especificações técnicas), por meio do conhecimento 10 (Linguagens DDL, DML e DCL).

## Contexto

Uma equipe vai criar a tabela FUNCIONARIO no banco de dados de um sistema de recursos humanos, que segue o padrão ANSI da linguagem SQL. A tabela DEPARTAMENTO, com chave primária cod_depto, já existe. As regras de negócio são as seguintes: a matrícula identifica cada funcionário; o CPF é obrigatório e não pode se repetir; o salário deve ser maior que zero; vários funcionários podem pertencer ao mesmo departamento; um funcionário recém-contratado pode ficar sem departamento até ser lotado, mas o departamento informado precisa existir na tabela DEPARTAMENTO.

## Referência

Elaborado pelo autor.

## Suporte

(Sem suporte.)

## Comando

Qual comando cria a tabela FUNCIONARIO de acordo com essas regras de negócio?

## Alternativas

a) CREATE TABLE FUNCIONARIO (matricula INTEGER PRIMARY KEY, cpf CHAR(11) NOT NULL UNIQUE, salario DECIMAL(10,2) CHECK (salario > 0), cod_depto INTEGER REFERENCES DEPARTAMENTO (cod_depto))

b) CREATE TABLE FUNCIONARIO (matricula INTEGER PRIMARY KEY, cpf CHAR(11) NOT NULL UNIQUE, salario DECIMAL(10,2) CHECK (salario >= 0), cod_depto INTEGER REFERENCES DEPARTAMENTO (cod_depto))

c) CREATE TABLE FUNCIONARIO (matricula INTEGER PRIMARY KEY, cpf CHAR(11) NOT NULL, salario DECIMAL(10,2) CHECK (salario > 0), cod_depto INTEGER UNIQUE REFERENCES DEPARTAMENTO (cod_depto))

d) CREATE TABLE FUNCIONARIO (matricula INTEGER PRIMARY KEY, cpf CHAR(11) UNIQUE, salario DECIMAL(10,2) CHECK (salario > 0), cod_depto INTEGER NOT NULL REFERENCES DEPARTAMENTO (cod_depto))

## Gabarito

a

## Justificativas

a) Correta. PRIMARY KEY em matricula identifica cada funcionário; NOT NULL UNIQUE em cpf torna o CPF obrigatório e sem repetição; CHECK (salario > 0) recusa salário zero ou negativo; cod_depto aceita valor nulo, o que permite o funcionário sem lotação, e REFERENCES DEPARTAMENTO (cod_depto) garante que o departamento informado exista, sem impedir que vários funcionários tenham o mesmo departamento. Os estudantes que acertaram este item, provavelmente, são capazes de utilizar técnicas de modelagem e linguagem na manipulação de banco de dados, para realizar interação com banco de dados, por meio de linguagens DDL, DML e DCL.

b) Incorreta. O estudante pode ter escolhido esta alternativa pois atendeu às regras de CPF e de departamento, mas escreveu a restrição do salário com >=, o que aceita salário igual a zero, contrariando a regra de salário maior que zero.

c) Incorreta. O estudante pode ter escolhido esta alternativa pois aplicou UNIQUE na coluna errada: em cod_depto, a restrição impede que dois funcionários pertençam ao mesmo departamento, e cpf, sem UNIQUE, passa a aceitar valores repetidos.

d) Incorreta. O estudante pode ter escolhido esta alternativa pois aplicou NOT NULL na coluna errada: cpf passa a aceitar valor nulo, contrariando a obrigatoriedade do CPF, e cod_depto passa a exigir departamento, impedindo o cadastro do funcionário ainda não lotado.
