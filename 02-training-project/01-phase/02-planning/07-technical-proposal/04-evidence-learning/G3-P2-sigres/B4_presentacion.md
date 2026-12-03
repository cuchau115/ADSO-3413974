# Presentación SIGRES

## 1. Propósito de negociación
- Objetivo: acordar desarrollo, despliegue y soporte para dos sedes.
- Posición ideal: 68.825.375 COP, entrega en 50 días y disponibilidad 99,5%.
- Posición mínima: mantener alcance funcional y precio máximo de 70.000.000 COP.
- BATNA: continuar con la operación actual más mejoras manuales o contratar SaaS solo si demuestra integración y costo superiores.

## 2. Problema del cliente
- Operación fragmentada en dos sedes.
- 120 usuarios y 30 concurrentes.
- Riesgo de errores y reprocesos.
- Dificultad para consolidar ventas e inventario.

## 3. Beneficio de negocio
- Centralización de pedidos y caja.
- Control de inventario y cocina.
- Reportes para las dos sedes.
- Acceso responsive y trazabilidad.
- RPO 15 minutos y RTO 4 horas.

## 4. Solución
- React, Go y MySQL.
- CDN, dos API, réplica y backups.
- Monitoreo y alertas.
- 17 requisitos funcionales.
- Licencia MIT.

## 5. Costo
- Subtotal sin IVA: 46.256.000 COP.
- Contingencia: 700.000 COP.
- Total sin IVA después de ajuste: 46.269.160 COP.
- IVA 19%: 8.791.140 COP.
- Total con IVA: 55.060.300 COP.
- Precio con margen 20%: 68.825.375 COP.

## 6. Plazo
- 50 días hábiles, incluyendo responsive móvil.
- Ruta crítica: alcance, arquitectura, datos, backend, pruebas, recuperación, despliegue y aceptación.
- Módulo delivery: fase 2.

## 7. Riesgos principales
- Disponibilidad cloud: redundancia y monitoreo.
- Rendimiento API p95: pruebas k6 y optimización.
- Seguridad: control de credenciales y auditoría.
- Contingencia: 700.000 COP.

## 8. Objeciones anticipadas
1. ¿Por qué no SaaS genérico?
   - Se requiere integración específica y trazabilidad propia de las dos sedes.
2. ¿Qué ocurre al crecer a cinco sedes?
   - El diseño escala horizontalmente; el cambio requiere nueva cotización.
3. ¿Por qué no soporte 24/7?
   - La opción excedería el presupuesto y se cotiza aparte.
4. ¿Por qué 99,5% y no 99,7%?
   - 99,5% es el SLA acordado; 99,7% requiere nueva cotización y tres días potenciales.

## 9. Siguientes pasos
- Firmar alcance y acta.
- Aprobar presupuesto e hitos.
- Iniciar arquitectura detallada.
- Configurar cloud y repositorios.
- Ejecutar pruebas de carga y recuperación.
- Capacitar usuarios y obtener aceptación.
