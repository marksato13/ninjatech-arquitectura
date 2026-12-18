# Mapa de sistemas

Qué existe en NinjaTech, de qué tipo es y en qué estado está.

> Este repositorio es público. Los sistemas internos se nombran por producto, no
> por repositorio ni por ruta. Quien necesite el código ya sabe dónde está.

---

## Productos propios

### Plataforma NinjaSec
**Tipo C** (portal de cliente) con backoffice.

Plataforma multi-tenant para gestionar clientes, dispositivos, revisiones de
seguridad, tickets, leads y portal de cliente. Es el producto principal.

| | |
|---|---|
| Backend | FastAPI, monolito modular, Python |
| Frontend | Next.js, React, TypeScript |
| Datos | PostgreSQL |
| Despliegue | Docker Compose |
| Estado | **En producción.** Funcionando y en uso. |

Cumple ya: monolito modular por dominios, API aislada, control de acceso por
rol, auditoría de mutaciones, aislamiento por organización.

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
| `landing-corporativo` | A | Andamiaje listo. Falta la dirección visual. |
| Núcleo de servicios | base de C, E, F | Pendiente |
| Facturación electrónica | módulo de F | Pendiente |
| Portal de cliente | C | Pendiente. Se extrae de NinjaSec. |
| Reservas y citas | C | Pendiente |
| Comercio electrónico | C | Pendiente |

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
