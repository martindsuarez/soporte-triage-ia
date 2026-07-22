# Triage de Tickets de Soporte con IA (Claude) + Human-in-the-loop

Ecosistema de automatización que clasifica tickets de soporte con Claude, guarda todo en Airtable, pide aprobación humana por Slack antes de responder, y envía la respuesta final por Gmail.

## Contenido del repositorio

```
soporte-triage-ia/
├── README.md
├── .gitignore
├── triage_tickets_soporte.json
├── docs/
│   ├── Diagrama_Arquitectura.pdf
│   └── airtable_schema.md
└── capturas/
    └── (screenshots de las 5 pruebas, ver sección 4)
```

| Archivo | Descripción |
|---|---|
| `triage_tickets_soporte.json` | Flujo completo de n8n, listo para importar |
| `docs/airtable_schema.md` | Estructura de tablas y campos de Airtable |
| `docs/Diagrama_Arquitectura.pdf` | Diagrama de arquitectura + documentación técnica |
| `README.md` | Este archivo |
| `capturas/` | Screenshots de evidencia (agregar las tuyas, ver sección 4) |
| `.gitignore` | Evita subir credenciales, `.env` y datos locales de n8n |

## 0. Notas para cuenta gratuita (leer antes de armar todo)

Este proyecto está pensado para correr entero con planes gratuitos/trial. Por servicio:

- **n8n**: la opción realmente gratis y sin límite de tiempo es **self-host con Docker** (n8n Community Edition), no la nube. n8n Cloud tiene un trial de 14 días nada más, y después pide plan pago. Para no perder el trabajo a mitad del curso, te conviene:
  ```bash
  docker run -it --rm --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
  ```
  Con esto tenés n8n corriendo en `http://localhost:5678` sin límite de workflows ni ejecuciones. Única contra: el Webhook no es accesible desde internet a menos que uses algo como `ngrok` o `cloudflared` para exponerlo (necesario para probar con Slack/Gmail reales).
