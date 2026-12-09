# Documentación del Sistema — LUM Natural Care (CRM + ERP)

Índice centralizado de arquitectura, seguridad, auditoría, pruebas, operación y gestión del proyecto.

## Estructura de carpetas (`/docs`)

```text
/docs/
├── README.md
├── architecture/
│   ├── 01-arquitectura-sistema.md
│   ├── 02-diagramas-flujo.md
│   ├── 03-modelo-datos-er.md
│   └── diagrams/                                    # Exportaciones PNG/SVG/Mermaid/DBDiagram
├── security/
│   ├── 01-politica-desarrollo-seguro.md
│   ├── 02-arquitectura-y-amenazas.md
│   ├── 03-matriz-cumplimiento-owasp-iso.md
│   └── evidencias/
│       ├── sast-sonarqube/                          # Análisis estático (SonarCloud) + latest-api/latest-web
│       ├── dast-owasp-zap/                          # Pruebas dinámicas (OWASP ZAP) + latest-api/latest-web
│       ├── sca-snyk-dependabot/                     # Dependencias (Snyk + pnpm audit) + latest-api/latest-web
│       ├── secrets-gitleaks/                        # Escaneo de secretos (Gitleaks CLI) + latest-api/latest-web
│       └── v1.0.0-mvp/
│           └── RESUMEN-EVIDENCIAS.md                # Consolidado de las 6 etapas del Release v1.0.0-mvp
├── audit/
│   ├── 01-registro-auditoria-cambios.md
│   ├── 02-checklist-paso-a-produccion.md
│   ├── 03-cumplimiento-ley-21719.md
│   ├── LUM-QA-AUD-001_Informe_Auditoria_Calidad_v1.1.md
│   └── LUM-QA-AUD-001_Informe_Auditoria_Calidad_v1.1.docx
├── qa/
│   ├── 01-plan-pruebas.md
│   └── evidencias/
│       ├── jest/                                    # Reportes JSON Jest sincronizados desde api CI
│       ├── k6/                                      # Resúmenes JSON y MD de pruebas de carga k6
│       └── grafana/                                 # Capturas del dashboard Prometheus + Grafana
├── operations/
│   ├── 01-despliegue-y-entornos.md
│   └── 02-runbook-incidentes-respaldos.md
└── management/
    ├── 01-backlog-y-sprints.md
    ├── 02-decisiones-arquitectura-adr.md
    ├── hu-32-a-36-azure-devops.csv
    └── wiki/
        └── mvp/
            ├── 01-resumen-sprints.md
            ├── 02-daily-meeting.md
            ├── 03-registro-impedimentos.md
            └── 04-eventos-clave.md
```

> **Política de seguridad (`SECURITY.md`):** ubicada en `.github/SECURITY.md` en cada repositorio ([`api`](https://github.com/lum-management-system/api/blob/main/.github/SECURITY.md), [`web`](https://github.com/lum-management-system/web/blob/main/.github/SECURITY.md) y [`documentacion`](../.github/SECURITY.md)) para mantener las raíces limpias y permitir su detección nativa en GitHub.

## Convención de nombres para evidencias

- **Evidencias fechadas:** `YYYY-MM-DD_<repo>_<herramienta>.<ext>` (ejemplo: `2026-12-02_api_k6-summary.json`).
- **Sincronización continua desde GitHub Actions (`DOCS_REPO_TOKEN`):** los workflows de `api` y `web` actualizan automáticamente las subcarpetas `latest-api/`, `latest-web/` y `docs/qa/evidencias/jest/`.
