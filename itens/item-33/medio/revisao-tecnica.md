# Revisão técnica — item 33 (médio)

Data: 2026-12-21
Revisor: Claude, na perspectiva do Revisor Técnico (agente_revisor_tecnico.md, pasta sisbia_saep). Falta a revisão do Gabriel.

Decisão: APROVADO — ENCAMINHAR AO REVISOR METODOLÓGICO

| Ponto | Esperado | Encontrado | Status | Correção sugerida |
|---|---|---|---|---|
| T1 Escopo e cruzamento | Cruzamento ativo, sem eletroeletrônica/IoT, sem linguagem ou marca | C4 × 1.1 × 10; pseudocódigo neutro ou SQL ANSI; nenhuma marca | OK | Nenhuma |
| T2 Prova real e gabarito | Gabarito único e irrefutável, identificadores iguais em todo o item | Executado em banco de teste: b altera só o serviço 1 (180.00 → 198.00); a → 18.00; c altera 1, 2 e 3; d → 190.00. | OK | Nenhuma |
| T3 Contexto e suporte | Dados completos, sem indução, suporte indispensável | Suporte indispensável: sem ele não há dados para resolver; mais de um candidato plausível | OK | Nenhuma |
| T4 Distratores | Incorretos, mesmo campo conceitual, erro real | Fator 0.10, OR no lugar de AND, acréscimo fixo de 10 | OK | Nenhuma |
| T5 Justificativas | Raciocínio do gabarito e erro de cada distrator | Gabarito com raciocínio e fórmula da matriz; distratores com hipótese específica | OK | Nenhuma |
| T6 Tempo e dificuldade | ≤ 3 min; dificuldade Médio coerente | ~2 min; relaciona duas ou mais informações | OK | Nenhuma |
| T7 Ineditismo e normas | Item inédito, sem propaganda | Texto e dados originais | OK | Nenhuma |
| Observação técnica | — | Ponto decimal em SQL e vírgula em R$ no contexto: convenções distintas, mas universais | OK | Nenhuma |
