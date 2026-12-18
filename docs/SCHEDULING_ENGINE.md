# Motor determinístico de escalas

Entrada: estabelecimento, horários de abertura/fechamento por dia, papéis, empregados, contrato e disponibilidade, cobertura mínima por faixa/função, período, conjunto de regras aprovadas. Saída: assignments por pessoa/dia/horário, diagnóstico e prova de restrições/versão normativa.

Aplicar hard constraints (jornada diária/semanal vigente, descansos, intervalos, folgas, disponibilidade, papéis, horários de cobertura e contratos aplicáveis) apenas com regras legalmente verificadas. Soft constraints: equilíbrio de finais de semana, preferência de folgas e estabilidade entre semanas. Permitir resolver sem coberturas inviáveis? Não: retornar `infeasible` e explicações; separar insuficiência de pessoal de conflito regulatório.

Testes: equipe 1–10 pessoas; loja aberta 5, 6 ou 7 dias; cruzamento de semana/mês; meses com feriados; intervalos e horário de fechamento; faltas; cobertura por função; conflitos entre normas coletivas; escala inviável; divisão equitativa de folgas; desempenho sob timeout. Uma escala visualmente bonita não é prova de conformidade.

API de solver proposta: input schema, `solver_status = feasible|infeasible|unknown`, `legal_validation = approved|inconclusive|blocked`, violations[], versioned_constraints[], assignments[]. `feasible` significa viabilidade matemática do modelo aplicado, não parecer jurídico.
