# Tareas

Cada tarea tiene un identificador estable. **Para hablar de una tarea se usa su
identificador, nunca su título**, porque los títulos cambian.

## Quién hace qué

| Responsable | Qué puede hacer |
|---|---|
| **DUET** | Investigar, comparar, especificar, redactar, resumir. No escribe código. |
| **CODE** | Implementar, probar, desplegar |
| **MARK** | Decidir, aprobar, dar datos que solo él tiene |

## Estados

`PENDIENTE` · `EN CURSO` · `BLOQUEADA` · `HECHA`

---

## Bloque 1 · Dirección visual

| ID | Tarea | Resp. | Estado | Depende de |
|---|---|---|---|---|
| T-01 | Elegir de 2 a 4 sitios de referencia, con una frase de qué se le envidia a cada uno | MARK | PENDIENTE | — |
| T-02 | Medir las referencias: escala tipográfica, interlineado, medida de línea, espaciado, paleta, radios, duraciones y curvas | DUET | BLOQUEADA | T-01 |
| T-03 | Redactar el sistema de diseño propio, con una línea de porqué por decisión | DUET | BLOQUEADA | T-02 |
| T-04 | Aprobar el sistema de diseño | MARK | BLOQUEADA | T-03 |
| T-05 | Convertir el sistema aprobado en tokens | CODE | BLOQUEADA | T-04 |
| T-06 | Construir la interfaz de `landing-corporativo` sobre los tokens | CODE | BLOQUEADA | T-05 |

---

## Bloque 2 · Núcleo de servicios

| ID | Tarea | Resp. | Estado | Depende de |
|---|---|---|---|---|
| T-10 | Comparar NestJS contra extender el backend FastAPI existente: coste de mantener dos stacks frente a la ganancia real | DUET | PENDIENTE | — |
| T-11 | Decidir el stack del núcleo | MARK | BLOQUEADA | T-10 |
| T-12 | Especificar el modelo multi-empresa: aislamiento, identificador de organización, seguridad a nivel de fila | DUET | PENDIENTE | — |
| T-13 | Especificar roles y permisos según OWASP ASVS | DUET | PENDIENTE | — |
| T-14 | Implementar el núcleo: autenticación, multi-empresa, colas, auditoría | CODE | BLOQUEADA | T-11, T-12, T-13 |

---

## Bloque 3 · Facturación electrónica

Este bloque es el que convierte proyectos en suscripción. Es también el de mayor
riesgo regulatorio: **nada se implementa sin la investigación hecha**.

| ID | Tarea | Resp. | Estado | Depende de |
|---|---|---|---|---|
| T-20 | Investigar el requisito legal vigente en Perú: qué comprobantes, qué empresas están obligadas, desde cuándo | DUET | PENDIENTE | — |
| T-21 | Comparar emisión directa a SUNAT contra usar un OSE: coste, tiempo de integración, responsabilidad | DUET | PENDIENTE | T-20 |
| T-22 | Documentar el formato: UBL 2.1, firma digital, qué se guarda del CDR | DUET | PENDIENTE | T-20 |
| T-23 | Definir el procedimiento de contingencia cuando SUNAT no responde | DUET | PENDIENTE | T-21 |
| T-24 | Decidir el camino de integración | MARK | BLOQUEADA | T-21, T-23 |
| T-25 | Implementar el módulo de facturación | CODE | BLOQUEADA | T-24 |

---

## Bloque 4 · Portal de cliente

| ID | Tarea | Resp. | Estado | Depende de |
|---|---|---|---|---|
| T-30 | Listar qué del portal actual de NinjaSec es reutilizable y qué es específico | CODE | PENDIENTE | — |
| T-31 | Especificar la matriz de aislamiento: qué ve cada rol, qué devuelve 404 | DUET | PENDIENTE | — |
| T-32 | Extraer el portal como plantilla | CODE | BLOQUEADA | T-30, T-31 |

---

## Bloque 5 · Comercial

Lo que Duet puede hacer solo, sin esperar a nadie. **Es donde más rinde.**

| ID | Tarea | Resp. | Estado |
|---|---|---|---|
| T-40 | Brief matinal: correo y calendario priorizados por urgencia real | DUET | PENDIENTE |
| T-41 | Borradores de respuesta a clientes, para revisión. Sin enviar. | DUET | PENDIENTE |
| T-42 | Cierre de semana: a qué se comprometió, qué quedó abierto | DUET | PENDIENTE |
| T-43 | Conversaciones con clientes paradas más de una semana | DUET | PENDIENTE |
| T-44 | Investigar qué cobra la competencia en Lima por cada tipo de sistema del catálogo | DUET | PENDIENTE |
| T-45 | Redactar una plantilla de propuesta comercial por tipo de sistema | DUET | BLOQUEADA (T-44) |

---

## Cómo se reporta

Un reporte de avance se escribe así, y nada más:

```
T-02 · EN CURSO
Medidas 2 de 4 referencias. Falta la tercera y la cuarta.
Hallazgo: las dos usan una escala tipográfica de razón 1.25, no 1.2.
Bloqueo: ninguno.
```

Si hay un bloqueo, se nombra **qué** falta y **de quién** depende. Un reporte
que dice «avanzando» no es un reporte.
