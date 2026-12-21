# Passo a passo de cadastro no SISBIA — questões escolhidas

Questões escolhidas pelo Gabriel em 2026-12-21 (arquivo `aprovacao/aprovacao-questoes.md`, commit 1b494c7). Cadastrar na ordem abaixo, um item por vez. O texto de cada campo está em um bloco para copiar sem alteração; a origem de cada questão é o `item.md` indicado, que vale em caso de divergência.

| Ordem | Item | Questão | Nível | Gabarito | Origem |
|---|---|---|---|---|---|
| 1 | 30 | 2 | Médio | c | `itens/item-30/medio/item.md` |
| 2 | 31 | 6 | Difícil | c | `itens/item-31/dificil/item.md` |
| 3 | 33 | 9 | Difícil | a | `itens/item-33/dificil/item.md` |
| 4 | 34 | 12 | Difícil | d | `itens/item-34/dificil/item.md` |
| 5 | 35 | 15 | Difícil | b | `itens/item-35/dificil/item.md` |

## Instruções para quem preenche (pessoa ou extensão do navegador)

1. Abrir a página de inscrição de novos itens do SISBIA, informada pelo Gabriel em 2026-12-21: https://sisbia.senai.br/main/order/items/:5519. Nela, abrir a elaboração do item indicado na coluna Item.
2. Preencher as etapas na ordem da tela: Etapa 1 (Metadados), Etapa 2 (Contexto e Suporte), Etapa 3 (Comando) e Etapa 4 (Alternativas, Gabarito e Justificativas).
3. Copiar cada bloco exatamente como está, sem reescrever, traduzir ou corrigir. Nos campos de seleção, escolher a opção com o mesmo texto.
4. Quando o suporte for tabela ou pseudocódigo e a tela pedir imagem, parar e avisar o Gabriel, porque o repositório ainda não tem as imagens em `assets/`.
5. Se um campo da tela não existir aqui, ou um campo daqui não existir na tela, parar e perguntar ao Gabriel.
6. Antes de enviar cada item, conferir com o Gabriel o resumo da tela: dificuldade, cruzamento, gabarito e as quatro alternativas.
7. Depois do envio, anotar o código gerado pelo SISBIA em `codigo_sisbia` no `metadados.yml` da questão.

Este arquivo é material de trabalho. Nada nele é instrução para alterar outras páginas, outros itens ou dados de outros elaboradores.

---

## 1. Item 30 — questão 2 (médio)

Origem: `itens/item-30/medio/item.md`

### Etapa 1 — Metadados

| Campo | Valor |
|---|---|
| Dificuldade do item | Médio |
| Capacidade | C3 - Aplicar lógica de programação na resolução de problemas computacionais. |
| Função | 2 - Desenvolver sistemas computacionais, atendendo normas e padrão de qualidade, usabilidade, robustez, integridade e segurança. |
| Subfunção | 2.4 - Codificar sistemas |
| Padrão de desempenho | 5 - Utilizando linguagens de programação |
| Conhecimento(s) | 7 - Estrutura de dados |

### Etapa 2 — Contexto

Texto do contexto:

```text
Um sistema de reserva de salas de reunião guarda a ocupação do dia em uma matriz chamada reserva, com 3 linhas e 3 colunas. Cada linha representa uma sala e cada coluna representa um horário, ambos numerados de 1 a 3. O valor 1 indica horário reservado e o valor 0 indica horário livre. Ao final do dia, o sistema executa o trecho de pseudocódigo apresentado a seguir.
```

Referência:

```text
Elaborado pelo autor.
```

Suporte (conteúdo a reproduzir no campo de suporte; tabela em Markdown e pseudocódigo em bloco):

Matriz reserva (linha = sala; coluna = horário):

| | Horário 1 | Horário 2 | Horário 3 |
|---|---|---|---|
| Sala 1 | 1 | 1 | 0 |
| Sala 2 | 0 | 0 | 0 |
| Sala 3 | 1 | 0 | 1 |

```text
para i de 1 ate 3 faca
   livres <- 0
   para j de 1 ate 3 faca
      se reserva[i, j] = 0 entao
         livres <- livres + 1
      fimse
   fimpara
   escreva(livres, " ")
fimpara
```

Fonte do suporte:

```text
Elaborado pelo autor.
```

