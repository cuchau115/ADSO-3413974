# A5 - Parámetros y condiciones técnicas

## Supuestos generales

- 120 usuarios totales.
- 30 usuarios concurrentes pico.
- 2 sedes.
- 250 pedidos hábiles/día (supuesto a validar).
- TRM 4.000 COP/USD.
- IVA 19%.
- Horizonte: 36 meses.
- Región y nivel de soporte se cotizan antes de compra.

| # | Parámetro | Fórmula/supuesto | Resultado |
|---:|---|---|---|
| 1 | Usuarios totales | Directamente de Variante B | 120 usuarios |
| 2 | Usuarios concurrentes pico | Directamente de Variante B | 30 usuarios |
| 3 | Almacenamiento inicial | `250 pedidos/día × 365 × 20 KB/pedido × 1,20 = 2,19 GB/año`; se reserva el resto para índices, auditoría, archivos y crecimiento no transaccional | 100 GB aprovisionados inicialmente; pedidos representan aprox. 2,19 GB del primer año |
| 4 | Crecimiento anual | `250 pedidos/día × 365 × 20 KB/pedido × 1,20 / 1.000.000.000` | Aproximadamente 2,19 GB/año de datos de pedidos; reserva de planificación 20 GB/año para adjuntos, índices y crecimiento |
| 5 | Ancho de banda por sede | Caso pico conservador: `30 concurrentes × 0,15 Mbps + 20 Mbps de reserva = 24,5 Mbps` | 50 Mbps por sede |
| 6 | Disponibilidad mensual | `99,5% × 720 horas` en un mes convencional de 30 días | 716,4 horas disponibles; máximo 3,6 horas indisponibles/mes |
| 7 | RPO | Respaldos incrementales programados cada 15 minutos; confirmar con prueba de restauración | ≤ 15 minutos de pérdida de datos |
| 8 | RTO | `4 h` para restaurar 100 GB y validar servicios | Recuperación ≤ 4 horas |
| 9 | Tiempo API p95 | Medición sobre 30 usuarios concurrentes | ≤ 200 ms |
| 10 | Carga frontend | Lighthouse en red de prueba | ≤ 3 s |
| 11 | CPU de aplicación | `30 concurrentes / 15 sesiones por vCPU = 2 vCPU de capacidad activa`; se duplican para continuidad | 2 instancias × 2 vCPU cada una |
| 12 | Memoria de aplicación | Presupuesto inicial de memoria por instancia, sujeto a prueba con 30 sesiones | 4 GB por instancia; validar con prueba de carga |
| 13 | Copias de seguridad | `2 copias × (100 GB completo + 20 GB de cambios retenidos)` | 240 GB de almacenamiento de copias presupuestado; retención 30 días |
| 14 | Personal soporte | `1 técnico × 2 sedes × 8 horas/mes + 4 horas incidentes` | 20 horas/mes como supuesto preliminar |
| 15 | Número de dispositivos TPV/tablet | `2 sedes × 2 dispositivos/sede` | 4 dispositivos |
| 16 | Competencia de licencias | `Dependencias sin licencia restrictiva × 120 usuarios` | 0 costo nominal; servicios comerciales cotizables |
