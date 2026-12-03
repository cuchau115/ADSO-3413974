# Propuesta técnica SIGRES

**Versión:** 1.1  
**Fecha:** 4 de diciembre de 2026  
**Variante:** B — 120 usuarios, 30 concurrentes, 2 sedes, 99,5% de disponibilidad y tope de 70.000.000 COP.

## 1. Resumen ejecutivo

SIGRES reemplaza la operación fragmentada de un restaurante de dos sedes mediante una plataforma integrada con React, Go y MySQL. Entrega pedidos, cocina, menú, inventario, caja, mesas, reportes y administración de usuarios. El precio de venta ajustado es 68.825.375 COP con IVA y margen del 20%, con entrega objetivo en 50 días hábiles, incluyendo el ajuste responsive de 2 días.

## 2. Entendimiento

El cliente necesita operar 120 usuarios totales y hasta 30 concurrentes en dos sedes, centralizar datos y mantener disponibilidad mensual de al menos 99,5%. Se requiere una interfaz responsive, backups verificables, tiempos de respuesta controlados y trazabilidad de operaciones.

## 3. Alcance

### Incluye
- Los 17 requisitos funcionales aprobados en el SRS.
- Frontend responsive, API REST, MySQL y módulos operativos.
- Acceso móvil responsive para cajeros y supervisores.
- Google Cloud como opción recomendada.
- Monitoreo, backups, capacitación y soporte 8×5.
- Pruebas funcionales, carga, seguridad y recuperación.

### Excluye
- Aplicaciones nativas iOS/Android.
- Integraciones no aprobadas.
- Adecuaciones físicas y enlaces de infraestructura.
- Facturación electrónica gubernamental no aprobada.
- Soporte permanente 24×7.
- Operación de más de dos sedes sin solicitud de cambio.

### Supuestos
- 250 pedidos hábiles/día.
- TRM 4.000 COP/USD.
- IVA 19%.
- Horizonte de 36 meses.
- Región de nube Colombia o Latinoamérica.
- RPO 15 minutos y RTO 4 horas.

## 4. Solución y arquitectura

```mermaid
flowchart LR
    TPV1[TPV/tablet - Sede 1] -->|HTTPS/TLS 1.3| CDN
    TPV2[TPV/tablet - Sede 2] -->|HTTPS/TLS 1.3| CDN
    CDN[CDN / Balanceador] -->|HTTPS| WEB[Frontend React]
    WEB -->|REST JSON / HTTPS| API1[API Go - Instancia 1]
    WEB -->|REST JSON / HTTPS| API2[API Go - Instancia 2]
    API1 -->|TCP/JDBC| DB[(MySQL primario)]
    API2 -->|TCP/JDBC| DB
    DB -->|Replicación| DBA[(MySQL réplica)]
    DB --> BACK[Servicio de Backup]
    BACK --> BCK[(Backup - 240 GB)]
    API1 --> MON[Monitoreo/APM]
    API2 --> MON
    DB --> MON
    MON --> OPS[Operación / Alertas]
```

## 5. Especificaciones técnicas

Las especificaciones se remiten a A1–A6:
- A1: formato de ficha.
- A2: características medibles F1–F4.
- A3: referentes técnicos y normativos.
- A4: licencias, dependencias y selección MIT.
- A5: disponibilidad, RPO, RTO y rendimiento.
- A6: esfuerzo, costos preliminares y topes.

## 6. Metodología y cronograma