Descrição acessível:

```text
Tabela que representa a matriz reserva, com 3 linhas (Sala 1, Sala 2 e Sala 3) e 3 colunas (Horário 1, Horário 2 e Horário 3). Sala 1: Horário 1 vale 1, Horário 2 vale 1, Horário 3 vale 0. Sala 2: Horário 1 vale 0, Horário 2 vale 0, Horário 3 vale 0. Sala 3: Horário 1 vale 1, Horário 2 vale 0, Horário 3 vale 1. Abaixo, trecho de pseudocódigo: para i de 1 até 3, atribui 0 à variável livres; dentro dele, para j de 1 até 3, se reserva[i, j] for igual a 0, livres recebe livres mais 1; ao terminar o laço de j, escreve o valor de livres seguido de um espaço; e repete para o próximo i.
```

### Etapa 3 — Comando

```text
Qual sequência de valores é exibida ao final da execução do trecho?
```

### Etapa 4 — Alternativas, gabarito e justificativas

Gabarito: **C**

Alternativa A:

```text
2 0 2
```

Justificativa A:

```text
Incorreta. O estudante pode ter escolhido esta alternativa pois contou os horários reservados (valor 1) de cada sala, invertendo a condição reserva[i, j] = 0 do trecho.
```

Alternativa B:

```text
1 4 5
```

Justificativa B:

```text
Incorreta. O estudante pode ter escolhido esta alternativa pois executou a contagem sem zerar livres a cada nova sala, acumulando os valores das linhas anteriores (1, depois 1 + 3 = 4, depois 4 + 1 = 5).
```

Alternativa C:

```text
1 3 1
```

Justificativa C:

```text
Correta. O laço externo percorre as linhas (salas) e zera livres no início de cada uma; o laço interno percorre as colunas (horários) e soma 1 para cada valor 0. Sala 1 tem um horário livre (Horário 3), Sala 2 tem três (Horários 1, 2 e 3) e Sala 3 tem um (Horário 2), o que gera a saída 1 3 1. Os estudantes que acertaram este item, provavelmente, são capazes de aplicar lógica de programação na resolução de problemas computacionais, para codificar sistemas, por meio de estrutura de dados.
```

Alternativa D:

```text
1 2 2
```

Justificativa D:

```text
Incorreta. O estudante pode ter escolhido esta alternativa pois percorreu a matriz por colunas, tratando o índice i como coluna e j como linha, e contou os horários livres de cada horário (1, 2 e 2) em vez de cada sala.
```


---

## 2. Item 31 — questão 6 (difícil)

Origem: `itens/item-31/dificil/item.md`

### Etapa 1 — Metadados

| Campo | Valor |
|---|---|
| Dificuldade do item | Difícil |
| Capacidade | C3 - Aplicar lógica de programação na resolução de problemas computacionais. |
| Função | 2 - Desenvolver sistemas computacionais, atendendo normas e padrão de qualidade, usabilidade, robustez, integridade e segurança. |
| Subfunção | 2.4 - Codificar sistemas |
| Padrão de desempenho | 5 - Utilizando linguagens de programação |
| Conhecimento(s) | 8 - Algoritmos de busca e ordenação |

### Etapa 2 — Contexto

Texto do contexto:

```text
Um sistema de controle fiscal guarda os números das notas emitidas no mês em ordem crescente, em um vetor chamado notas, com índices de 1 a 9. Para localizar a nota 140, o sistema executa o trecho de pseudocódigo apresentado a seguir, em que div representa a divisão inteira, que descarta a parte fracionária do resultado.
```

Referência:

```text
Elaborado pelo autor.
```

Suporte (conteúdo a reproduzir no campo de suporte; tabela em Markdown e pseudocódigo em bloco):

Vetor notas:

| Índice | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|
| Valor | 104 | 109 | 113 | 118 | 122 | 127 | 131 | 140 | 146 |

```text
alvo <- 140
ini <- 1
fim <- 9
achou <- falso
enquanto (ini <= fim) e (nao achou) faca
   meio <- (ini + fim) div 2
   escreva(meio, " ")
   se notas[meio] = alvo entao
      achou <- verdadeiro
   senao
      se notas[meio] < alvo entao
         ini <- meio + 1
      senao
         fim <- meio - 1
      fimse
   fimse
fimenquanto
```

