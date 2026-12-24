# Mapa de sistemas

Qué existe en NinjaTech, de qué tipo es y en qué estado está.

> Este repositorio es público. Los sistemas internos se nombran por producto, no
> por repositorio ni por ruta. Quien necesite el código ya sabe dónde está.

---

## Productos propios

### Plataforma Ninja Tech (NinjaSec)
**Tipo C** (portal de cliente) con panel interno y funciones de varios escenarios.

| Operación | Tipo | Límite |
|---|---|---|
| Presentar una oferta y recibir consultas | A | La información pública se mantiene separada del expediente del cliente. |
| Gestionar destacados | B parcial | Un editor de destacados cubre una fracción del proceso editorial. Borradores y aprobación general quedan como evolución. |
| Consultar pedidos o entregas | C | Cliente por empresa y aliado por asignación. |
| Coordinar equipo y aprobaciones | D | Acciones según responsabilidades y alcance del módulo. |
| Seguir consultas y ofertas | E | Distinguir la consulta inicial de una cotización aprobable. |

Los hitos de pago o una orden de trabajo por sí solos no acreditan un ERP contable. Para decidir el alcance, identificar quién mantiene el registro definitivo. [Evaluación por flujo](08-EVOLUCION.md).

Plataforma multi-tenant para gestionar clientes, dispositivos, revisiones de
seguridad, tickets, leads y portal de cliente. Es el producto principal.

| | |
|---|---|
| Backend | FastAPI, monolito modular, Python |
| Frontend | Next.js, React, TypeScript |
| Datos | PostgreSQL |
| Despliegue | Docker Compose |
| Estado | **En producción.** Funcionando y en uso. |

El código se organiza por dominios e incluye API, permisos y auditoría. Cada recorrido debe acreditar el alcance por organización y los eventos efectivamente registrados.

---

### NinjaTech Dojo
**Tipo C**, de alcance reducido.

Herramienta que ayuda a una PYME a comprobar si la inteligencia artificial le
ahorra trabajo **antes** de pagar por ella. Mide capacidad, costes y encaje real.

| | |
|---|---|
| Backend | FastAPI con plantillas de servidor |
| Datos | SQLite, migrado con Alembic |
| Estado | **Funcionando en local.** Pendiente de rediseño visual. |

---

### NinjaTech Forja
**Repositorio de plantillas.** Público: https://github.com/marksato13/ninjatech-forja

Sistemas base reutilizables para arrancar proyectos de cliente sin empezar de
cero cada vez.

Regla que lo rige: **adaptar una plantilla a un cliente nuevo es editar el
contenido y los tokens, nunca un archivo de código.**

| Plantilla | Tipo | Estado |
|---|---|---|
| `landing-corporativo` | A | Lista para adaptar a un cliente ([PR 11](https://github.com/marksato13/ninjatech-forja/pull/11)). Falta el icono del sitio. |
| Núcleo de servicios | base de C, E, F | En pausa hasta que un proyecto lo pida ([PR 1](https://github.com/marksato13/ninjatech-forja/pull/1) y [PR 6](https://github.com/marksato13/ninjatech-forja/pull/6)). |
| Facturación electrónica | módulo de F | En pausa hasta que un proyecto la pida ([PR 3](https://github.com/marksato13/ninjatech-forja/pull/3)). |
| Portal de cliente | C | Kit de despliegue en pausa ([PR 4](https://github.com/marksato13/ninjatech-forja/pull/4)). Falta demostrar el portal completo en un segundo proyecto. |

---

### Los siete repositorios base

Uno por tipo de sistema. **Todos públicos.** Sirven para consultar la
estructura y las reglas de cada tipo. No tienen código: un proyecto nuevo parte de
la Forja si existe su plantilla.

Cada uno trae la estructura de carpetas con un `LEEME.md` dentro de cada una
explicando qué va ahí, las reglas de oro del tipo, los extras que le son
propios, `docs/`, `tests/` y CI.

| Tipo | Repositorio | Arquitectura | Base de datos |
|---|---|---|---|
| **A** | [`base-web-corporativa`](https://github.com/marksato13/ninjatech-base-web-corporativa) | Estática, JAMstack | Ninguna |
| **B** | [`base-portal-cms`](https://github.com/marksato13/ninjatech-base-portal-cms) | CMS desacoplado + caché | PostgreSQL + Redis + S3 |
| **C** | [`base-portal-cliente`](https://github.com/marksato13/ninjatech-base-portal-cliente) | Monolito modular + BFF | PostgreSQL con RLS |
| **D** | [`base-intranet`](https://github.com/marksato13/ninjatech-base-intranet) | Servicios + inicio de sesión único | PostgreSQL + documental |
| **E** | [`base-crm`](https://github.com/marksato13/ninjatech-base-crm) | Orientada a eventos + colas | PostgreSQL + Redis |
| **F** | [`base-erp`](https://github.com/marksato13/ninjatech-base-erp) | DDD + hexagonal | PostgreSQL estricta |
| **G** | [`base-marketplace`](https://github.com/marksato13/ninjatech-base-marketplace) | Monorepo + tiempo real | PostgreSQL + Redis + geo |

**Cómo se reparte el trabajo entre la Forja y las bases:**

| | Qué contiene |
|---|---|
| **Forja** | Los paquetes compartidos: tokens, componentes, esquemas. El taller. |
| **Las siete bases** | La estructura y las reglas de cada tipo. Los moldes. |

La integración con paquetes compartidos es el objetivo. El proyecto que copia una plantilla anota en su `PLAN.md` la versión de la Forja y prueba sus cambios de marca y rutas. Al 24 de diciembre de 2026 las siete bases son estructuras documentadas. La Forja ya contiene `paquetes/tokens`; `paquetes/ui` está previsto. La tabla anterior describe arquitecturas de referencia, sujetas al [alcance de cada operación](02-ARQUITECTURAS/README.md).

**Las bases no tienen código en su rama principal.** El código reutilizable se
escribe en la Forja, para no mantener dos versiones de lo mismo.

---

### NinjaTech Arquitectura
Este repositorio. Coordinación y decisiones.

---

## Orden de construcción y por qué

| # | Qué | Por qué en este puesto |
|---|---|---|
| 1 | Landing + corporativo | Lo que más se vende y más rápido se entrega. Financia el resto. |
| 2 | Núcleo de servicios | Autenticación, multi-empresa y colas son el cimiento de los tres siguientes. Hacerlo después obliga a rehacerlos. |
| 3 | Facturación electrónica | El único de la lista que **cambia el modelo de negocio**: convierte proyecto en suscripción. |
| 4 | Portal de cliente | Ya existe a medias en NinjaSec. Se extrae, no se escribe. |
| 5 | Reservas y citas | Demanda alta y constante en clínicas, talleres y servicios |
| 6 | Comercio electrónico | Demanda alta, pero muy competido |

## Lo que deliberadamente no está

| Qué | Por qué no |
|---|---|
| Marketplace | Proyectos grandes, pocos clientes, riesgo de arranque alto |
| Intranet | Se vende, pero cada una es distinta. No se deja plantillar. |
| LMS | Mercado real, pero compite contra Moodle y Classroom gratis |

Se revisa cuando las seis primeras estén cerradas.
