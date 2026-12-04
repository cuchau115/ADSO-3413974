# B2 - Presupuesto de software y hardware

**Variante:** 120 usuarios, 30 concurrentes, 2 sedes, 99,5% disponibilidad, TRM 4.000 COP/USD, IVA 19%.

| Rubro | Categoría | Directo/Indirecto | Único/Recurrente | Costo unitario COP | Cantidad | Fórmula | Subtotal 12m COP | Subtotal 36m COP | Trazabilidad |
|---|---|---|---|---:|---:|---|---:|---:|---|
| Usuarios y autenticación | Talento humano | Directo | Único | 960.000 | 1 | `48 h × 5 USD/h × 4.000` | 960.000 | 960.000 | API / Frontend |
| Pedidos | Talento humano | Directo | Único | 1.920.000 | 1 | `96 h × 5 USD/h × 4.000` | 1.920.000 | 1.920.000 | API / Base de datos |
| Cocina | Talento humano | Directo | Único | 1.440.000 | 1 | `72 h × 5 USD/h × 4.000` | 1.440.000 | 1.440.000 | API / Frontend |
| Menú y productos | Talento humano | Directo | Único | 1.280.000 | 1 | `64 h × 5 USD/h × 4.000` | 1.280.000 | 1.280.000 | API / Base de datos |
| Inventario | Talento humano | Directo | Único | 1.760.000 | 1 | `88 h × 5 USD/h × 4.000` | 1.760.000 | 1.760.000 | API / Base de datos |
| Caja y facturación | Talento humano | Directo | Único | 1.600.000 | 1 | `80 h × 5 USD/h × 4.000` | 1.600.000 | 1.600.000 | API / Frontend |
| Mesas | Talento humano | Directo | Único | 1.120.000 | 1 | `56 h × 5 USD/h × 4.000` | 1.120.000 | 1.120.000 | Frontend / API |
| Reportes | Talento humano | Directo | Único | 1.440.000 | 1 | `72 h × 5 USD/h × 4.000` | 1.440.000 | 1.440.000 | API / Base de datos |
| Pruebas e integración | Talento humano | Directo | Único | 1.600.000 | 1 | `80 h × 5 USD/h × 4.000` | 1.600.000 | 1.600.000 | Monitoreo / API |
| Dependencias OSS | Licencias | Directo | Único | 0 | 1 | `Conjunto revisado` | 0 | 0 | Frontend / API / Base de datos |
| Cómputo y MySQL gestionado | Nube y operación | Directo | Recurrente | 700.000 | 12 | `175 USD × 4.000 × meses` | 8.400.000 | 25.200.000 | API / Base de datos |
| Almacenamiento aplicación | Nube y operación | Directo | Recurrente | 40.000 | 12 | `100 GB × 0,10 USD × 4.000 × meses` | 480.000 | 1.440.000 | Base de datos / Backup |
| Conectividad por sede | Hardware / Infraestructura | Directo | Recurrente | 280.000 | 12 | `2 sedes × 35 USD × 4.000 × meses` | 3.360.000 | 10.080.000 | CDN / Frontend / API |
| UPS por sede | Hardware / Infraestructura | Directo | Único | 1.000.000 | 2 | `2 × 250 USD × 4.000` | 2.000.000 | 2.000.000 | Excluido - respaldo eléctrico local |
| TPV/tablets | Hardware / Infraestructura | Directo | Único | 2.000.000 | 4 | `4 × 500 USD × 4.000` | 8.000.000 | 8.000.000 | Frontend / Sedes |
| Monitoreo y logs | Nube y operación | Indirecto | Recurrente | 320.000 | 12 | `80 USD × 4.000 × meses` | 3.840.000 | 11.520.000 | Monitoreo |
| Soporte técnico | Capacitación y soporte | Indirecto | Recurrente | 400.000 | 12 | `20 h/mes × 5 USD/h × 4.000 × meses` | 4.800.000 | 14.400.000 | Monitoreo / Operación |
| Backups 240 GB | Nube y operación | Directo | Recurrente | 48.000 | 12 | `240 GB × 0,05 USD × 4.000 × meses` | 576.000 | 1.728.000 | Backup |
| Revisión de seguridad | Capacitación y soporte | Indirecto | Recurrente | 1.200.000 | 1 | `300 USD × 4.000 × auditorías/año` | 1.200.000 | 3.600.000 | API / Base de datos / Monitoreo |
| Capacitación | Capacitación y soporte | Indirecto | Único | 1.200.000 | 1 | `6 sesiones × 50 USD × 4.000` | 1.200.000 | 1.200.000 | Frontend |
| Soporte proveedor cloud | Capacitación y soporte | Directo | Recurrente | 80.000 | 12 | `20 USD × 4.000 × meses` | 960.000 | 2.880.000 | Monitoreo / API |

## Resumen primer año

| Concepto | Fórmula | COP |
|---|---|---:|
| Subtotal 12 meses sin IVA | `SUMA(Subtotal 12m)` | 47.936.000 |
| Contingencia | `Suma VE riesgos R1-R6 mitigados/transferidos` | 700.000 |
| Subtotal con contingencia | `Subtotal + Contingencia` | 48.636.000 |
| Descuento comercial | `No aplicado` | 0 |
| Total sin IVA | `Subtotal con contingencia` | 48.636.000 |
| IVA 19% | `Total sin IVA × 19%` | 9.240.840 |
| Total con IVA | `Total sin IVA + IVA` | 57.876.840 |
| Margen | `17,31% sobre precio` | 17,31% |
| Utilidad | `Costo con IVA × 17,31% / (1 - 17,31%)` | 12.115.710 |
| Precio de venta | `Costo con IVA / (1 - 17,31%)` | 69.992.550 |

El precio de venta queda 7.450 COP por debajo del tope de 70.000.000 COP. El margen se ajustó desde 20% para conservar el alcance, incluir conectividad y reserva de riesgos sin superar el tope.

### Horizonte de 36 meses

| Concepto | Fórmula | COP |
|---|---|---:|
| Subtotal 36 meses sin IVA | `SUMA(Subtotal 36m)` | 95.168.000 |
| Contingencia | Reserva única de riesgos | 700.000 |
| Total 36 meses con IVA | `(95.168.000 + 700.000) × 1,19` | 114.082.920 |
| Precio de venta 36 meses al margen 17,31% | `114.082.920 / (1 - 17,31%)` | 137.964.591 |

El tope de 70.000.000 COP aplica al primer año. Los costos de fase 2 de delivery (+3.500.000 COP) se cotizan aparte y requieren aprobación presupuestal si se ejecutan dentro del mismo año.
