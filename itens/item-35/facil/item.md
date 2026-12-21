# Item 35 — Fácil

## Frase de planejamento

Elaborar um item fácil para avaliar C4 (Utilizar técnicas de modelagem e linguagem na manipulação de banco de dados) para 2.2 (Implantar sistemas), padrão de desempenho 3 (Estabelecendo configuração e parametrização do sistema de acordo com as especificações do sistema), por meio do conhecimento 12 (Instalação e configurações de serviços).

## Contexto

Uma equipe está implantando um sistema de vendas. O serviço de banco de dados foi instalado em dois servidores, um no ambiente de homologação e outro no ambiente de produção, com os parâmetros apresentados a seguir. O arquivo de configuração da aplicação que será publicada em produção ainda contém os parâmetros de conexão usados nos testes de homologação.

## Referência

Elaborado pelo autor.

## Suporte

Parâmetros do serviço de banco de dados por ambiente:

| Ambiente | Endereço do servidor | Porta do serviço | Nome do banco |
|---|---|---|---|
| Homologação | 10.0.5.10 | 6100 | vendas_hml |
| Produção | 10.0.5.20 | 6200 | vendas_prod |

Fonte: Elaborado pelo autor.

Descrição acessível: Tabela com quatro colunas (Ambiente; Endereço do servidor; Porta do serviço; Nome do banco) e duas linhas. Linha 1: ambiente Homologação, endereço do servidor 10.0.5.10, porta do serviço 6100, nome do banco vendas_hml. Linha 2: ambiente Produção, endereço do servidor 10.0.5.20, porta do serviço 6200, nome do banco vendas_prod.

## Comando

Quais parâmetros de conexão devem constar no arquivo de configuração da aplicação publicada em produção?

## Alternativas

a) servidor=10.0.5.10; porta=6100; banco=vendas_hml

b) servidor=10.0.5.10; porta=6200; banco=vendas_prod

c) servidor=10.0.5.20; porta=6100; banco=vendas_prod

d) servidor=10.0.5.20; porta=6200; banco=vendas_prod

## Gabarito

d

## Justificativas

a) Incorreta. O estudante pode ter escolhido esta alternativa pois manteve no arquivo os parâmetros de homologação, considerando que a configuração validada nos testes vale também para o ambiente de produção.

b) Incorreta. O estudante pode ter escolhido esta alternativa pois atualizou a porta e o nome do banco para os valores de produção, mas manteve o endereço do servidor de homologação, o que faria a aplicação procurar o banco de produção no servidor errado.

c) Incorreta. O estudante pode ter escolhido esta alternativa pois atualizou o endereço do servidor e o nome do banco, mas manteve a porta de homologação, o que impede a conexão com o serviço de produção, que atende na porta 6200.

d) Correta. Para a aplicação em produção acessar o serviço de banco de dados correto, os três parâmetros de conexão precisam corresponder ao ambiente de produção: servidor 10.0.5.20, porta 6200 e banco vendas_prod. Os estudantes que acertaram este item, provavelmente, são capazes de utilizar técnicas de modelagem e linguagem na manipulação de banco de dados, para implantar sistemas, por meio de instalação e configurações de serviços.
