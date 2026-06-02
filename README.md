# Skin Studio Bot — WhatsApp Turnos

Bot de WhatsApp para gestión automatizada de turnos en un estudio de estética, construido con n8n, Claude AI y Evolution API. Permite a los clientes agendar, consultar y cancelar turnos directamente desde WhatsApp, con notificaciones automáticas y panel de administración por chat.

## Características

- **Agendamiento conversacional** — el cliente elige servicio, fecha y horario por chat; el bot valida disponibilidad en tiempo real cruzando Google Calendar y reservas pendientes
- **Clasificación de intención con Claude AI** — usa `claude-haiku-4-5` para interpretar mensajes en lenguaje natural y enrutarlos al handler correcto
- **Flujo de confirmación con seña** — solicita comprobante de transferencia, notifica al admin y espera aprobación antes de confirmar el turno
- **Panel de admin por WhatsApp** — el admin puede confirmar pagos (`SI`), rechazar (`NO`), cancelar turnos (`cancelar +TELÉFONO`) y reactivar el bot (`REANUDAR`)
- **Handoff a humano** — el cliente puede pedir hablar con una persona; el bot se pausa automáticamente y se reactiva después de 6 horas o a pedido del admin
- **Prevención de conflictos** — antes de crear el evento en Google Calendar verifica colisiones de horario
- **Detección de fallos resiliente** — si Google Calendar falla, confirma igual al cliente y notifica al admin para que cree el evento manualmente
- **Múltiples intenciones soportadas** — bienvenida, agendamiento, consulta de precios/horarios, cancelación, reprogramación, comprobante de pago, fallback

## Arquitectura

```
WhatsApp (cliente)
      │
      ▼
Evolution API  ──webhook──►  n8n Cloud
                                  │
                    ┌─────────────┼─────────────┐
                    ▼             ▼              ▼
             Claude Haiku   Google Sheets   Google Calendar
           (clasificación    (estado de       (eventos y
            de intención)     clientes)     disponibilidad)
```

**Stack:**
- **n8n Cloud** — orquestador de flujos
- **Evolution API** — gateway de WhatsApp (autohosteado en Railway)
- **Claude Haiku** (`claude-haiku-4-5-20251001`) — clasificación de intenciones
- **Google Sheets** — base de datos de clientes y estados de conversación
- **Google Calendar** — gestión de disponibilidad y eventos

## Flujo principal

```
Mensaje entrante
      │
      ├── Extraer datos del webhook (Evolution API)
      ├── Buscar cliente en Google Sheets
      ├── Preparar estado del cliente
      │
      ├── [Cliente nuevo] → Registrar en Sheets
      │
      ├── Build prompt → Claude Haiku → Parsear intención
      │
      └── Router de intención
            ├── bienvenida
            ├── agendar → elegir servicio → elegir fecha → validar slots
            │             → elegir horario → solicitar seña → comprobante
            │             → [admin confirma] → evento Calendar + confirmación WA
            ├── info (precios/horarios)
            ├── cancelar turno
            ├── cancelar/reprogramar turno activo → handoff admin
            ├── handoff → pausa bot + alerta admin
            ├── admin: confirmar / rechazar / cancelar / reanudar
            └── fallback
```

## Estados del cliente (Google Sheets)

| Estado | Descripción |
|--------|-------------|
| `nuevo` | Primera interacción |
| `menu` | En el menú principal |
| `esperando_nombre` | Esperando que escriba su nombre |
| `esperando_servicio` | Eligiendo servicio |
| `esperando_fecha` | Eligiendo fecha |
| `esperando_horario` | Eligiendo horario |
| `esperando_comprobante` | Pendiente de envío de seña |
| `esperando_aprobacion_admin` | Comprobante recibido, admin debe aprobar |
| `confirmado` | Turno confirmado |
| `cancelado` | Turno cancelado |
| `esperando_humano` | Pausado para atención manual |

## Comandos del admin (vía WhatsApp)

