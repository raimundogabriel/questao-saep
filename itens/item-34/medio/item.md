# Item 34 — Médio

## Frase de planejamento

Elaborar um item médio para avaliar C4 (Utilizar técnicas de modelagem e linguagem na manipulação de banco de dados) para 1.1 (Realizar interação com banco de dados), padrão de desempenho 3 (Seguindo procedimentos de normalização e padronização de dados), por meio do conhecimento 11 (Normalização de dados).

## Contexto

O setor de projetos de uma empresa de software registra a alocação de funcionários na tabela ALOCACAO, apresentada a seguir, que já está na Primeira Forma Normal (1FN). Pela regra de negócio, cada projeto tem um nome, e um funcionário pode atuar em vários projetos, com carga horária semanal definida para cada projeto em que atua. Nas alternativas, PK indica atributo da chave primária e FK indica chave estrangeira; dois atributos marcados com PK na mesma tabela formam uma chave primária composta.

## Referência

Elaborado pelo autor.

## Suporte

Tabela ALOCACAO (chave primária composta por cod_projeto e matricula):

| cod_projeto (PK) | matricula (PK) | nome_projeto | horas_semanais |
|---|---|---|---|
| P01 | 2301 | Portal do Cliente | 20 |
| P01 | 2305 | Portal do Cliente | 10 |
| P02 | 2301 | Aplicativo de Vendas | 15 |
| P03 | 2308 | Painel Financeiro | 30 |

Fonte: Elaborado pelo autor.

Descrição acessível: Tabela ALOCACAO com quatro colunas (cod_projeto e matricula, que juntas formam a chave primária; nome_projeto; horas_semanais) e quatro registros. Registro 1: cod_projeto P01, matricula 2301, nome_projeto Portal do Cliente, horas_semanais 20. Registro 2: cod_projeto P01, matricula 2305, nome_projeto Portal do Cliente, horas_semanais 10. Registro 3: cod_projeto P02, matricula 2301, nome_projeto Aplicativo de Vendas, horas_semanais 15. Registro 4: cod_projeto P03, matricula 2308, nome_projeto Painel Financeiro, horas_semanais 30.

## Comando

Qual organização de tabelas, com chaves primárias (PK) e estrangeiras (FK), coloca essa estrutura na Segunda Forma Normal (2FN)?

## Alternativas

a) PROJETO(cod_projeto PK, nome_projeto); ALOCACAO(cod_projeto FK, matricula PK, horas_semanais)

b) PROJETO(cod_projeto PK, nome_projeto); ALOCACAO(cod_projeto PK FK, matricula PK, horas_semanais)

c) PROJETO(cod_projeto PK, nome_projeto); ALOCACAO(cod_projeto PK FK, matricula PK, nome_projeto, horas_semanais)

d) PROJETO(cod_projeto PK, nome_projeto, horas_semanais); ALOCACAO(cod_projeto PK FK, matricula PK)

## Gabarito

b

## Justificativas

a) Incorreta. O estudante pode ter escolhido esta alternativa pois retirou nome_projeto corretamente, mas deixou só matricula como chave primária de ALOCACAO, o que impede um funcionário em vários projetos, como a matrícula 2301, alocada em P01 e P02.

b) Correta. A chave primária é composta por cod_projeto e matricula. O atributo nome_projeto depende só de cod_projeto (dependência parcial), o que viola a 2FN, e por isso vai para a tabela PROJETO. O atributo horas_semanais depende do par projeto e funcionário (P01 tem 20 horas para 2301 e 10 horas para 2305) e permanece em ALOCACAO, com cod_projeto como chave estrangeira. Os estudantes que acertaram este item, provavelmente, são capazes de utilizar técnicas de modelagem e linguagem na manipulação de banco de dados, para realizar interação com banco de dados, por meio de normalização de dados.

c) Incorreta. O estudante pode ter escolhido esta alternativa pois criou a tabela PROJETO, mas manteve nome_projeto também em ALOCACAO, conservando a dependência parcial da chave composta e a repetição do nome do projeto.

d) Incorreta. O estudante pode ter escolhido esta alternativa pois levou horas_semanais para PROJETO, como se a carga horária dependesse só do projeto, embora o mesmo projeto P01 tenha cargas diferentes para cada funcionário.