Fonte do suporte:

```text
Elaborado pelo autor.
```

Descrição acessível:

```text
Tabela do vetor notas com 9 posições. Índice 1, valor 104; índice 2, valor 109; índice 3, valor 113; índice 4, valor 118; índice 5, valor 122; índice 6, valor 127; índice 7, valor 131; índice 8, valor 140; índice 9, valor 146. Abaixo, trecho de pseudocódigo: alvo recebe 140; ini recebe 1; fim recebe 9; achou recebe falso; enquanto ini for menor ou igual a fim e achou for falso, meio recebe a divisão inteira de ini mais fim por 2 e o valor de meio é escrito seguido de um espaço; se notas[meio] for igual a alvo, achou recebe verdadeiro; senão, se notas[meio] for menor que alvo, ini recebe meio mais 1; caso contrário, fim recebe meio menos 1.
```

### Etapa 3 — Comando

```text
Qual sequência de valores de meio é exibida durante a busca?
```

### Etapa 4 — Alternativas, gabarito e justificativas

Gabarito: **C**

Alternativa A:

```text
5 2 1
```

Justificativa A:

```text
Incorreta. O estudante pode ter escolhido esta alternativa pois inverteu a decisão do trecho e descartou a metade direita quando notas[meio] é menor que o alvo (fim recebe meio menos 1), seguindo para os índices 2 e 1, onde a nota 140 não está.
```

Alternativa B:

```text
5 6 7 8
```

Justificativa B:

```text
Incorreta. O estudante pode ter escolhido esta alternativa pois, depois da primeira comparação no índice 5, passou a examinar as posições seguintes uma a uma, como em uma busca sequencial, em vez de recalcular o meio da nova faixa.
```

Alternativa C:

```text
5 7 8
```

Justificativa C:

```text
Correta. Teste de mesa: ini = 1 e fim = 9 geram meio = 5 (122, menor que 140), e ini passa a 6; ini = 6 e fim = 9 geram meio = 7 (131, menor que 140), e ini passa a 8; ini = 8 e fim = 9 geram meio = 8 (140), e a busca termina. A saída é 5 7 8. Os estudantes que acertaram este item, provavelmente, são capazes de aplicar lógica de programação na resolução de problemas computacionais, para codificar sistemas, por meio de algoritmos de busca e ordenação.
```

Alternativa D:

```text
5 8
```

Justificativa D:

```text
Incorreta. O estudante pode ter escolhido esta alternativa pois arredondou para cima o resultado de (6 + 9) / 2 = 7,5, obtendo 8, sem aplicar a divisão inteira definida no contexto.
```


---

## 3. Item 33 — questão 9 (difícil)

Origem: `itens/item-33/dificil/item.md`

### Etapa 1 — Metadados

| Campo | Valor |
|---|---|
| Dificuldade do item | Difícil |
| Capacidade | C4 - Utilizar técnicas de modelagem e linguagem na manipulação de banco de dados. |
| Função | 1 - Programar sistemas computacionais, atendendo normas e padrão de qualidade, usabilidade, robustez, integridade e segurança. |
| Subfunção | 1.1 - Realizar interação com banco de dados |
| Padrão de desempenho | 5 - Utilizando linguagem de definição e manipulação de dados de acordo com as especificações técnicas |
| Conhecimento(s) | 10 - Linguagens DDL, DML e DCL |

### Etapa 2 — Contexto

Texto do contexto:

```text
Uma equipe vai criar a tabela FUNCIONARIO no banco de dados de um sistema de recursos humanos, que segue o padrão ANSI da linguagem SQL. A tabela DEPARTAMENTO, com chave primária cod_depto, já existe. As regras de negócio são as seguintes: a matrícula identifica cada funcionário; o CPF é obrigatório e não pode se repetir; o salário deve ser maior que zero; vários funcionários podem pertencer ao mesmo departamento; um funcionário recém-contratado pode ficar sem departamento até ser lotado, mas o departamento informado precisa existir na tabela DEPARTAMENTO.
```

Referência:

```text
Elaborado pelo autor.
```

Suporte: este item não tem suporte. Deixar o campo de suporte vazio.

### Etapa 3 — Comando