| Comando | Acción |
|---------|--------|
| `SI` / `ok` / `dale` | Confirma el pago del cliente pendiente |
| `NO` | Rechaza el pago (si hay uno pendiente) |
| `SI +5491155667788` | Confirma al cliente específico (con múltiples pendientes) |
| `NO +5491155667788` | Rechaza al cliente específico |
| `cancelar +5491155667788` | Cancela el turno de ese cliente |
| `REANUDAR` / `LISTO` | Reactiva el bot para clientes en handoff |
| `#reanudar 2` | Reactiva el bot para el cliente nº 2 de la lista |

## Instalación y configuración

### 1. Prerrequisitos

- Instancia de [n8n](https://n8n.io) (Cloud o autohosteada)
- [Evolution API](https://evolution-api.com) configurada y con instancia de WhatsApp activa
- Google Cloud project con Google Sheets API y Google Calendar API habilitadas
- Cuenta en [Anthropic](https://anthropic.com) con API key

### 2. Credenciales en n8n

Crear las siguientes credenciales en n8n → Settings → Credentials:

| Nombre sugerido | Tipo | Datos necesarios |
|-----------------|------|-----------------|
| `Google Sheets account` | Google Sheets OAuth2 | OAuth2 de Google Cloud |
| `Google Calendar account` | Google Calendar OAuth2 | OAuth2 de Google Cloud |
| `Claude API Key` | HTTP Header Auth | Header: `x-api-key`, valor: tu API key de Anthropic |
| `Evolution API` | HTTP Header Auth | Header: `apikey`, valor: tu API key de Evolution |

### 3. Google Sheets — estructura requerida

Crear una planilla con una hoja llamada **Clientes** con las siguientes columnas:

```
telefono | nombre | estado | servicio_fijo | frecuencia_dias | ultima_visita |
recordatorio_activo | fecha_alta | slots_temp | cliente_pendiente | humano_desde |
recordatorio_24hs_enviado
```

### 4. Importar el workflow

1. En n8n ir a **Workflows → Import from file**
2. Seleccionar `workflow.json`
3. Reemplazar todos los placeholders (`YOUR_*`) con los valores reales:

| Placeholder | Valor real |
|-------------|------------|
| `YOUR_ADMIN_PHONE` | Número WhatsApp del admin (ej: `5491100000000`) |
| `YOUR_TEST_PHONE` | Número de prueba (puede ser el mismo) |
| `YOUR_GOOGLE_SHEETS_ID` | ID de tu planilla (de la URL de Google Sheets) |
| `YOUR_CALENDAR_ID@group.calendar.google.com` | ID del Google Calendar |
| `YOUR_EVOLUTION_API_HOST` | Dominio de tu instancia de Evolution API |
| `YOUR_WA_INSTANCE` | Nombre de tu instancia en Evolution API |
| `YOUR_MERCADOPAGO_ALIAS` | Alias MP para recibir la seña |
| `YOUR_CRED_*_ID` | IDs de las credenciales creadas en el paso 2 |

4. Activar el workflow

### 5. Configurar el webhook en Evolution API

Apuntar el webhook de tu instancia de WhatsApp al endpoint generado por n8n:
```
https://TU_N8N_URL/webhook/skin-studio-whatsapp
```

## Notas de diseño

- **Clasificación de intención**: Claude Haiku recibe el mensaje del cliente junto con su estado actual para determinar la intención. El modelo solo devuelve una palabra (la intención), lo que minimiza tokens y latencia.
- **Validación de slots**: el sistema cruza eventos de Google Calendar con reservas pendientes en Sheets para evitar doble-booking antes de mostrar horarios disponibles.
- **Prevención de condición de carrera**: al confirmar el admin, el workflow verifica nuevamente el slot en Calendar justo antes de crear el evento.
- **Resiliencia de Calendar**: si la creación del evento falla, el turno se confirma igual y el admin recibe una alerta para crearlo manualmente.

## Licencia

MIT
