# Regras de elaboração extraídas das fontes

Resumo das regras de `prompt_saep_melhorado.md` (sisbia_saep, 2026-12-21), restrito aos cruzamentos dos itens do Gabriel. Este arquivo é referência, não regra acordada; regras confirmadas pelo Gabriel ficam em `.claude/memory/regras-acordadas.md`.

## Escopo

- Curso Técnico em Desenvolvimento de Sistemas, matriz SAEP 2021, sem Eletroeletrônica e sem IoT (C2, C5, subfunção 1.3 e conhecimentos 3, 4, 13, 14, 15 e 16 fora).
- Agnóstico de tecnologia: nenhuma linguagem, framework, SGBD comercial, IDE ou marca. Lógica em pseudocódigo neutro; banco de dados com modelagem neutra e SQL padrão ANSI genérico.
- Avaliação somativa de final de curso; item inédito, independente e respondível em até 3 minutos.
- C1 a C8 são capacidades da matriz. C3 e C4 têm nível cognitivo oficial Aplicar.

## Capacidades e cruzamentos dos itens do Gabriel

| Capacidade | Descrição | Subfunção | Conhecimentos válidos |
|---|---|---|---|
| C3 | Aplicar lógica de programação na resolução de problemas computacionais | 2.4 Codificar sistemas (F2) | 7, 8 |
| C4 | Utilizar técnicas de modelagem e linguagem na manipulação de banco de dados | 1.1 Realizar interação com banco de dados (F1) | 9, 10, 11 |
| C4 | idem | 2.2 Implantar sistemas (F2) | 12 |

## Padrões de desempenho

- 1.1: (1) características e funcionalidades do banco de dados; (2) procedimento de modelagem de dados; (3) normalização e padronização de dados; (4) preparação de ambiente (SGBD); (5) linguagem de definição e manipulação de dados.
- 2.2: (1) plano de implantação; (2) procedimentos de implantação (compatibilidade, instalação, migração de dados); (3) configuração e parametrização; (4) validação da implantação; (5) treinamento ao cliente/usuário; (6) documentação técnica de implantação.
- 2.4: (1) análise de requisitos conforme regra de negócio; (2) arquitetura de sistemas; (3) metodologia de desenvolvimento; (4) técnicas e métodos de desenvolvimento (boas práticas, depuração, versionamento, rastreabilidade); (5) linguagens de programação.

## Dificuldade

- Fácil: uma informação do contexto leva à resposta.
- Médio: relacionar duas ou mais informações do contexto ou do suporte.
- Difícil: analisar vários dados e decidir entre alternativas próximas e plausíveis, sem pegadinha.

## Contexto, suporte e comando

- Contexto: situação-problema real do trabalho técnico, neutra, curta, sem antecipar a tarefa e sem definição teórica. Com triagem de dados, pelo menos dois candidatos plausíveis.
- Suporte: indispensável, coerente com contexto e alternativas, com `Fonte:` e `Descrição acessível:`.
- Comando: pergunta direta com `?` ou frase incompleta sem ponto final. Teste de cobrir (contexto, comando, suporte) e teste anti verdadeiro/falso.
- Proibido no comando: "é correto afirmar", "assinale a alternativa", "qual das alternativas", "mais adequado", "melhor atende", termos negativos (NÃO, EXCETO, INCORRETA) e absolutos (sempre, nunca, todo, somente).

## Alternativas e justificativas

- 4 alternativas (a a d), um gabarito, três distratores plausíveis no mesmo campo conceitual.
- Sem "todas/nenhuma das anteriores", combinações (A e B, I e II), V/F ou alternativas negativas.
- Paralelismo, extensão parecida, ordenação lógica explícita e pontuação conforme o tipo de comando.
- Gabarito: raciocínio técnico e a frase "Os estudantes que acertaram este item, provavelmente, são capazes de [capacidade], para [subfunção], por meio de [conhecimento(s)]."
- Distratores: "Incorreta. O estudante pode ter escolhido esta alternativa pois..." com a hipótese de erro específica.
