# Arquitetura proposta (não provisionada)

Web: Next.js/TypeScript, Tailwind/shadcn; autenticação e dados: Supabase Auth/PostgreSQL/RLS; cálculo: Python FastAPI + OR-Tools CP-SAT; implantação: Render (avaliar custos); PDF: ReportLab; XLSX: OpenPyXL. Manter opção de rodar solver localmente no desenvolvimento. Antes de codificar, justificar custo/benefício de dividir web e motor em serviços separados.

Monorepo sugerido: apps/web, services/scheduler, supabase/migrations, tests, docs, handoff. APIs autenticadas /solve, /validate, /exports, com esquemas de entrada e saída versionados e limites. Escopos/tenant resolvidos no backend, nunca confiados ao cliente. Rate limit; timeouts do solver; validação de formatos; auditoria; logs sem PII.

Entidades: tenants, memberships, establishments, opening_hours, employee_profiles, employee_availability, coverage_requirements, rule_versions, collective_agreements, schedules, schedule_versions, assignments, validation_results, audit_events. RLS com testes multi-tenant e regras globais read-only. Publicação gera snapshot imutável de entradas, versão normativa, resultados e arquivo.

LGPD: minimização, política de retenção, exclusão/portabilidade, registro de acesso, segredo fora do código, backups e restauração testados. Sem deploy pago ou integração externa sem aprovação explícita.
