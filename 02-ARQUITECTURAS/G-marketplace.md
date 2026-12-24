# G · Marketplace y plataforma entre pares

**Finalidad:** conectar oferta y demanda, gestionar pagos retenidos y
reputación.

## Cuándo NO usar esto

Casi siempre, y por una razón de negocio antes que técnica: un marketplace no
tiene valor hasta que hay masa crítica a los dos lados. Construir el software es
la parte fácil; conseguir vendedores y compradores a la vez es la que mata el
proyecto.

**Para NinjaTech, hoy: no.** Está en el catálogo documentado por si llega un
cliente que ya tiene el mercado, no para salir a venderlo.

## Arquitectura

**Monorepo con dos aplicaciones + tiempo real + pagos divididos.**

| | |
|---|---|
| Estructura | Monorepo, dos apps, paquetes compartidos |
| Tiempo real | WebSocket |
| Pagos | Pasarela con pagos divididos y retención |
| Base de datos | PostgreSQL + Redis + extensión geoespacial si hay mapas |

## Estructura

```
apps/
  comprador/
  vendedor/
packages/
  ui/                 Sistema de diseño compartido
  schemas/            Validaciones compartidas
modules/
  matching/           Cómo se cruza oferta con demanda
  escrow-payments/    Retención y liberación de fondos
  reputacion/         Reseñas, verificación de identidad y disputas
realtime/             Estado de la transacción, en vivo a los dos lados
```

## Regla de oro

> **Monorepo, para compartir el sistema de diseño y las reglas de validación
> entre las dos apps sin duplicar código.**

Son dos experiencias distintas sobre los mismos datos. Si se duplican las
validaciones, se desincronizan, y el día que un vendedor pueda publicar algo que
el comprador no puede ver, no hay forma de depurarlo.

## Lo difícil de verdad

| Pieza | Por qué cuesta |
|---|---|
| **Pagos retenidos** | La pasarela reparte entre plataforma y vendedor, y retiene hasta que se cumple la entrega. El dinero no es tuyo mientras está retenido. Equivocarse aquí es un problema legal, no un bug. |
| **Confianza** | Reseñas, verificación de identidad, resolución de disputas. Sin esto nadie transacciona. |
| **El problema del arranque** | Sin vendedores no hay compradores y sin compradores no hay vendedores |

## Diseño

Dos experiencias separadas, con sistema de diseño común. Estados de transacción
clarísimos a los dos lados, y un camino de disputa visible antes de que haga
falta.