| ID | Tarea | Duración | Predecesoras | Hito | ES | EF | LS | LF | Holgura |
|---|---|---:|---|---|---:|---:|---:|---:|---:|
| T1 | Levantamiento y validación | 5 | — | Alcance aprobado | 0 | 5 | 0 | 5 | 0 |
| T2 | Arquitectura detallada | 4 | T1 | Arquitectura aprobada | 5 | 9 | 5 | 9 | 0 |
| T3 | Diseño BD y seguridad | 5 | T2 | Diseño aprobado | 9 | 14 | 9 | 14 | 0 |
| T4 | Desarrollo backend | 15 | T3 | API completa | 14 | 29 | 14 | 29 | 0 |
| T5 | Desarrollo frontend responsive | 14 | T3 | UI completa móvil y escritorio | 14 | 28 | 15 | 29 | 1 |
| T6 | Desarrollo delivery fase 2 | 8 | T4 | Módulo delivery | 29 | 37 | 34 | 42 | 5 |
| T7 | Integraciones | 6 | T4,T5 | Integraciones aprobadas | 29 | 35 | 36 | 42 | 7 |
| T8 | Pruebas unitarias | 7 | T4,T5 | Cobertura ≥70% | 29 | 36 | 29 | 36 | 0 |
| T9 | Carga y recuperación | 5 | T8 | Criterios aprobados | 36 | 41 | 36 | 41 | 0 |
| T10 | Capacitación | 3 | T7,T9 | Usuarios capacitados | 41 | 44 | 42 | 45 | 1 |
| T11 | Despliegue y estabilización | 4 | T9 | Producción | 41 | 45 | 41 | 45 | 0 |
| T12 | Aceptación final | 3 | T10,T11 | Entrega aceptada | 47 | 50 | 47 | 50 | 0 |

**Ruta crítica base:** T1 → T2 → T3 → T4 → T8 → T9 → T11 → T12. Duración ajustada: 50 días hábiles. El desarrollo delivery permanece fuera del alcance base como fase 2 y no modifica la ruta crítica ni el precio inicial.

## 7. Equipo y roles

| Rol | Responsabilidad | Horas/semana |
|---|---|---:|
| PM | Alcance, riesgos y coordinación | 10 |
| Arquitecto | Diseño, seguridad y cloud | 8 |
| Backend | Go, API REST y MySQL | 30 |
| Frontend | React y responsive | 25 |
| QA | Funcional, carga y recuperación | 20 |
| DevOps | CI/CD y despliegue | 15 |
| DBA | Datos, respaldo y recuperación | 10 |

## 8. Costos

El presupuesto detallado está en B2. El costo con IVA es 55.060.300 COP y el precio de venta es 68.825.375 COP, incluyendo margen del 20%. El módulo delivery de fase 2 tiene un impacto separado de 3.500.000 COP y no se incluye en el precio base.

## 9. Matriz de riesgos

| Nº | Riesgo | Causa | Probabilidad | Impacto COP | Valor esperado COP | Respuesta | Responsable |
|---:|---|---|---:|---:|---:|---|---|
| R1 | Caída superior a 99,5% | Fallo cloud o red | 15% | 1.000.000 | 150.000 | Mitigar | DevOps |
| R2 | API p95 superior a 200 ms | Carga o consultas lentas | 20% | 1.000.000 | 200.000 | Mitigar | Backend/QA |
| R3 | Incidente de seguridad | Credenciales o configuración | 10% | 1.000.000 | 100.000 | Mitigar | Arquitecto |
| R4 | Pérdida de datos | Fallo de backup/restauración | 10% | 1.000.000 | 100.000 | Mitigar | DBA/DevOps |
| R5 | Sobreprecio cloud | Variación TRM/SKU | 20% | 500.000 | 100.000 | Transferir | PM |
| R6 | Retraso de aceptación | Cambios o demoras del cliente | 10% | 500.000 | 50.000 | Mitigar | PM/QA |

**Reserva contingencia:** 700.000 COP, igual a la suma de los valores esperados de R1–R6.

## 10. Garantías y soporte

- Corrección crítica: 8 horas hábiles.
- Corrección mayor: 2 días hábiles.
- Consulta menor: 5 días hábiles.
- Garantía funcional: 90 días.
- Operación: lunes a viernes, 8:00–18:00.
- Disponibilidad: 99,5% mensual.
- RPO: 15 minutos.
- RTO: 4 horas.
- Excluye desastres mayores y cambios del cliente.

## 11. Condiciones comerciales e IP

- Licencia SIGRES: MIT.
- Uso perpetuo del entregable acordado.
- Conservación de licencias de terceros.
- Confidencialidad y datos según Ley 1581 de 2012.
- IVA 19%.
- Vigencia comercial 30 días.
- Modificaciones mediante control de cambios.

## 12. Vigencia y anexos

- Vigencia: 30 días desde el 4 de diciembre de 2026.
- Anexo A: fichas A1–A6.
- Anexo B: B1 comparativo.
- Anexo C: B2 presupuesto.
- Anexo D: EDT y riesgos.
- Anexo E: B5 acta.
- Anexo F: B6 contrato, TdR y ANS.
- Anexo G: B7 control de cambios.