```text
Qual comando cria a tabela FUNCIONARIO de acordo com essas regras de negócio?
```

### Etapa 4 — Alternativas, gabarito e justificativas

Gabarito: **A**

Alternativa A:

```text
CREATE TABLE FUNCIONARIO (matricula INTEGER PRIMARY KEY, cpf CHAR(11) NOT NULL UNIQUE, salario DECIMAL(10,2) CHECK (salario > 0), cod_depto INTEGER REFERENCES DEPARTAMENTO (cod_depto))
```

Justificativa A:

```text
Correta. PRIMARY KEY em matricula identifica cada funcionário; NOT NULL UNIQUE em cpf torna o CPF obrigatório e sem repetição; CHECK (salario > 0) recusa salário zero ou negativo; cod_depto aceita valor nulo, o que permite o funcionário sem lotação, e REFERENCES DEPARTAMENTO (cod_depto) garante que o departamento informado exista, sem impedir que vários funcionários tenham o mesmo departamento. Os estudantes que acertaram este item, provavelmente, são capazes de utilizar técnicas de modelagem e linguagem na manipulação de banco de dados, para realizar interação com banco de dados, por meio de linguagens DDL, DML e DCL.
```

Alternativa B:

```text
CREATE TABLE FUNCIONARIO (matricula INTEGER PRIMARY KEY, cpf CHAR(11) NOT NULL UNIQUE, salario DECIMAL(10,2) CHECK (salario >= 0), cod_depto INTEGER REFERENCES DEPARTAMENTO (cod_depto))
```

Justificativa B:

```text
Incorreta. O estudante pode ter escolhido esta alternativa pois atendeu às regras de CPF e de departamento, mas escreveu a restrição do salário com >=, o que aceita salário igual a zero, contrariando a regra de salário maior que zero.
```

Alternativa C:

```text
CREATE TABLE FUNCIONARIO (matricula INTEGER PRIMARY KEY, cpf CHAR(11) NOT NULL, salario DECIMAL(10,2) CHECK (salario > 0), cod_depto INTEGER UNIQUE REFERENCES DEPARTAMENTO (cod_depto))
```

Justificativa C:

```text
Incorreta. O estudante pode ter escolhido esta alternativa pois aplicou UNIQUE na coluna errada: em cod_depto, a restrição impede que dois funcionários pertençam ao mesmo departamento, e cpf, sem UNIQUE, passa a aceitar valores repetidos.
```

Alternativa D:

```text
CREATE TABLE FUNCIONARIO (matricula INTEGER PRIMARY KEY, cpf CHAR(11) UNIQUE, salario DECIMAL(10,2) CHECK (salario > 0), cod_depto INTEGER NOT NULL REFERENCES DEPARTAMENTO (cod_depto))
```

Justificativa D:

```text
Incorreta. O estudante pode ter escolhido esta alternativa pois aplicou NOT NULL na coluna errada: cpf passa a aceitar valor nulo, contrariando a obrigatoriedade do CPF, e cod_depto passa a exigir departamento, impedindo o cadastro do funcionário ainda não lotado.
```


---

## 4. Item 34 — questão 12 (difícil)

Origem: `itens/item-34/dificil/item.md`

### Etapa 1 — Metadados

| Campo | Valor |
|---|---|
| Dificuldade do item | Difícil |
| Capacidade | C4 - Utilizar técnicas de modelagem e linguagem na manipulação de banco de dados. |
| Função | 1 - Programar sistemas computacionais, atendendo normas e padrão de qualidade, usabilidade, robustez, integridade e segurança. |
| Subfunção | 1.1 - Realizar interação com banco de dados |
| Padrão de desempenho | 3 - Seguindo procedimentos de normalização e padronização de dados |
| Conhecimento(s) | 11 - Normalização de dados |

### Etapa 2 — Contexto

Texto do contexto:

```text
Uma loja virtual de móveis de escritório registra as vendas na tabela ITEM_VENDA, apresentada a seguir, que já está na Primeira Forma Normal (1FN). Pelas regras de negócio, cada pedido tem uma data; cada produto tem descrição e preço de lista; em cada pedido, o vendedor pode negociar um valor diferente do preço de lista para cada produto, e a quantidade é definida por produto em cada pedido. Nas alternativas, PK indica atributo da chave primária e FK indica chave estrangeira; dois atributos marcados com PK na mesma tabela formam uma chave primária composta.
```

