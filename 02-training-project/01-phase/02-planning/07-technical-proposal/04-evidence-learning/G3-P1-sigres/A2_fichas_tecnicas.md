# A2 - Fichas técnicas diligenciadas

Fecha de elaboración: 3 de diciembre de 2026  
TRM usada: 1 USD = 4.000 COP  
IVA: 19%

## F1 - Software propio SIGRES

| Campo | Contenido |
|---|---|
| Identificación | F1-SIGRES-G3, SIGRES, versión propuesta 1.0, responsable de producto por definir |
| Tipo | Software propio |
| Descripción | API REST en Go, frontend React/TypeScript y MySQL; gestiona usuarios, pedidos, cocina, menú, inventario, caja, mesas y reportes |
| Cantidad | 1 producto desplegado por sede; 2 entornos principales: producción y respaldo |
| Normas/estándares | ISO/IEC 25010:2011/2023, Ley 1581 de 2012, Ley 23 de 1982 |
| Garantía | Corrección de defectos críticos en 8 horas hábiles durante 90 días desde aceptación |
| Compatibilidad | Navegadores actuales; API HTTP/JSON; MySQL 8.0; contenedores Docker |
| Observaciones | El modelo es una propuesta técnico-económica; no exige marca de infraestructura |

| Característica medible | Valor | Unidad | Método de verificación |
|---|---:|---|---|
| Rendimiento API p95 | ≤ 200 | ms | k6 sobre 30 usuarios concurrentes, 30 minutos y endpoint representativo |
| Carga inicial frontend | ≤ 3 | s | Lighthouse o Web Vitals con red de prueba y caché limpia |
| Funcionalidad SRS | 17 | RF aprobados | 17 casos de prueba trazados a los requisitos funcionales |
| Disponibilidad mensual | ≥ 99,5 | % | Consulta mensual de monitor y cálculo = tiempo disponible / tiempo total |
| Concurrencia soportada | ≥ 30 | usuarios simultáneos | k6 con sesiones autenticadas y operación de pedidos |
| Usuarios administrables | ≥ 120 | cuentas totales | Carga masiva controlada y reportes de capacidad |
| Tiempo de recuperación objetivo | ≤ 4 | horas | Simulación de restauración de copia completa |
| Pérdida máxima aceptada | ≤ 15 | minutos | Prueba restauración de réplica o copia incremental |
| Cobertura de pruebas automatizadas | ≥ 70 | % | Informe de cobertura Vitest/backend en CI |

