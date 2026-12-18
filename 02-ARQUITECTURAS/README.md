# Arquitecturas por tipo de sistema

Un archivo por tipo. Cada uno empieza diciendo **cuándo NO usarlo**, porque el
error caro no es elegir mal la tecnología: es elegir una arquitectura
desproporcionada.

## Árbol de decisión

Se recorre de arriba abajo y se para en la primera que dé «sí».

```
¿Un error de datos cuesta dinero real?
│  (stock negativo, caja descuadrada, factura mal emitida)
└── SÍ ──────────────────────────────────────────► F · ERP

¿Hay dos lados que transaccionan entre sí y tú cobras comisión?
└── SÍ ──────────────────────────────────────────► G · Marketplace

¿El trabajo es seguir conversaciones y cerrar ventas?
└── SÍ ──────────────────────────────────────────► E · CRM

¿Quién entra es personal interno de UNA empresa?
└── SÍ ──────────────────────────────────────────► D · Intranet

¿Alguien inicia sesión y ve datos SUYOS?
└── SÍ ──────────────────────────────────────────► C · Portal de cliente

¿El contenido cambia cada semana y lo edita el cliente?
└── SÍ ──────────────────────────────────────────► B · Portal / CMS

En cualquier otro caso ────────────────────────► A · Web corporativa
```

## Cuadro comparativo

| Tipo | Prioridad | Arquitectura | Base de datos |
|---|---|---|---|
| **A** Web corporativa | Velocidad y posicionamiento | Estática (SSG) | Ninguna. JSON o Markdown. |
| **B** Portal / CMS | Lectura rápida y multimedia | CMS desacoplado + caché | Relacional + Redis + CDN |
| **C** Portal de cliente | Seguridad y autoservicio | Monolito modular + API | Relacional |
| **D** Intranet | Integración interna | Servicios + SSO corporativo | Relacional + documental |
| **E** CRM | Automatización | Orientada a eventos + colas | Relacional + Redis |
| **F** ERP | Integridad y auditoría | DDD + hexagonal | Relacional estricta |
| **G** Marketplace | Tiempo real y doble rol | Monorepo + WebSocket | Relacional + Redis + geo |

## Lo que todos comparten

Sea cual sea el tipo, aplica siempre [`../03-CAPAS-BASE.md`](../03-CAPAS-BASE.md)
e [`../04-INGENIERIA-TRANSVERSAL.md`](../04-INGENIERIA-TRANSVERSAL.md).

Las arquitecturas se eligen. Las capas base no.
