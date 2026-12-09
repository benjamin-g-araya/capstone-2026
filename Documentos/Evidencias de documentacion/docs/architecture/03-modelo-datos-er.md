# 03 — Modelo de Datos Entidad-Relación (26 Tablas)

Esquema consolidado oficial: `api/drizzle/supabase_prod_schema.sql` (`26` tablas en `public`, todas con RLS habilitado).

## Grupos de Tablas

- **Seguridad y Configuración:** `users`, `audit_logs`, `system_parameters`, `sales_channels`.
- **CRM Clientes:** `customers`, `customer_addresses`, `customer_channels`.
- **Inventario, Recetas, Kits y Lotes FEFO:** `product_categories`, `products`, `product_images`, `price_history`, `product_kit_items`, `product_batches`, `product_movements`, `supply_categories`, `supplies`, `supply_batches`, `supply_movements`, `product_recipes`, `pending_supply_adjustments`.
- **Ventas y Cotizaciones:** `quotes`, `quote_items`, `sales`, `sale_items`, `payments`.
- **Postventa:** `follow_ups`.
