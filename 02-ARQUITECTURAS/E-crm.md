# E · CRM · gestión de clientes y ventas

**Finalidad:** seguimiento comercial, embudos, automatización y comunicación por
varios canales.

## Cuándo NO usar esto

Si lo que se necesita es controlar inventario, facturar y cuadrar caja, es tipo
F. Un CRM optimiza **conversaciones**; un ERP protege **números**. Mezclarlos
produce un sistema que no hace bien ninguna de las dos.

## Arquitectura

**Orientada a eventos + colas de trabajo.** Cada acción dispara eventos que se
procesan en segundo plano.

Ejemplo: un lead cambia de etapa → se emite el evento → en segundo plano se
envía el correo, se notifica por WhatsApp y se crea la tarea de seguimiento. El
vendedor ya volvió a su pantalla antes de que nada de eso ocurra.

| | |
|---|---|
| Backend | FastAPI (núcleo de Ninja Tech, T-11) |
| Colas | Celery sobre Redis (recomendada en T-10, por confirmar) |
| Base de datos | PostgreSQL + Redis |
| Tiempo real | WebSocket para el tablero |

## Estructura

```
features/
  leads/              Captación, calificación y asignación
  pipelines/          Embudos y etapas
  actividades/        Llamadas, correos y reuniones por contacto
  contactos/          Personas y empresas
events/
  listeners/          Qué reacciona a qué
queues/
  workers/            Lo que corre en segundo plano
integrations/
  whatsapp/
  correo/
  webhooks/
```

## Regla de oro

> **Todo lo que llame a una API externa va a una cola. Nunca bloqueando la
> pantalla del vendedor.**

Si el envío de WhatsApp se hace en la misma petición, el día que esa API tarde
ocho segundos, tu CRM tarda ocho segundos. Y las APIs externas siempre acaban
tardando.

## Extras propios de este tipo

| Extra | Por qué |
|---|---|
| **Motor de notificaciones** | Un solo sitio que decide qué se envía, por qué canal y a quién |
| **Integraciones y webhooks** | Pasarelas, Make, n8n, telefonía. Cada una tras su adaptador: cambiar de proveedor de WhatsApp o correo no toca el código de negocio. |
| **Reintentos con espera creciente** | Una API caída no puede perder un lead |

## Diseño

Alta densidad de información bien organizada: vistas Kanban, línea de tiempo de
actividad por contacto, paneles laterales que se abren sin perder la lista.

Un vendedor usa esto cincuenta veces al día. **No lleva animaciones.** Lo que se
repite cien veces al día tiene que ser instantáneo, no bonito.
