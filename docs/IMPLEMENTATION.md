# Plano de execução por fases

## Fase 0 — Evidência normativa (bloqueante)
- Consultar atos oficiais específicos, distinguir lei vigente/proposta e investigar normas coletivas.
- Produzir matriz `docs/legal/rules-matrix.md` com URLs, datas, abrangência, testes de exemplo e lacunas.
- Registrar decisões legais pendentes. Nenhuma constante jurídica arbitrária no motor.
- Critério de aceite: relatório revisável e rastreável, com status 'não validado' onde couber.

## Fase 1 — Núcleo demonstrável
- Esquemas de dados e solver determinístico com regras de teste explicitamente fictícias.
- Cenários viáveis/inviáveis; testes de restrições e explicações de conflitos.

## Fase 2 — Experiência do comerciante
- Fluxo em 4 etapas, 1–10 funcionários, validação de entradas e prévia da escala.

## Fase 3 — Exportação
- PDF A4 e XLSX, versão e status de revisão visíveis, testes de impressão.

## Fase 4 — Segurança e persistência
- Auth, banco, RLS multi-tenant, histórico, auditoria e LGPD.

## Fase 5 — Regulação e piloto
- Pipeline de monitoramento com revisão humana, testes de regressão, piloto com pequenos comércios e aceite da proprietária antes de produção.

Cada fase: branch, testes documentados, PR, atualização de handoff/STATUS.md. Não gastar com serviços externos nem fazer deploy sem aprovação.
