# Item 34 — Fácil

## Frase de planejamento

Elaborar um item fácil para avaliar C4 (Utilizar técnicas de modelagem e linguagem na manipulação de banco de dados) para 1.1 (Realizar interação com banco de dados), padrão de desempenho 3 (Seguindo procedimentos de normalização e padronização de dados), por meio do conhecimento 11 (Normalização de dados).

## Contexto

Uma empresa de manutenção de sistemas registra os clientes na tabela CLIENTE, apresentada a seguir. Pela regra de negócio, um cliente pode ter vários telefones de contato. Nas alternativas, PK indica atributo da chave primária e FK indica chave estrangeira; dois atributos marcados com PK na mesma tabela formam uma chave primária composta.

## Referência

Elaborado pelo autor.

## Suporte

Tabela CLIENTE (PK = chave primária):

| cod_cliente (PK) | nome | telefones |
|---|---|---|
| 101 | Padaria Central | (21) 3333-1010, (21) 98888-2020 |
| 102 | Farmácia Bem-Estar | (21) 3444-5050 |
| 103 | Livraria Nova Página | (21) 3555-7070, (21) 97777-8080 |

Fonte: Elaborado pelo autor.

Descrição acessível: Tabela CLIENTE com três colunas (cod_cliente, chave primária; nome; telefones) e três registros. Registro 1: cod_cliente 101, nome Padaria Central, telefones (21) 3333-1010 e (21) 98888-2020, guardados juntos na mesma célula e separados por vírgula. Registro 2: cod_cliente 102, nome Farmácia Bem-Estar, telefones (21) 3444-5050. Registro 3: cod_cliente 103, nome Livraria Nova Página, telefones (21) 3555-7070 e (21) 97777-8080, guardados juntos na mesma célula e separados por vírgula.

## Comando

Qual organização de tabelas, com chaves primárias (PK) e estrangeiras (FK), coloca essa estrutura na Primeira Forma Normal (1FN)?

## Alternativas

a) CLIENTE(cod_cliente PK, nome); TELEFONE(cod_cliente PK FK, telefone PK)

b) CLIENTE(cod_cliente PK, nome); TELEFONE(cod_cliente PK FK, telefones)

c) CLIENTE(cod_cliente PK, nome, cod_telefone FK); TELEFONE(cod_telefone PK, telefone)

d) CLIENTE(cod_cliente PK, nome, telefones); TELEFONE(cod_cliente PK FK, telefone PK)

## Gabarito

a

## Justificativas

a) Correta. A coluna telefones guarda vários valores na mesma célula, o que viola a 1FN, que exige valores atômicos. A solução leva cada telefone para uma linha da tabela TELEFONE, com chave primária composta por cod_cliente e telefone, e cod_cliente como chave estrangeira para CLIENTE. Assim, um cliente pode ter quantos telefones precisar, cada um em um registro próprio. Os estudantes que acertaram este item, provavelmente, são capazes de utilizar técnicas de modelagem e linguagem na manipulação de banco de dados, para realizar interação com banco de dados, por meio de normalização de dados.

b) Incorreta. O estudante pode ter escolhido esta alternativa pois separou os telefones em outra tabela, mas manteve a coluna telefones com a lista de números do cliente em um único registro, o que preserva o valor multivalorado que viola a 1FN.

c) Incorreta. O estudante pode ter escolhido esta alternativa pois criou a tabela TELEFONE, mas colocou a chave estrangeira em CLIENTE. Com cod_telefone FK em CLIENTE, cada cliente fica ligado a um único telefone, o que contraria a regra de negócio.

d) Incorreta. O estudante pode ter escolhido esta alternativa pois criou corretamente a tabela TELEFONE, mas manteve a coluna telefones em CLIENTE, conservando o valor multivalorado e duplicando os dados de contato.
