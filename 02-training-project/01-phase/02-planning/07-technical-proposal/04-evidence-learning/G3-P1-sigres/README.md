# Guía 3 - Propuesta técnica SIGRES

## 1. Información general

- **Proyecto:** SIGRES - Sistema Integral de Gestión para Restaurantes
- **Ficha:** 3413974
- **Competencia:** 220501094 - Estructurar propuesta técnica de servicios de TI
- **Aprendiz:** cuchau115
- **Contraparte:** TheKelex
- **Fecha de elaboración:** 2 de diciembre de 2026
- **Fecha de entrega:** 5 de diciembre de 2026, 6:00 a. m.
- **Versión:** 1.0

## 2. Contexto y variante

Se adopta la Variante B: 120 usuarios totales, 30 concurrentes pico, 2 sedes, disponibilidad mensual 99,5% y tope de 70.000.000 COP primer año. TRM: 4.000 COP/USD. IVA: 19%.

## 3. Objetivo

Definir las especificaciones técnicas, licencias, condiciones de operación y presupuesto preliminar de SIGRES, reutilizando los modelos G1/G2 y el stack React, Go y MySQL existente.

## 4. Alcance

- 17 requisitos funcionales del SRS.
- Backend API Go.
- Frontend React/TypeScript.
- Base MySQL 8.0.
- Despliegue Docker.
- Operación en 2 sedes.
- 120 cuentas totales y 30 sesiones concurrentes pico.

## 5. Entregables Producto 1

| Código | Evidencia | Archivo |
|---|---|---|
| A1 | Formato propio de ficha técnica | [A1_formato_ficha.md](A1_formato_ficha.md) |
| A2 | Cuatro fichas técnicas | [A2_fichas_tecnicas.md](A2_fichas_tecnicas.md) |
| A3 | Referentes técnicos | [A3_referentes_tecnicos.md](A3_referentes_tecnicos.md) |
| A4 | Licencias y dependencias | [A4_licencias.md](A4_licencias.md) |
| A5 | Condiciones técnicas | [A5_condiciones_tecnicas.md](A5_condiciones_tecnicas.md) |
| A6 | Costos preliminares con fórmulas | [A6_costos_preliminares.xlsx](A6_costos_preliminares.xlsx) ([CSV para importar](A6_costos_preliminares.csv)) |

## 6. Metodología

- Especificación base: ISO/IEC 25010.
- Estimación de esfuerzo: horas por módulo; tarifa presupuestal explícita de 5 USD/h.
- Presupuesto: fórmulas activas en el Excel y CSV importable; TRM e IVA parametrizados; escenario base y sensibilidad ±20%.
- Verificación: pruebas k6, Lighthouse, Vitest, auditoría de configuración y restauración.
- Validación: reunión con la contraparte antes del cierre.

## 7. Supuestos y exclusiones

Incluye desarrollo inicial, licencias abiertas, nube preliminar, monitoreo, backups, TPV/tablets y soporte. Se excluyen predios, adecuaciones eléctricas mayores, impuestos aduaneros no confirmados, licencias comerciales no cotizadas y migración masiva de datos legacy.

## 8. Resultados esperados

Una propuesta trazable entre fichas técnicas, condiciones, licencias y costos. El presupuesto A6 estima 57.043.840 COP base y 68.452.608 COP en el escenario +20% para el primer año; ambos son supuestos presupuestales sujetos a cotización y no exceden el tope de 70.000.000 COP.

## 9. Evidencias y trazabilidad

- Commit P1 A1-A3: [fichas y referentes](https://github.com/cuchau115/ADSO-3413974/commit/b1f1f5b)
- Commit P1 A4-A5: [licencias y condiciones técnicas](https://github.com/cuchau115/ADSO-3413974/commit/b06f86a)
- Commit P1 A6-README: [costos preliminares](https://github.com/cuchau115/ADSO-3413974/commit/f0fa15a)
- Validación de contraparte: [acta B5](../G3-P2-sigres/B5_acta_validacion.md) y [referencia de grabación](../G3-P2-sigres/Reunion/README.md)
