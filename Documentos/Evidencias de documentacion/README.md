# LUM Natural Care — Repositorio de Documentación y Evidencias

Repositorio centralizado de documentación técnica, arquitectura, seguridad, auditoría, pruebas, operación y gestión del sistema integrado CRM + ERP de **LUM Natural Care** (Proyecto Capstone — Ingeniería en Informática, Duoc UC).

## Estructura del Repositorio

- **[`docs/`](docs/README.md):** Índice técnico completo organizado por disciplina:
  - `docs/architecture/`: Arquitectura del sistema, diagramas de flujo y modelo entidad-relación (26 tablas).
  - `docs/security/`: Política de desarrollo seguro, modelo de amenazas STRIDE, matriz OWASP/ISO 27001 y evidencias automatizadas (`sca-snyk-dependabot/`, `sast-sonarqube/`, `dast-owasp-zap/`, `secrets-gitleaks/`, `v1.0.0-mvp/`).
  - `docs/audit/`: Registro de auditoría y hardening, checklist de paso a producción, cumplimiento Ley 21.719 e Informe de Auditoría Técnica `LUM-QA-AUD-001` (Markdown y `.docx`).
  - `docs/qa/`: Plan de pruebas y evidencias (`jest/`, `k6/`, `grafana/`).
  - `docs/operations/`: Despliegue, entornos, runbook de incidentes y respaldos.
  - `docs/management/`: Backlog, ADRs y Wiki Ágil (`wiki/mvp/`).
- **[`.github/SECURITY.md`](.github/SECURITY.md):** Política oficial de divulgación y manejo de vulnerabilidades.
- **[`.markdownlint.json`](.markdownlint.json):** Reglas de estilo Markdown compartidas con `api` y `web`.

## Repositorios Relacionados

- **[Backend API (`lum-management-system/api`)](https://github.com/lum-management-system/api#readme):** NestJS 11 + Fastify 5 + Drizzle ORM + Supabase.
- **[Frontend Web (`lum-management-system/web`)](https://github.com/lum-management-system/web#readme):** React 19 + Vite 8 + TypeScript + Playwright.

## Sincronización Automática desde `api` y `web`

Los workflows de GitHub Actions de [`lum-management-system/api`](https://github.com/lum-management-system/api#readme) y [`lum-management-system/web`](https://github.com/lum-management-system/web#readme) sincronizan automáticamente sus reportes hacia este repositorio usando el secreto `DOCS_REPO_TOKEN`:

| Origen (Workflow) | Carpeta de destino en `documentacion` |
| --- | --- |
| `api` — Jest (`ci.yml`) | `docs/qa/evidencias/jest/` |
| `api` — k6 local (`pnpm run test:k6`) | `docs/qa/evidencias/k6/` |
| `api` y `web` — Snyk + `pnpm audit` | `docs/security/evidencias/sca-snyk-dependabot/` |
| `api` y `web` — SonarCloud SAST | `docs/security/evidencias/sast-sonarqube/` |
| `api` y `web` — OWASP ZAP DAST | `docs/security/evidencias/dast-owasp-zap/` |
| `api` y `web` — Gitleaks Secretos | `docs/security/evidencias/secrets-gitleaks/` |

## Lineamientos de Trabajo

1. Mantener la documentación técnica en Markdown limpio (0 errores en `markdownlint`) y exportar los informes formales a `.docx` cuando corresponda.
2. Utilizar prefijo de fecha ISO (`YYYY-MM-DD_<repo>_<herramienta>.<ext>`) para evidencias históricas puntuales.
3. Este repositorio se mantiene desacoplado de los repositorios de código fuente ([`lum-management-system/api`](https://github.com/lum-management-system/api#readme) y [`lum-management-system/web`](https://github.com/lum-management-system/web#readme)).
