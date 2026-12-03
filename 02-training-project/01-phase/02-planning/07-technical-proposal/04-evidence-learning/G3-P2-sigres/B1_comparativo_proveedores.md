# B1 - Comparativo preliminar de proveedores

**Fecha de revisión de fuentes:** 2 de diciembre de 2026.
**Variante:** B: 120 cuentas, 30 usuarios concurrentes y 2 sedes.
**Importante:** los precios unitarios siguientes son supuestos presupuestales para comparar escenarios; no son cotizaciones ni precios de SKU verificados en los calculadores oficiales. Solicitar cotización y guardar captura/exportación del calculador antes de adjudicar o presentar como precio real.

## 1. Hosting/nube

| Alternativa | Fuente oficial y evidencia | Escenario de costo usado | Estado de evidencia |
|---|---|---|---|
| AWS | [EC2 Pricing](https://aws.amazon.com/ec2/pricing/), [RDS Pricing](https://aws.amazon.com/rds/pricing/), [AWS Pricing Calculator](https://calculator.aws/) | 2 instancias de aplicación y servicio MySQL gestionado: **180 USD/mes** supuesto | Página/calculador consultados 2-dic-2026; captura y cotización de SKU pendientes |
| Azure | [Azure Pricing](https://azure.microsoft.com/en-us/pricing/), [Azure Database for MySQL](https://azure.microsoft.com/en-us/pricing/details/mysql/), [Azure Pricing Calculator](https://azure.microsoft.com/en-us/pricing/calculator/) | Arquitectura equivalente: **195 USD/mes** supuesto | Página/calculador consultados 2-dic-2026; captura y cotización de SKU pendientes |
| Google Cloud | [Google Cloud Pricing](https://cloud.google.com/pricing), [Cloud SQL for MySQL](https://cloud.google.com/sql/mysql), [Pricing Calculator](https://cloud.google.com/products/calculator) | Arquitectura equivalente: **175 USD/mes** supuesto | Página/calculador consultados 2-dic-2026; captura y cotización de SKU pendientes |

El escenario mensual de cómputo incluye solo aplicación y base de datos gestionada; almacenamiento persistente, backups, monitoreo, conectividad e implementación aparecen como renglones separados en el TCO. Valores sin IVA antes de aplicar el impuesto en las fórmulas.

## 2. Servidores físicos (alternativa a cómputo cloud)

| Alternativa | Fuente oficial y evidencia | Precio usado | Estado de evidencia |
|---|---|---|---|
| Dell | [Servidores Dell Colombia](https://www.dell.com/es-co/shop/servidores/sc/servidores) | **3.500.000 COP/unidad** supuesto para servidor equivalente de entrada | Consulta 2-dic-2026; redirección de página no permitió verificar un SKU/precio público; cotización pendiente |
| HPE | [HPE - servidores](https://www.hpe.com/us/en/servers.html) | **3.800.000 COP/unidad** supuesto para servidor equivalente de entrada | Consulta 2-dic-2026; la página oficial no entregó precio verificable; cotización pendiente |
| Lenovo | [Lenovo ThinkSystem](https://www.lenovo.com/co/es/c/servers-storage/servers/thinksystem/) | **3.600.000 COP/unidad** supuesto para servidor equivalente de entrada | Consulta 2-dic-2026; catálogo oficial sin SKU/precio público verificable; cotización pendiente |

Base técnica de comparación: 2 servidores, 16 GB RAM y capacidad equivalente a 4 vCPU por unidad, garantía de 3 años a cotizar. Los precios son supuestos comparativos, no ofertas verificadas.

## 3. Matriz ponderada

Escala preliminar 1 (bajo) a 5 (alto). Los puntajes deben validarse contra cotizaciones, SLA y prueba de carga. Cálculo: `Σ(puntaje × peso)`; los pesos suman 100%.

### Hosting/nube

| Criterio | Peso | AWS | Azure | Google Cloud |
|---|---:|---:|---:|---:|
| Costo 36 meses | 30% | 4 | 3 | 5 |
| Rendimiento/escala | 25% | 5 | 5 | 5 |
| Soporte | 20% | 5 | 5 | 4 |
| Seguridad | 15% | 5 | 5 | 5 |
| Facilidad de operación | 10% | 4 | 4 | 4 |
| **Puntaje ponderado / 5** | **100%** | **4,60** | **4,30** | **4,70** |

### Servidores físicos

| Criterio | Peso | Dell | HPE | Lenovo |
|---|---:|---:|---:|---:|
| Costo 36 meses | 30% | 4 | 3 | 4 |
| Rendimiento | 25% | 4 | 4 | 4 |
| Soporte | 20% | 5 | 5 | 4 |
| Seguridad | 15% | 4 | 4 | 4 |
| Facilidad de operación | 10% | 3 | 3 | 3 |
| **Puntaje ponderado / 5** | **100%** | **4,10** | **3,80** | **3,90** |

## 4. TCO estimado a 36 meses - nube

TRM presupuestal: 4.000 COP/USD. IVA: 19%. Los tres casos comparten los mismos supuestos no ligados al proveedor; solo cambia el costo mensual de aplicación/base.

| Concepto | Fórmula | Google Cloud (recomendada) COP | AWS (mejor alternativa descartada) COP |
|---|---|---:|---:|
| Cómputo + base gestionada | USD/mes × 4.000 × 36 × 1,19 | `175×4.000×36×1,19` = 29.988.000 | `180×4.000×36×1,19` = 30.844.800 |
| Soporte técnico del proveedor | `20 USD/mes×4.000×36×1,19` | 3.427.200 | 3.427.200 |
| Almacenamiento app | `100 GB×0,10 USD×4.000×36×1,19` | 1.713.600 | 1.713.600 |
| Backups | `240 GB×0,05 USD×4.000×36×1,19` | 2.056.320 | 2.056.320 |
| Monitoreo/logs | `80 USD/mes×4.000×36×1,19` | 13.708.800 | 13.708.800 |
| Conectividad dos sedes | `35 USD/mes×2×4.000×36×1,19` | 14.313.600 | 14.313.600 |
| Implementación inicial | `40 horas×12 USD×4.000×1,19` | 2.284.800 | 2.284.800 |
| TPV/tablets | `4×500 USD×4.000×1,19` | 9.520.000 | 9.520.000 |
| **TCO cloud a 36 meses** | **Suma de componentes** | **77.012.320** | **77.869.120** |

Azure con el mismo alcance y supuestos: `77.012.320 + (195-175) USD/mes × 4.000 × 36 × 1,19` = **80.439.520 COP**.

## 5. TCO estimado a 36 meses - servidores físicos

Escenario de compra para comparación; se excluye energía, adecuación física y licencias comerciales. Soporte/mantenimiento se estima como 10% anual del precio de compra, por 3 años. IVA aplicado al subtotal.

| Concepto | Fórmula | Dell (recomendado) COP | Lenovo (mejor alternativa descartada) COP |
|---|---|---:|---:|
| Compra de servidores | `2 unidades×precio unitario` | 7.000.000 | 7.200.000 |
| Soporte/mantenimiento 36m | `precio compra×10%×3` | 2.100.000 | 2.160.000 |
| IVA | `(compra+soporte)×19%` | 1.729.000 | 1.778.400 |
| **TCO físico a 36 meses** | **Suma** | **10.829.000** | **11.138.400** |

## 6. Recomendación preliminar

- **Nube:** Google Cloud obtiene el puntaje ponderado más alto y el menor TCO en el escenario supuesto. AWS queda como mejor alternativa descartada por su puntaje 4,60 y soporte valorado más alto; Azure se descarta preliminarmente por costo supuesto mayor y puntaje menor. La selección queda condicionada a cotizaciones comparables y prueba de latencia/recuperación.
- **Hardware físico:** Dell obtiene el puntaje mayor y menor TCO supuesto; Lenovo es la alternativa descartada mejor puntuada. La compra física compite con el escenario cloud y no se suma al TCO cloud, salvo periféricos compartidos.
- **Límite presupuestal:** el TCO cloud a 36 meses no equivale al presupuesto del primer año. Los costos del primer año se estiman separadamente en A6 y deben mantenerse por debajo de 70.000.000 COP.
- **Evidencia faltante:** guardar exportación/captura fechada de cada calculador, cotizaciones formales de servidores, términos de SLA y evidencia de condiciones de soporte antes de cerrar recomendación.
