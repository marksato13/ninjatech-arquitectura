# NinjaTech · Arquitectura

Repositorio de coordinación. Aquí vive **qué se está construyendo, con qué
arquitectura y por qué**. No hay código: hay decisiones.

Existe para que cualquiera que llegue a trabajar en NinjaTech, persona o agente,
sepa en una lectura dónde está cada cosa y qué sigue.

## Para quién

| Lector | Qué hace aquí |
|---|---|
| **Claude Duet** | Lee el tablero, propone, especifica, investiga y reporta avance. No escribe código. |
| **Claude Code** | Lee la arquitectura antes de construir. Implementa. |
| **Mark** | Decide. Lo que no está aquí, no está decidido. |

## Cómo se lee

| Archivo | Qué responde |
|---|---|
| [`00-MAPA-DE-SISTEMAS.md`](00-MAPA-DE-SISTEMAS.md) | Qué sistemas existen y en qué estado está cada uno |
| [`01-ESTANDARES.md`](01-ESTANDARES.md) | Qué estándares seguimos y de dónde salen |
| [`02-ARQUITECTURAS/`](02-ARQUITECTURAS/) | Cómo clasificar un producto mixto por las operaciones que controla |
| [`03-CAPAS-BASE.md`](03-CAPAS-BASE.md) | Qué responsabilidades revisar y qué capas necesita el recorrido |
| [`04-INGENIERIA-TRANSVERSAL.md`](04-INGENIERIA-TRANSVERSAL.md) | Datos, observabilidad, seguridad y entornos |
| [`05-TABLERO/`](05-TABLERO/) | Qué se está haciendo ahora y qué sigue |
| [`06-PARA-DUET.md`](06-PARA-DUET.md) | Instrucciones específicas para el agente de oficina |
| [`07-SERVICIOS/`](07-SERVICIOS/) | El catálogo de servicios de infraestructura y seguridad |
| [`08-EVOLUCION.md`](08-EVOLUCION.md) | Cuándo modificar un flujo, sustituir una tecnología o extraer un servicio |

## Las dos mitades del negocio

| | Qué es | Dónde |
|---|---|---|
| **Software** | Sistemas a medida para clientes | [`02-ARQUITECTURAS/`](02-ARQUITECTURAS/) |
| **Servicios** | Infraestructura y seguridad gestionadas | [`07-SERVICIOS/`](07-SERVICIOS/) |

Se tocan en un punto: la plataforma NinjaSec es el portal donde el cliente ve lo
que los servicios producen. Esa es la pieza que convierte instalaciones sueltas
en suscripción mensual.

## La regla que rige este repositorio

> **Elegir la arquitectura exacta según la complejidad real, no según la
> ambición.**

Usar arquitectura de ERP para una web corporativa cuesta meses. Usar
arquitectura de web corporativa para un ERP hace que el sistema colapse al
crecer. Las dos son el mismo error con signo distinto, y el segundo no se nota
hasta que ya es caro.

Por eso [`02-ARQUITECTURAS/`](02-ARQUITECTURAS/) tiene un archivo por tipo de
sistema, y cada uno empieza diciendo **cuándo NO usarlo**.

## Qué no va en este repositorio

Es público. Nunca entra aquí:

- Credenciales, tokens, claves ni cadenas de conexión
- Nombres, datos o documentos de clientes reales
- Rutas locales de la máquina de nadie
- Nombres o URLs de repositorios privados
- Precios acordados con un cliente concreto

Si hace falta registrar algo de eso, va al disco de Mark, no aquí.
