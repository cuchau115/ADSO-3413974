# A4 - Dimensionamiento de licencias

Variante B: 120 usuarios totales, 30 concurrentes, 2 sedes, 36 meses de evaluación y tope de 70.000.000 COP.

## Componentes licenciables

| Componente | Tipo licencia | Modelo de cobro | Fórmula/cantidad calculada | Costo unitario | Periodo | Obligación |
|---|---|---|---|---:|---|---|
| Sistema operativo Linux | Distribución Open Source | Gratuita | 2 instancias de aplicación × 1 imagen Linux = 2 imágenes/instancias; base de datos gestionada excluida del licenciamiento de SO del cliente | 0 COP | 36 meses | Mantener parches; las licencias del proveedor de nube se rigen por el contrato |
| MySQL 8.0 Community (autogestionado) | GPL-2.0 con FOSS Exception | Gratuita; soporte opcional | 1 primario + 1 réplica para continuidad de 2 sedes = 2 instancias MySQL | 0 COP | 36 meses | Conservar avisos y cumplir GPL/FOSS Exception al redistribuir; servicio administrado se cotiza aparte |
| Go 1.25.0 | BSD-3-Clause | Gratuita | `ceil(30 concurrentes / 15 sesiones por runner)` = 2 runners de compilación | 0 COP | 36 meses | Conservar avisos de copyright y BSD |
| React 18.3.1 / React DOM | MIT | Gratuita | 1 frontend para 120 cuentas totales y 30 concurrentes | 0 COP | 36 meses | Incluir aviso MIT en distribución |
| TypeScript 5.6.2 / Vite 5.4.8 | Apache-2.0 / MIT | Gratuita | 2 sedes × 2 pipelines/mes/sede × 12 meses = 48 ejecuciones/año | 0 COP | 36 meses | Conservar atribuciones; respetar Apache-2.0 y MIT |
| Docker Engine / Compose | Apache-2.0 | Gratuita en servidor Linux | 2 instancias de aplicación × 1 runtime = 2 runtimes; no se presupone Docker Desktop | 0 COP | 36 meses | Verificar términos si se elige Docker Desktop comercial |
| Hosting/nube administrada | Propietaria | Suscripción por recurso | 2 instancias de aplicación + 1 servicio MySQL primario y réplica para 2 sedes = 1 paquete de servicio a cotizar | Cotizar | Mensual | SLA, región, soporte, transferencia y salida de datos en cotización |
| CI/CD | MIT u oferta SaaS | Suscripción por uso o gratuita | 2 sedes × 2 ejecuciones/mes/sede × 12 = 48 ejecuciones/año; 144 en 36 meses | 0 a cotizar | Mensual | Respetar límites de minutos y proteger secretos |
| Monitoreo/logs | SaaS u Open Source | Suscripción/uso | 2 sedes × 1 agente por sede + 1 colector central = 3 agentes | Cotizar | Mensual | Definir retención, ubicación y licencia de agente |
| Copias de seguridad | Servicio de almacenamiento cloud | Suscripción por GB | `2 copias × (100 GB inicial + 20 GB de cambios retenidos)` = 240 GB presupuestados | Cotizar | Mensual | Retención de 30 días, cifrado y prueba de restauración |

**Fórmula de cantidad MySQL:** `1 instancia primaria + 1 réplica = 2 instancias`. Las sedes son clientes del mismo sistema, no requieren una base independiente cada una. Si se compra MySQL gestionado, el precio se cotiza como servicio (incluyendo la réplica cuando aplique), no se cuentan estas instancias como licencias pagadas independientes.

## Inventario de dependencias

| Dependencia | Versión | Procedencia | Licencia | Compatibilidad/alerta |
|---|---|---|---|---|
| react | 18.3.1 | package.json | MIT | Compatible con MIT/Apache-2.0 |
| react-dom | 18.3.1 | package.json | MIT | Compatible |
| react-router-dom | 6.26.2 | package.json | MIT | Compatible |
| @testing-library/react | 16.0.1 | package.json | MIT | Solo desarrollo; compatible |
| @testing-library/user-event | 14.5.2 | package.json | MIT | Solo desarrollo; compatible |
| vite | 5.4.8 | package.json | MIT | Compatible |
| typescript | 5.6.2 | package.json | Apache-2.0 | Compatible; conservar avisos si se redistribuye |
| vitest | 2.1.2 | package.json | MIT | Solo desarrollo; compatible |
| jsdom | 25.0.1 | package.json | MIT | Solo desarrollo; compatible |
| github.com/go-sql-driver/mysql | v1.10.1 | go.mod | MPL-2.0 | Compatible con distribución; revisar avisos de archivos y enlace |
| github.com/google/uuid | v1.6.0 | go.mod | BSD-3-Clause | Compatible; conservar aviso |
| golang.org/x/crypto | v0.38.0 | go.mod | BSD-3-Clause | Compatible; conservar aviso |
| filippo.io/edwards25519 | v1.2.0 indirect | go.mod | MIT | Compatible; resolver automáticamente por Go |
| mysql | 8.0 | docker-compose.yml | GPL-2.0 con FOSS Exception | Riesgo moderado si se modifica/distribuye el servidor; usar imagen sin modificaciones y soporte opcional |

**Dependencias adicionales por validar antes de firma:** árbol completo de npm y `go.sum`, por posible expansión de licencias transitivas.

## Decisión de licencia para SIGRES

**Seleccionada: Apache License 2.0.**

**Justificación:** permite distribución SaaS y on-premise sin exigir liberación del código fuente, ofrece concesión expresa de patentes y es compatible con las dependencias MIT, BSD y herramientas Apache. Deben evitarse modificaciones directas de componentes GPL y conservarse avisos de terceros. Apache 2.0 ofrece mejor claridad comercial que MIT para el modelo SaaS y evita el copyleft fuerte de GPL-3.0, que podría requerir distribuir cambios. BSD-3 no proporciona concesión de patente tan explícita como Apache.