**Verificación:** [ISO/IEC 25010:2011](https://www.iso.org/standard/35733.html), consultado el 3 de diciembre de 2026.

## F2 - Software/servicio de alojamiento

| Campo | Contenido |
|---|---|
| Identificación | F2-NUBE-G3 |
| Tipo | Servicio gestionado de cómputo, base de datos y respaldo |
| Descripción | Plataforma administrada para API, frontend, MySQL y copias; cobertura para 2 sedes |
| Cantidad | 2 zonas o regiones disponibles; 1 clúster/instancia de datos activo y 1 réplica |
| Normas/estándares | ISO/IEC 27001, ISO/IEC 25010, Ley 1581 de 2012 |
| Garantía | SLA del proveedor ≥ 99,5% mensual y crédito contractual |
| Compatibilidad | Linux, contenedores Docker, MySQL compatible, HTTP/HTTPS y TLS 1.2+ |
| Observaciones | Región Colombia/Latinoamérica; IVA y TRM deben confirmarse al contratar |

| Característica medible | Valor | Unidad | Método de verificación |
|---|---:|---|---|
| Disponibilidad del proveedor | ≥ 99,5 | % mensual | Informe SLA y cálculo mensual |
| RPO | ≤ 15 | minutos | Registro de prueba de punto de restauración |
| RTO | ≤ 4 | horas | Ejercicio anual y acta de recuperación |
| Copias retenidas | ≥ 30 | días | Inspección de política de snapshots/backups |
| Cifrado en reposo | 100 | % datos | Configuración y auditoría del proveedor |
| Latencia regional objetivo | ≤ 50 | ms | Prueba desde cada sede hacia el endpoint |
| Copias fuera del origen | ≥ 1 | copia | Evidencia de replicación o almacenamiento secundario |
| Tiempo de aprovisionamiento | ≤ 60 | minutos | Registro de despliegue en infraestructura como código |

## F3 - Hardware/infraestructura cloud

| Campo | Contenido |
|---|---|
| Identificación | F3-COMP-G3 |
| Tipo | Instancias o servidores virtuales |
| Descripción | Cómputo para API y frontend, separado por capas y dimensionado para la Variante B |
| Cantidad | 2 instancias de aplicación y 1 base gestionada equivalente; mínima HA para 2 sedes |
| Normas/estándares | ISO/IEC 25010, buenas prácticas de ciberseguridad |
| Garantía | Cobertura administrativa 24×7 o plan equivalente |
| Compatibilidad | Linux, Docker, Go 1.25, React, MySQL 8.0 |
| Observaciones | No se impone marca/modelo físico; la alternativa cloud queda sujeta a cotización |

| Característica medible | Valor | Unidad | Método de verificación |
|---|---:|---|---|
| CPU aplicación | ≥ 2 | vCPU por instancia | Especificación del proveedor y lectura de métricas |
| Memoria aplicación | ≥ 4 | GB por instancia | Especificación y prueba de carga |
| CPU base de datos | ≥ 2 | vCPU | Plan administrado y métricas |
| Memoria base de datos | ≥ 8 | GB | Plan administrado y métricas |
| Almacenamiento inicial | ≥ 100 | GB | Inventario del volumen y fórmula de crecimiento |
| Almacenamiento crecimiento | +20 | GB/año | Proyección A5 y revisión semestral |
| Ancho de banda por sede | ≥ 50 | Mbps | Prueba iPerf/Speedtest desde sede |
| Uso máximo de CPU aceptado | ≤ 70 | % sostenido | Monitoreo durante prueba pico |
| Uso máximo de memoria aceptado | ≤ 80 | % sostenido | Monitoreo durante prueba pico |

## F4 - Equipos de red, respaldo y TPV

| Campo | Contenido |
|---|---|
| Identificación | F4-EXT-G3 |
| Tipo | Infraestructura física complementaria |
| Descripción | Equipos por sede para operación de TPV/tablet, conectividad y respaldo |
| Cantidad | 2 enlaces/routers, 2 UPS, 4 TPV/tablets, 2 puntos de red por TPV |
| Normas/estándares | Buenas prácticas de red, Ley 1581, ISO/IEC 25010 |
| Garantía | ≥ 12 meses para equipos y soporte de fallo ≤ 48 horas hábiles |
| Compatibilidad | Ethernet/Wi-Fi, HTTPS/TLS 1.2+, navegador moderno |
| Observaciones | Cantidades calculadas: 2 sedes × 2 equipos críticos por sede como mínimo |

| Característica medible | Valor | Unidad | Método de verificación |
|---|---:|---|---|
| Tablet/TPV por sede | 2 | equipos | Inventario y acta de recepción |
| Acceso inalámbrico | ≥ 100 | Mbps LAN | Prueba de velocidad en cada punto |
| Puertos cableados por sede | ≥ 8 | puertos | Inventario físico |
| UPS de respaldo | ≥ 30 | minutos | Prueba de autonomía a carga nominal |
| Continuidad de enlace | 2 | enlaces independientes | Inspección de proveedores y ruta |
| Navegadores compatibles | 2 | navegadores actuales | Matriz de pruebas de interfaz |
| Temperatura de operación | 10–35 | °C | Hoja técnica y medición ambiental |
| Reemplazo de falla | ≤ 48 | horas hábiles | Acuerdo de soporte y registro del proveedor |