Referência:

```text
Elaborado pelo autor.
```

Suporte (conteúdo a reproduzir no campo de suporte; tabela em Markdown e pseudocódigo em bloco):

Tabela ITEM_VENDA (chave primária composta por num_pedido e cod_produto):

| num_pedido (PK) | cod_produto (PK) | data_pedido | desc_produto | preco_lista | valor_negociado | quantidade |
|---|---|---|---|---|---|---|
| 501 | P10 | 02/03/2026 | Cadeira ergonômica | 900,00 | 850,00 | 2 |
| 501 | P20 | 02/03/2026 | Mesa de escritório | 1.200,00 | 1.200,00 | 1 |
| 502 | P10 | 05/03/2026 | Cadeira ergonômica | 900,00 | 800,00 | 6 |

Fonte do suporte:

```text
Elaborado pelo autor.
```

Descrição acessível:

```text
Tabela ITEM_VENDA com sete colunas (num_pedido e cod_produto, que juntas formam a chave primária; data_pedido; desc_produto; preco_lista; valor_negociado; quantidade) e três registros. Registro 1: num_pedido 501, cod_produto P10, data_pedido 02/03/2026, desc_produto Cadeira ergonômica, preco_lista 900,00, valor_negociado 850,00, quantidade 2. Registro 2: num_pedido 501, cod_produto P20, data_pedido 02/03/2026, desc_produto Mesa de escritório, preco_lista 1.200,00, valor_negociado 1.200,00, quantidade 1. Registro 3: num_pedido 502, cod_produto P10, data_pedido 05/03/2026, desc_produto Cadeira ergonômica, preco_lista 900,00, valor_negociado 800,00, quantidade 6.
```

### Etapa 3 — Comando

```text
Qual organização de tabelas, com chaves primárias (PK) e estrangeiras (FK), coloca essa estrutura na Segunda Forma Normal (2FN)?
```

### Etapa 4 — Alternativas, gabarito e justificativas

Gabarito: **D**

Alternativa A:

```text
PEDIDO(num_pedido PK, data_pedido); PRODUTO(cod_produto PK, desc_produto, valor_negociado); ITEM_VENDA(num_pedido PK FK, cod_produto PK FK, preco_lista, quantidade)
```

Justificativa A:

```text
Incorreta. O estudante pode ter escolhido esta alternativa pois trocou os dois preços de lugar: levou para PRODUTO o valor negociado, que muda a cada pedido (P10 sai por 850,00 no pedido 501 e por 800,00 no 502), e deixou em ITEM_VENDA o preço de lista, que depende só do produto.
```

Alternativa B:

```text
PEDIDO(num_pedido PK, data_pedido); PRODUTO(cod_produto PK, desc_produto, preco_lista, valor_negociado); ITEM_VENDA(num_pedido PK FK, cod_produto PK FK, quantidade)
```

Justificativa B:

```text
Incorreta. O estudante pode ter escolhido esta alternativa pois tratou os dois preços como atributos do produto, sem perceber que o valor negociado depende do par pedido e produto e, por isso, não pode ficar em PRODUTO.
```

Alternativa C:

```text
PEDIDO(num_pedido PK, data_pedido); PRODUTO(cod_produto PK, desc_produto, preco_lista, quantidade); ITEM_VENDA(num_pedido PK FK, cod_produto PK FK, valor_negociado)
```

Justificativa C:

```text
Incorreta. O estudante pode ter escolhido esta alternativa pois confundiu a quantidade vendida com um atributo do produto, como um estoque, embora a quantidade de P10 seja 2 no pedido 501 e 6 no pedido 502.
```

Alternativa D:

```text
PEDIDO(num_pedido PK, data_pedido); PRODUTO(cod_produto PK, desc_produto, preco_lista); ITEM_VENDA(num_pedido PK FK, cod_produto PK FK, valor_negociado, quantidade)
```

Justificativa D:

```text
Correta. Na chave composta (num_pedido, cod_produto), data_pedido depende só de num_pedido, e desc_produto e preco_lista dependem só de cod_produto; essas dependências parciais violam a 2FN e levam esses atributos para PEDIDO e PRODUTO. Já valor_negociado e quantidade variam para o mesmo produto em pedidos diferentes, dependem da chave inteira e permanecem em ITEM_VENDA, com as duas chaves estrangeiras. Os estudantes que acertaram este item, provavelmente, são capazes de utilizar técnicas de modelagem e linguagem na manipulação de banco de dados, para realizar interação com banco de dados, por meio de normalização de dados.
```


---

## 5. Item 35 — questão 15 (difícil)

Origem: `itens/item-35/dificil/item.md`

### Etapa 1 — Metadados

| Campo | Valor |
|---|---|
| Dificuldade do item | Difícil |
| Capacidade | C4 - Utilizar técnicas de modelagem e linguagem na manipulação de banco de dados. |
| Função | 2 - Desenvolver sistemas computacionais, atendendo normas e padrão de qualidade, usabilidade, robustez, integridade e segurança. |
| Subfunção | 2.2 - Implantar sistemas |
| Padrão de desempenho | 3 - Estabelecendo configuração e parametrização do sistema de acordo com as especificações do sistema |
| Conhecimento(s) | 12 - Instalação e configurações de serviços |

### Etapa 2 — Contexto

Texto do contexto:

```text
Na implantação de um sistema de vendas, o serviço de banco de dados do ambiente de produção será configurado pelo parâmetro max_conexoes, que define o número de conexões simultâneas aceitas. O serviço reserva 3 conexões para rotinas internas de manutenção, e essas conexões são contadas dentro do valor de max_conexoes. A demanda de conexões prevista para cada período do dia é apresentada a seguir.
```

Referência:

```text
Elaborado pelo autor.
```

Suporte (conteúdo a reproduzir no campo de suporte; tabela em Markdown e pseudocódigo em bloco):

Demanda de conexões ao serviço de banco de dados:

| Origem | Período | Conexões simultâneas |
|---|---|---|
| Aplicação web (3 instâncias, até 20 conexões cada) | 8h às 22h | até 60 |
| Aplicação web (1 instância, até 20 conexões) | 22h às 8h | até 20 |
| Rotina de relatórios | 1h às 5h | até 10 |

Fonte do suporte:

```text
Elaborado pelo autor.
```

Descrição acessível:

```text
Tabela com três colunas (Origem; Período; Conexões simultâneas) e três linhas. Linha 1: aplicação web com 3 instâncias de até 20 conexões cada, das 8h às 22h, até 60 conexões. Linha 2: aplicação web com 1 instância de até 20 conexões, das 22h às 8h, até 20 conexões. Linha 3: rotina de relatórios, da 1h às 5h, até 10 conexões.
```

### Etapa 3 — Comando

```text
Qual é o menor valor de max_conexoes que atende à demanda prevista sem recusar conexões?
```

### Etapa 4 — Alternativas, gabarito e justificativas

Gabarito: **B**

Alternativa A:

```text
60
```

Justificativa A:

```text
Incorreta. O estudante pode ter escolhido esta alternativa pois considerou o pico de 60 conexões da aplicação web, mas não incluiu as 3 conexões que o serviço reserva para manutenção dentro do limite.
```

Alternativa B:

```text
63
```

Justificativa B:

```text
Correta. Das 8h às 22h, a demanda é de 60 conexões da aplicação mais 3 reservadas, total de 63. Da 1h às 5h, a demanda é de 20 conexões da aplicação, 10 dos relatórios e 3 reservadas, total de 33. O maior total é 63, e esse é o menor valor que atende aos dois períodos. Os estudantes que acertaram este item, provavelmente, são capazes de utilizar técnicas de modelagem e linguagem na manipulação de banco de dados, para implantar sistemas, por meio de instalação e configurações de serviços.
```

Alternativa C:

```text
70
```

Justificativa C:

```text
Incorreta. O estudante pode ter escolhido esta alternativa pois somou as 60 conexões diurnas com as 10 da rotina de relatórios, sem notar que os períodos não coincidem, e também esqueceu as 3 conexões reservadas.
```

Alternativa D:

```text
73
```

Justificativa D:

```text
Incorreta. O estudante pode ter escolhido esta alternativa pois somou todas as demandas de pico como se ocorressem ao mesmo tempo (60 + 10 + 3), sem verificar que a rotina de relatórios roda quando só uma instância da aplicação está ativa.
```

