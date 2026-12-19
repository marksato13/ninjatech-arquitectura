# Estado

**Última actualización:** 18 de diciembre de 2026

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

## Qué bloquea ahora mismo

| Bloqueo | Quién lo desbloquea | Qué desbloquea |
|---|---|---|
| Faltan los sitios de referencia visual | MARK (T-01) | Todo el bloque 1: seis tareas |
| Falta decidir el stack del núcleo | MARK (T-11), tras T-10 | Todo el bloque 2 |

Mientras tanto, **no dependen de nada y se pueden hacer hoy**: el bloque 5
(comercial), las investigaciones del bloque 3 (facturación electrónica) y las
verificaciones T-50 a T-53 del bloque 6 (que el espinazo de servicios se
sostenga).

Esas tres son, por orden de impacto en el negocio: bloque 6 primero (convierte
once laboratorios en catálogo vendible), bloque 3 después (convierte proyectos
en suscripción), bloque 5 de fondo (libera horas todos los días).

## Lo que no se ha decidido

| Pregunta abierta | Por qué importa |
|---|---|
| ¿NestJS aparte o extender el backend existente? | Dos stacks es el doble de mantenimiento. Hay que justificarlo o descartarlo. |
| ¿Emisión directa a SUNAT u OSE? | Cambia el coste, el plazo y de quién es la responsabilidad |
| ¿Dirección visual propia o derivada de referencias? | Decide seis tareas |

## Principio de trabajo vigente

**Rebanadas verticales.** Una funcionalidad completa de punta a punta antes de
empezar la siguiente. Nada de tres capas a medias: no se pueden enseñar, ni
cobrar, ni probar.
