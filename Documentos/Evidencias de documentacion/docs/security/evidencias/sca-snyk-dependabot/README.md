# Evidencias SCA — Snyk / pnpm audit / SonarCloud SCA

Esta carpeta almacena los reportes de vulnerabilidades en dependencias de los repositorios `api` y `web`.

> **Nota de herramientas:** El escaneo SCA activo se realiza mediante **Snyk + `pnpm audit` + SonarCloud SCA** (ambos repositorios en `0` vulnerabilidades tras la migración de `api` a NestJS 11 + Fastify 5 y los overrides de seguridad en `pnpm-workspace.yaml`). Dependabot fue retirado para evitar alertas y ramas duplicadas.

## Cómo se sincronizan los reportes

### Opción 1 — Sincronización automática desde GitHub Actions (Activa)

Los workflows `.github/workflows/security-release-evidence.yml` de `api` y `web` ejecutan Snyk y `pnpm audit` y, utilizando el secreto `DOCS_REPO_TOKEN`, copian y hacen commit automático de los reportes en:

- `latest-api/` (`api-pnpm-audit.json`, `api-snyk-sca.json`, `api-snyk-sca.sarif`, `api-snyk-code.json`, `api-snyk-code.sarif`)
- `latest-web/` (`web-pnpm-audit.json`, `web-snyk-sca.json`, `web-snyk-sca.sarif`, `web-snyk-code.json`, `web-snyk-code.sarif`)

### Opción 2 — Exportación manual fechada desde terminal

```powershell
# Desde api/
pnpm audit --json > ../documentos/docs/security/evidencias/sca-snyk-dependabot/2026-12-02_api_pnpm-audit.json

# Desde web/
pnpm audit --json > ../documentos/docs/security/evidencias/sca-snyk-dependabot/2026-12-02_web_pnpm-audit.json

# Con Snyk CLI (opcional)
snyk test --json > ../documentos/docs/security/evidencias/sca-snyk-dependabot/2026-12-02_api_snyk.json
```

## Enlaces directos a paneles de seguridad

- `api`: [GitHub Security — api](https://github.com/lum-management-system/api/security)
- `web`: [GitHub Security — web](https://github.com/lum-management-system/web/security)
