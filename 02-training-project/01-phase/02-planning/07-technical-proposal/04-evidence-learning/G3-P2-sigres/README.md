# Guía 3 - Producto 2 SIGRES

## 1. Información general

- Proyecto: SIGRES
- Ficha: 3413974
- Competencia: 220501094
- Variante: B
- Usuarios: 120 totales y 30 concurrentes
- Sedes: 2
- Disponibilidad: 99,5%
- Tope: 70.000.000 COP
- TRM: 4.000 COP/USD
- IVA: 19%
- Fecha: 4 de diciembre de 2026
- Autor: cuchau115
- Contraparte: TheKelex

## 2. Reutilización

Se reutilizan A1–A6 del Producto 1, el stack React/Go/MySQL, Docker Compose, SRS, arquitectura G2 y modelos G1.

- [Producto 1](../G3-P1-sigres/README.md)
- [A1 formato](../G3-P1-sigres/A1_formato_ficha.md)
- [A2 fichas](../G3-P1-sigres/A2_fichas_tecnicas.md)
- [A4 licencias](../G3-P1-sigres/A4_licencias.md)
- [A5 parámetros](../G3-P1-sigres/A5_condiciones_tecnicas.md)
- [A6 costos](../G3-P1-sigres/A6_costos_preliminares.csv)

## 3. Evidencias B1–B7

| Código | Evidencia | Archivo |
|---|---|---|
| B1 | Comparativo de proveedores | [B1_comparativo_proveedores.md](B1_comparativo_proveedores.md) |
| B2 | Presupuesto y fórmulas | [B2_presupuesto.md](B2_presupuesto.md) y [B2_presupuesto.xlsx](B2_presupuesto.xlsx) |
| B3 | Propuesta técnica | [B3_propuesta_tecnica.md](B3_propuesta_tecnica.md) |
| B4 | Presentación | [B4_presentacion.md](B4_presentacion.md) |
| B5 | Acta de validación | [B5_acta_validacion.md](B5_acta_validacion.md) |
| Evidencia | Grabación de reunión | [Enlace Drive](Reunion/README.md) |
| B6 | Contrato, TdR y ANS | [B6_contrato_tdr_ans.md](B6_contrato_tdr_ans.md) |
| B7 | Ajustes v1.1 | [B7_v1.1_ajustes.md](B7_v1.1_ajustes.md) |

## 4. Metodología de comparación

Se comparan AWS, Azure y Google Cloud para hosting y Dell, HPE y Lenovo para hardware físico. Google Cloud obtiene el mejor puntaje preliminar y menor TCO cloud supuestamente calculado a 36 meses.

## 5. Arquitectura y cronograma

La arquitectura incluye CDN, frontend, dos instancias API, MySQL primario/réplica, backup y monitoreo. El EDT contiene 12 tareas: 48 días hábiles para el alcance base y 15 días adicionales para delivery fase 2.

## 6. Validación

La reunión se realizó el 4 de diciembre de 2026 entre cuchau115 y TheKelex. Se documentaron cuatro sugerencias con clasificación y efectos de costo/plazo. El enlace de Drive queda pendiente de agregar.

## 7. Supuestos y ajustes

- Los precios cloud y hardware están sujetos a cotización formal.
- El módulo delivery se ajusta a fase 2.
- Mobile responsive se incorpora al alcance.
- El soporte 24/7 queda excluido del alcance base.
- La disponibilidad contractual se mantiene en 99,5%.
- SIGRES se licencia bajo MIT.

## 8. Resultado económico

- Subtotal sin IVA: 47.936.000 COP.
- Contingencia: 700.000 COP.
- Total con IVA: 57.876.840 COP.
- Margen: 17,31% sobre precio.
- Precio de venta base: 69.992.550 COP.
- Delivery fase 2: 3.500.000 COP adicionales, cotizados fuera del precio base.

## 9. Trazabilidad y commits

- Producto 1: [commit A6/P1](https://github.com/cuchau115/ADSO-3413974/commit/f0fa15a)
- Commit B2-B3: [presupuesto y propuesta técnica](https://github.com/cuchau115/ADSO-3413974/commit/f431528)
- Commit B4-B6: [presentación, acta y ANS](https://github.com/cuchau115/ADSO-3413974/commit/1c8b993)
- Commit B7-README: [ajustes v1.1 y README](https://github.com/cuchau115/ADSO-3413974/commit/90453eb)
- Corrección de errores: [cálculos y coherencia](https://github.com/cuchau115/ADSO-3413974/commit/615e868)
- Revisión final: [presupuesto, CPM y acta](https://github.com/cuchau115/ADSO-3413974/commit/0b1b3fa)
- Enlace Drive: [referencia de grabación](https://github.com/cuchau115/ADSO-3413974/commit/6531141)
- Acta: [B5_acta_validacion.md](B5_acta_validacion.md)
- Grabación: [referencia Drive](Reunion/README.md)
