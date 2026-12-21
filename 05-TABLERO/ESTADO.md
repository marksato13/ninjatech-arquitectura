# Estado

**Revisión documental del 21 de diciembre de 2026.** El corte previo de decisiones es del 19 de diciembre. Los PR enlazados muestran el estado actual de cada entrega.

| Tarea | Evidencia de Forja al corte | Qué queda por validar |
|---|---|---|
| T-01 | [PR 2](https://github.com/marksato13/ninjatech-forja/pull/2) con referencias visuales | Aceptación de la dirección visual. |
| T-14 | [PR 1](https://github.com/marksato13/ninjatech-forja/pull/1) en borrador | Pruebas de adopción del núcleo y alcance pendiente. |
| T-25 | [PR 3](https://github.com/marksato13/ninjatech-forja/pull/3) en borrador | Comprobar la primera operación y el comportamiento ante rechazo y reintento. |
| T-32 | [PR 4](https://github.com/marksato13/ninjatech-forja/pull/4) para despliegue | Demostrar un portal independiente con datos ficticios. |

La actividad en una rama indica trabajo iniciado. El cierre requiere evidencia de aceptación. Las reglas para elegir el alcance están en [Evolución](../08-EVOLUCION.md).

## En qué estamos

Arrancando la **Forja**: el conjunto de sistemas base reutilizables. La primera
plantilla tiene el andamiaje técnico terminado y verificado, y está esperando
dirección visual para poder construir la interfaz.

En paralelo, poniendo a Claude Duet a cubrir lo comercial y administrativo, que
es donde se va el tiempo que no se factura.

## Qué se cerró

| Fecha | Qué |
|---|---|
| 18 dic 2026 | Monorepo de la Forja creado. Plantilla `landing-corporativo` con esquema de contenido validado, comprobación de enlaces muertos y CI en verde. |
| 18 dic 2026 | Este repositorio de arquitectura, con los siete tipos de sistema documentados |
| 18 dic 2026 | Catálogo de servicios abierto: 14 servicios identificados sobre los laboratorios existentes, con NetBox declarado fuente única de verdad |
| 19 dic 2026 | Espinazo verificado: Ansible oficial, Zabbix por comunidad, Wazuh oficial con bajas por construir, GLPI sin integración mantenida |
| 19 dic 2026 | Facturación electrónica investigada (T-20 a T-23) con fuentes oficiales |
| 19 dic 2026 | Especificaciones del núcleo: T-10, T-12, T-13 y matriz del portal T-31 |
| 19 dic 2026 | Precios de la competencia (T-44) y plantillas de propuesta (T-45) |
| 19 dic 2026 | Decisiones de MARK: núcleo sobre FastAPI (T-11), facturación por OSE (T-24), NetBox 4.5 con GLPI fuera del espinazo (T-54) |

## Qué bloquea ahora mismo

| Bloqueo | Quién lo desbloquea | Qué desbloquea |
|---|---|---|
| Referencias visuales | MARK (T-01) | T-02 a T-06 |
| Correo y calendario sin conectar | MARK | T-40 a T-43 |

## Lo que no se ha decidido

| Pregunta abierta | Por qué importa |
|---|---|
| ¿Dirección visual propia o derivada de referencias? | Decide seis tareas |
| ¿Qué sistema controla stock y caja en la siguiente tienda? | Validar con el negocio el [criterio por operación](../02-ARQUITECTURAS/README.md) antes de elegir la base. |

## Principio de trabajo vigente

**Rebanadas verticales.** Una funcionalidad completa de punta a punta antes de
empezar la siguiente. Nada de tres capas a medias: no se pueden enseñar, ni
cobrar, ni probar.
