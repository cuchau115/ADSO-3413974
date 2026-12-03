# Contrato, términos de referencia y ANS

## a) Lista de verificación contractual

| Nº | Elemento | Sección |
|---:|---|---|
| 1 | Partes | B3 sección 11 |
| 2 | Objeto | B3 sección 3 |
| 3 | Alcance | B3 sección 3 |
| 4 | Valor y forma de pago | B3 sección 8 y B2 |
| 5 | Plazos e hitos | B3 sección 6 |
| 6 | Entregables | B3 secciones 3 y 12 |
| 7 | Criterios de aceptación | B3 secciones 5 y 9 |
| 8 | Garantías | B3 sección 10 |
| 9 | IP y titularidad | B3 sección 11 |
| 10 | Confidencialidad y datos personales | B3 secciones 3 y 11; Ley 1581 |
| 11 | ANS | B3 sección 10 y B6c |
| 12 | Terminación | B3 sección 11 |
| 13 | Vigencia | B3 sección 12 |
| 14 | Control de cambios | B7 |

## b) Matriz de cumplimiento TdR

| Nº | Requisito | Cumplimiento | Evidencia |
|---:|---|---|---|
| 1 | API REST documentada | Cumple | B3 sección 4 |
| 2 | Disponibilidad 99,5% | Cumple | A5, B3 sección 10, B6c |
| 3 | Cifrado TLS 1.3 | Cumple | B3 diagrama |
| 4 | Backup diario RPO 15 minutos | Cumple | A5 parámetros 7 y 13 |
| 5 | Acceso móvil responsive | Cumple | B5 S4, B3 sección 3 |
| 6 | Rol administrador con auditoría | Cumple | SRS; B3 sección 4 |
| 7 | Prueba con 30 concurrentes | Cumple | A5 parámetro 2 |
| 8 | 17 requisitos funcionales | Cumple | A2, B3 sección 3 |
| 9 | Exportación de datos | Cumple | B3 sección 11 |
| 10 | MySQL 8.0 | Cumple | A4 y B3 sección 4 |

## c) ANS

| Métrica | Valor | Ventana | Fuente | Compensación |
|---|---|---|---|---|
| Disponibilidad | 99,5% | Mensual | UptimeRobot/CloudWatch | Crédito 5% de mensualidad por cada 0,1% por debajo |
| API p95 | ≤200 ms | Diario | APM (Datadog/Grafana) | Crédito 3% por día sostenido >500 ms |
| RPO / RTO | RPO 15 min / RTO 4 h | Por evento | Logs y prueba de restauración | Reejecución sin cargo + 2% |
| Carga frontend | ≤3 s | Diario | Lighthouse/Web Vitals | Corrección prioritaria sin cargo |
| Corrección crítica | 8 horas hábiles | Por incidente | Mesa de ayuda | Escalamiento sin cargo |
