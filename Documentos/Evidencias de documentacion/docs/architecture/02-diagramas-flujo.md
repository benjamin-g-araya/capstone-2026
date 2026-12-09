# 02 — Diagramas de Flujo Principales (ASCII)

## Flujo Cotización → Venta Pagada → Kardex FEFO → Postventa

```text
[Cotización PENDIENTE] --(Aceptar)--> [ACEPTADA] --(Confirmar Pago + Validación Stock)--> [PAGADA]
                                                                                              |
                                           +--------------------------------------------------+
                                           v                                                  v
                                  [sales + sale_items]                      [Descuento FEFO + Kits/Sets]
                                           |                                 (product_movements + batches)
                                           v
                                  [Seguimiento Postventa]
                                  (follow_ups + Resend)
```
