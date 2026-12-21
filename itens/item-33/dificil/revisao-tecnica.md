# Revisão técnica — item 33 (difícil)

Data: 2026-12-21
Revisor: Claude, na perspectiva do Revisor Técnico (agente_revisor_tecnico.md, pasta sisbia_saep). Falta a revisão do Gabriel.

Decisão: APROVADO — ENCAMINHAR AO REVISOR METODOLÓGICO

| Ponto | Esperado | Encontrado | Status | Correção sugerida |
|---|---|---|---|---|
| T1 Escopo e cruzamento | Cruzamento ativo, sem eletroeletrônica/IoT, sem linguagem ou marca | C4 × 1.1 × 10; pseudocódigo neutro ou SQL ANSI; nenhuma marca | OK | Nenhuma |
| T2 Prova real e gabarito | Gabarito único e irrefutável, identificadores iguais em todo o item | Executado em banco de teste com chaves estrangeiras ativas: a recusa CPF nulo, CPF repetido, salário zero e departamento inexistente, e aceita mesmo departamento e funcionário sem departamento. b aceita salário zero; c aceita CPF repetido e recusa mesmo departamento; d aceita CPF nulo e recusa funcionário sem departamento. | OK | Nenhuma |
| T3 Contexto e suporte | Dados completos, sem indução, suporte indispensável | Sem suporte; as regras do contexto bastam; mais de um candidato plausível | OK | Nenhuma |
| T4 Distratores | Incorretos, mesmo campo conceitual, erro real | Salário >= 0, UNIQUE trocado de coluna, NOT NULL trocado de coluna | OK | Nenhuma |
| T5 Justificativas | Raciocínio do gabarito e erro de cada distrator | Gabarito com raciocínio e fórmula da matriz; distratores com hipótese específica | OK | Nenhuma |
| T6 Tempo e dificuldade | ≤ 3 min; dificuldade Difícil coerente | ~3 min; vários dados e alternativas próximas | OK | Nenhuma |
| T7 Ineditismo e normas | Item inédito, sem propaganda | Texto e dados originais | OK | Nenhuma |
| Observação técnica | — | Alternativas longas (~185 caracteres); exigem leitura atenta, coerente com Difícil | Atenção | Aceitar ou ajustar na revisão do Gabriel |
