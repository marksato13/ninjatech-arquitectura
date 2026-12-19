# Estado

**Última actualización:** 19 de diciembre de 2026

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

## Qué bloquea ahora mismo

| Bloqueo | Quién lo desbloquea | Qué desbloquea |
|---|---|---|
| GLPI dentro o fuera del espinazo, y versión de NetBox (4.5 es la única que prueban Ansible y el plugin de Zabbix) | MARK (T-54) | T-60, T-63 |
| Camino de facturación | MARK (T-24) | T-25 |
| Stack del núcleo | MARK (T-11) | T-14 |
| Referencias visuales | MARK (T-01) | T-02 a T-06 |
| Correo y calendario sin conectar | MARK | T-40 a T-43 |

## Lo que no se ha decidido

| Pregunta abierta | Por qué importa |
|---|---|
| ¿NestJS aparte o extender el backend existente? | Dos stacks es el doble de mantenimiento. Hay que justificarlo o descartarlo. |
| ¿Emisión directa a SUNAT u OSE? | Cambia el coste, el plazo y de quién es la responsabilidad |
| ¿Dirección visual propia o derivada de referencias? | Decide seis tareas |
| ¿Agregar al árbol "¿es la fuente oficial del stock o de la caja?"? | Hoy cualquier tienda cae en F (ERP) |
| La Forja y la base E ya dicen NestJS | Hay que alinearlas cuando se decida T-11 |

## Principio de trabajo vigente

**Rebanadas verticales.** Una funcionalidad completa de punta a punta antes de
empezar la siguiente. Nada de tres capas a medias: no se pueden enseñar, ni
cobrar, ni probar.
