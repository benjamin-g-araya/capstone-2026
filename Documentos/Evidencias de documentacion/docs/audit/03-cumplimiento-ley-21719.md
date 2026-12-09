# 03 — Cumplimiento Ley N° 21.719 (Protección de Datos Personales)

## Controles Implementados

1. **Derecho al Olvido (Anonimización):** Acción irreversible en ficha de cliente que elimina PII en `customers` conservando integridad referencial y métricas agregadas de `sales`.
2. **Baja de comunicaciones (Opt-out):** Enlace público firmado con HMAC-SHA256 (`GET/POST /api/v1/post-sales/unsubscribe`, RFC 8058) que desactiva `accepts_marketing` y cancela recordatorios promocionales pendientes.
3. **Control de acceso:** Datos protegidos tras autenticación + MFA TOTP (`aal2`) y RLS activo en PostgreSQL.