- **Airtable Free**: alcanza de sobra — permite hasta 1.000 registros por base, que es muchísimo más de lo que vas a generar en tus 5 pruebas.
- **Slack Free**: sin problema para este caso de uso; el límite del plan free es historial de mensajes de 90 días y hasta 10 apps conectadas, ninguno te afecta acá.
- **Gmail**: cualquier cuenta gmail.com normal sirve con OAuth2, no hace falta plan pago.
- **Anthropic API (Claude)**: no tiene un tier gratuito permanente, es pago por uso — pero al ser tan barato (el flujo usa `claude-haiku-4-5`, el modelo más económico, con `max_tokens` limitado a 400) el costo de correr las 5 pruebas es de centavos, no de dólares. Si es tu primera vez usando la API, fijate si tu cuenta tiene créditos de bienvenida en [console.anthropic.com](https://console.anthropic.com).

Con esto el único "gasto" real del proyecto es unos centavos en la API de Claude; todo lo demás corre 100% gratis.

## 1. Setup de Airtable

Seguir `airtable_schema.md`. Resumen rápido:
1. Crear base `Soporte_Triage_IA` con tablas `Tickets` y `Log_Errores`.
2. Copiar el **Base ID** (se ve en la URL de la API de Airtable o en Help → API documentation).

## 2. Setup de n8n

1. En n8n: **Workflows → Import from File** → seleccionar `triage_tickets_soporte.json`.
2. Configurar las credenciales que pide el flujo (n8n las va a marcar en rojo hasta que las asignes):
   - **Anthropic API Key** (Header Auth: `x-api-key`)
   - **Airtable** (Personal Access Token)
   - **Slack** (Bot Token con permisos `chat:write`)
   - **Gmail** (OAuth2)
3. Ir a **Settings → Variables** y crear:
   - `AIRTABLE_BASE_ID` → el Base ID de tu base de Airtable
   - `SLACK_CHANNEL_APROBACIONES` → ID del canal donde se piden aprobaciones
   - `SLACK_CHANNEL_ALERTAS` → ID del canal de alertas de error
4. Activar el workflow. El nodo Webhook te da una URL tipo `https://tu-instancia.n8n.cloud/webhook/nuevo-ticket-soporte`.

## 3. Cómo probarlo

Enviar un POST al webhook, por ejemplo con curl:

```bash
curl -X POST https://TU-INSTANCIA/webhook/nuevo-ticket-soporte \
  -H "Content-Type: application/json" \
  -d '{
    "ticket_id": "TCK-001",
    "email": "cliente@ejemplo.com",
    "asunto": "No puedo acceder a mi cuenta",
    "descripcion": "Intento iniciar sesión y me tira error 500 desde ayer."
  }'
```

## 4. Test de estrés (mínimo 5 ejecuciones, incluir "camino infeliz")

Casos sugeridos para las 5 corridas y sus capturas:

1. **Camino feliz completo**: ticket válido → clasificado por IA → aprobado en Slack → email enviado. Capturar: ejecución en n8n (verde), registro en Airtable con Estado = Enviado, email recibido.
2. **Camino feliz con rechazo**: mismo flujo pero rechazando en Slack. Capturar: registro con Estado = Rechazado, notificación en Slack.
3. **Datos incompletos**: enviar el POST sin `asunto`. Capturar: rama de error activada, registro en `Log_Errores` con Tipo_Error = Datos Incompletos.
4. **Fallo de API simulado**: usar una API key inválida temporalmente para forzar el error 401 de Claude. Capturar: rama de error de IA, Estado = Error en Airtable, alerta en Slack.
5. **Prioridad/categoría variada**: enviar un ticket de facturación urgente vs uno técnico de baja prioridad, para mostrar que la clasificación es dinámica y no hardcodeada.

Guardar las capturas de cada corrida en la carpeta `capturas/` del repo (ej. `01_camino_feliz.png`, `02_rechazo.png`, etc.) junto con un screenshot del Base de Airtable mostrando los registros resultantes.

> **Importante:** estas ejecuciones tenés que correrlas vos con tus propias credenciales de Airtable, Slack, Gmail y Anthropic — yo no tengo acceso a esos servicios en vivo, así que no puedo generar las capturas reales por vos. Todo lo demás (JSON del flujo, schema, diagrama) ya está listo para que solo conectes credenciales y corras las pruebas.

## 5. Video demo (3 min)

Mostrar en orden: 1) el trigger disparándose (curl o Postman), 2) el procesamiento nodo por nodo en n8n (incluyendo el HITL en Slack), 3) el resultado final (email recibido + Airtable actualizado). **Tapar las API keys y tokens antes de grabar** (usar variables de entorno de n8n, que ya ocultan los valores en la UI).

## Checklist de seguridad antes de entregar

- [x] Filtro contra bucles infinitos: el flujo es lineal, sin loops; el nodo `Aprobado por Humano` tiene timeout de 24hs para no quedar esperando indefinidamente.
- [x] Comparaciones de tipos correctas en los filtros: `Aprobado por Humano` compara boolean vs boolean (`$json.data.approved === true`), no string vs boolean.
- [x] Prompt de IA dinámico: usa `{{ $json.asunto }}` y `{{ $json.descripcion }}`, no texto fijo.
- [x] Sin credenciales ni tokens hardcodeados en el JSON (todas están referenciadas como credenciales de n8n o variables `$vars`).
- [x] Rutas de error para: datos incompletos, fallo de API de IA, y fallo general del workflow (Error Trigger).
- [x] Punto de validación humana antes de la acción crítica (enviar email al cliente).

## Notas sobre este entregable

Este paquete fue construido con asistencia de IA (Claude) como ejercicio de arquitectura: el JSON de n8n está validado sintácticamente y las conexiones entre nodos son consistentes, pero **no fue ejecutado contra servicios reales** (no tengo acceso a tu Airtable, Slack, Gmail o API key de Anthropic). Antes de entregar, importalo en tu instancia de n8n, conectá tus credenciales, corré las 5 pruebas del punto 4, y agregá tus capturas reales — eso es lo que tu evaluador va a estar buscando como evidencia de ejecución.
