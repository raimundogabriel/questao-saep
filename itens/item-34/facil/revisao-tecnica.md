# Revisão técnica — item 34 (fácil)

Data: 2026-12-21
Revisor: Claude, na perspectiva do Revisor Técnico (agente_revisor_tecnico.md, pasta sisbia_saep). Falta a revisão do Gabriel.

Decisão: APROVADO — ENCAMINHAR AO REVISOR METODOLÓGICO

| Ponto | Esperado | Encontrado | Status | Correção sugerida |
|---|---|---|---|---|
| T1 Escopo e cruzamento | Cruzamento ativo, sem eletroeletrônica/IoT, sem linguagem ou marca | C4 × 1.1 × 11; pseudocódigo neutro ou SQL ANSI; nenhuma marca | OK | Nenhuma |
| T2 Prova real e gabarito | Gabarito único e irrefutável, identificadores iguais em todo o item | Coluna telefones com lista viola a 1FN; TELEFONE(cod_cliente PK FK, telefone PK) dá um registro por telefone (a). | OK | Nenhuma |
| T3 Contexto e suporte | Dados completos, sem indução, suporte indispensável | Suporte indispensável: sem ele não há dados para resolver; mais de um candidato plausível | OK | Nenhuma |
| T4 Distratores | Incorretos, mesmo campo conceitual, erro real | Lista movida para outra tabela, FK no lado errado, lista mantida em CLIENTE | OK | Nenhuma |
| T5 Justificativas | Raciocínio do gabarito e erro de cada distrator | Gabarito com raciocínio e fórmula da matriz; distratores com hipótese específica | OK | Nenhuma |
| T6 Tempo e dificuldade | ≤ 3 min; dificuldade Fácil coerente | ~1 min; uma informação leva à resposta | OK | Nenhuma |
| T7 Ineditismo e normas | Item inédito, sem propaganda | Texto e dados originais | OK | Nenhuma |
| Observação técnica | — | Tema diferente do item 11 (3FN), que tem o mesmo cruzamento | OK | Nenhuma |
