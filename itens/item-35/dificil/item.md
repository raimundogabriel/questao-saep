# Item 35 — Difícil

## Frase de planejamento

Elaborar um item difícil para avaliar C4 (Utilizar técnicas de modelagem e linguagem na manipulação de banco de dados) para 2.2 (Implantar sistemas), padrão de desempenho 3 (Estabelecendo configuração e parametrização do sistema de acordo com as especificações do sistema), por meio do conhecimento 12 (Instalação e configurações de serviços).

## Contexto

Na implantação de um sistema de vendas, o serviço de banco de dados do ambiente de produção será configurado pelo parâmetro max_conexoes, que define o número de conexões simultâneas aceitas. O serviço reserva 3 conexões para rotinas internas de manutenção, e essas conexões são contadas dentro do valor de max_conexoes. A demanda de conexões prevista para cada período do dia é apresentada a seguir.

## Referência

Elaborado pelo autor.

## Suporte

Demanda de conexões ao serviço de banco de dados:

| Origem | Período | Conexões simultâneas |
|---|---|---|
| Aplicação web (3 instâncias, até 20 conexões cada) | 8h às 22h | até 60 |
| Aplicação web (1 instância, até 20 conexões) | 22h às 8h | até 20 |
| Rotina de relatórios | 1h às 5h | até 10 |

Fonte: Elaborado pelo autor.

Descrição acessível: Tabela com três colunas (Origem; Período; Conexões simultâneas) e três linhas. Linha 1: aplicação web com 3 instâncias de até 20 conexões cada, das 8h às 22h, até 60 conexões. Linha 2: aplicação web com 1 instância de até 20 conexões, das 22h às 8h, até 20 conexões. Linha 3: rotina de relatórios, da 1h às 5h, até 10 conexões.

## Comando

Qual é o menor valor de max_conexoes que atende à demanda prevista sem recusar conexões?

## Alternativas

a) 60

b) 63

c) 70

d) 73

## Gabarito

b

## Justificativas

a) Incorreta. O estudante pode ter escolhido esta alternativa pois considerou o pico de 60 conexões da aplicação web, mas não incluiu as 3 conexões que o serviço reserva para manutenção dentro do limite.

b) Correta. Das 8h às 22h, a demanda é de 60 conexões da aplicação mais 3 reservadas, total de 63. Da 1h às 5h, a demanda é de 20 conexões da aplicação, 10 dos relatórios e 3 reservadas, total de 33. O maior total é 63, e esse é o menor valor que atende aos dois períodos. Os estudantes que acertaram este item, provavelmente, são capazes de utilizar técnicas de modelagem e linguagem na manipulação de banco de dados, para implantar sistemas, por meio de instalação e configurações de serviços.

c) Incorreta. O estudante pode ter escolhido esta alternativa pois somou as 60 conexões diurnas com as 10 da rotina de relatórios, sem notar que os períodos não coincidem, e também esqueceu as 3 conexões reservadas.

d) Incorreta. O estudante pode ter escolhido esta alternativa pois somou todas as demandas de pico como se ocorressem ao mesmo tempo (60 + 10 + 3), sem verificar que a rotina de relatórios roda quando só uma instância da aplicação está ativa.
