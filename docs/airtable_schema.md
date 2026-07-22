# Schema de Airtable — Base "Soporte_Triage_IA"

Esta base actúa como la memoria del sistema. Tiene 2 tablas relacionadas para evitar datos aislados, tal como pide la consigna.

## Tabla 1: `Tickets`

| Campo | Tipo | Notas |
|---|---|---|
| `Ticket_ID` | Texto único (Primary field) | Autonumérico o `TCK-{{fecha}}-{{n}}` |
| `Fecha_Creacion` | Fecha (created time) | Se completa automático al crear el registro |
| `Cliente_Email` | Email | |
| `Asunto` | Texto corto | |
| `Descripcion` | Texto largo | |
| `Categoria` | Selección única | Opciones: `Facturacion`, `Tecnico`, `Cuenta`, `Otro` |
| `Prioridad` | Selección única | Opciones: `Alta`, `Media`, `Baja` |
| `Respuesta_Sugerida_IA` | Texto largo | Draft generado por Claude |
| `Estado` | Selección única | Opciones: `Pendiente`, `Procesado por IA`, `Aprobado por Humano`, `Rechazado`, `Enviado`, `Error` (campo de estado obligatorio pedido por la consigna) |
| `Fecha_Aprobacion` | Fecha | Se completa cuando el humano aprueba |
| `Errores_Relacionados` | Link a tabla `Log_Errores` | Relación uno-a-muchos |

## Tabla 2: `Log_Errores`

| Campo | Tipo | Notas |
|---|---|---|
| `Error_ID` | Autonumber (Primary field) | |
| `Ticket_ID` | Link a tabla `Tickets` | Relación inversa a `Errores_Relacionados` |
| `Fecha` | Fecha/hora | |
| `Tipo_Error` | Selección única | Opciones: `Datos Incompletos`, `Fallo API Claude`, `Fallo Envio`, `Fallo General del Workflow` |
| `Detalle` | Texto largo | Mensaje de error crudo, para debugging |
| `Resuelto` | Checkbox | Para seguimiento manual del equipo |

## Por qué este diseño cumple la consigna

- **Campos de estado obligatorios**: `Estado` en `Tickets` cubre el ciclo de vida completo pedido (Pendiente → Procesado por IA → Aprobado/Rechazado → Enviado/Error).
- **Relaciones entre tablas**: `Tickets` ↔ `Log_Errores` está vinculada por un campo `Link`, no por texto libre, así los errores no quedan aislados y se pueden auditar por ticket.
- **Sin datos hardcodeados**: el `Base ID` y los nombres de tabla se referencian en el workflow n8n vía variables de entorno (`$vars.AIRTABLE_BASE_ID`), no están escritos a mano en cada nodo.

## Cómo crear la base rápido

1. Crear una base nueva en Airtable llamada `Soporte_Triage_IA`.
2. Crear la tabla `Tickets` con los campos de arriba (usar "Single select" para `Categoria`, `Prioridad`, `Estado`).
3. Crear la tabla `Log_Errores`.
4. En `Log_Errores`, agregar un campo tipo "Link to another record" apuntando a `Tickets` → esto crea automáticamente el campo inverso en `Tickets` (renombralo a `Errores_Relacionados`).
5. Compartir la base en modo lectura (Share → "Read only") y guardar ese link para el entregable.
