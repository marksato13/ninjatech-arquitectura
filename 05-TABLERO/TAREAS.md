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

## Áreas

| Área | Qué cubre | Bloques |
|---|---|---|
| **DEV** | Software: plantillas, núcleo, facturación, portal | 1, 2, 3, 4 |
| **SEC** | Infraestructura y seguridad: el catálogo de servicios | 6 |
| **GOB** | SGSI, auditoría, cumplimiento | 6 (final) |
| **COM** | Comercial y administrativo | 5 |

Hay además un bloque de deuda técnica y de decisiones sobre repositorios que
**no vive aquí** por ser información sensible. Lo lleva Mark en disco.

## Lo que está libre ahora mismo

Si eres un agente buscando por dónde empezar, estas no dependen de nadie:

| Área | Tareas libres |
|---|---|
| SEC | T-55 a T-58 · migrar material existente a la estructura (CODE) · T-60 · espinazo en el laboratorio (CODE) |
| DEV | Ninguna. T-14, T-25 y T-32 esperan un proyecto de cliente que las pida. |

**Para DUET no queda nada libre.** T-40 a T-43 esperan a que se conecten el
correo y el calendario. El bloque 1 está cerrado.

---

## Bloque 1 · Dirección visual

| ID | Tarea | Resp. | Estado | Depende de |
|---|---|---|---|---|
| T-01 | Elegir de 2 a 4 sitios de referencia, con una frase de qué se le envidia a cada uno · [PR 2](https://github.com/marksato13/ninjatech-forja/pull/2) | MARK | HECHA | — |
| T-02 | Medir las referencias: escala tipográfica, interlineado, medida de línea, espaciado, paleta, radios, duraciones y curvas · [PR 8](https://github.com/marksato13/ninjatech-forja/pull/8) | DUET | HECHA | T-01 |
| T-03 | Redactar el sistema de diseño propio, con una línea de porqué por decisión · [PR 9](https://github.com/marksato13/ninjatech-forja/pull/9) | DUET | HECHA | T-02 |
| T-04 | Aprobar el sistema de diseño · [PR 9](https://github.com/marksato13/ninjatech-forja/pull/9) | MARK | HECHA | T-03 |
| T-05 | Convertir el sistema aprobado en tokens · [PR 10](https://github.com/marksato13/ninjatech-forja/pull/10) | CODE | HECHA | T-04 |
| T-06 | Construir la interfaz de `landing-corporativo` sobre los tokens · [PR 11](https://github.com/marksato13/ninjatech-forja/pull/11) | CODE | HECHA | T-05 |

---

## Bloque 2 · Núcleo de servicios

| ID | Tarea | Resp. | Estado | Depende de |
|---|---|---|---|---|
| T-10 | Comparar NestJS contra extender el backend FastAPI existente: coste de mantener dos stacks frente a la ganancia real | DUET | HECHA | — |
| T-11 | Decidir el stack del núcleo | MARK | HECHA | T-10 |
| T-12 | Especificar el modelo multi-empresa: aislamiento, identificador de organización, seguridad a nivel de fila | DUET | HECHA | — |
| T-13 | Especificar roles y permisos según OWASP ASVS | DUET | HECHA | — |
| T-14 | Implementar el núcleo: autenticación, multi-empresa, colas, auditoría | CODE | BLOQUEADA: falta un proyecto que lo pida | T-11, T-12, T-13 |

---

## Bloque 3 · Facturación electrónica

Este bloque es el que convierte proyectos en suscripción. Es también el de mayor
riesgo regulatorio: **nada se implementa sin la investigación hecha**.

| ID | Tarea | Resp. | Estado | Depende de |
|---|---|---|---|---|
| T-20 | Investigar el requisito legal vigente en Perú: qué comprobantes, qué empresas están obligadas, desde cuándo | DUET | HECHA | — |
| T-21 | Comparar emisión directa a SUNAT contra usar un OSE: coste, tiempo de integración, responsabilidad | DUET | HECHA | T-20 |
| T-22 | Documentar el formato: UBL 2.1, firma digital, qué se guarda del CDR | DUET | HECHA | T-20 |
| T-23 | Definir el procedimiento de contingencia cuando SUNAT no responde | DUET | HECHA | T-21 |
| T-24 | Decidir el camino de integración | MARK | HECHA | T-21, T-23 |
| T-25 | Implementar el módulo de facturación · [primer tramo](https://github.com/marksato13/ninjatech-forja/pull/3) | CODE | BLOQUEADA: falta un proyecto que lo pida | T-24 |

---

## Bloque 4 · Portal de cliente

| ID | Tarea | Resp. | Estado | Depende de |
|---|---|---|---|---|
| T-30 | Listar qué del portal actual de NinjaSec es reutilizable y qué es específico | CODE | HECHA | — |
| T-31 | Especificar la matriz de aislamiento: qué ve cada rol, qué devuelve 404 | DUET | HECHA | — |
| T-32 | Extraer el portal como plantilla · [kit de despliegue](https://github.com/marksato13/ninjatech-forja/pull/4) | CODE | BLOQUEADA: falta un proyecto que lo pida | T-30, T-31 |

---

## Bloque 5 · Comercial

Lo que Duet puede hacer solo, sin esperar a nadie. **Es donde más rinde.**

| ID | Tarea | Resp. | Estado |
|---|---|---|---|
| T-40 | Brief matinal: correo y calendario priorizados por urgencia real | DUET | PENDIENTE |
| T-41 | Borradores de respuesta a clientes, para revisión. Sin enviar. | DUET | PENDIENTE |
| T-42 | Cierre de semana: a qué se comprometió, qué quedó abierto | DUET | PENDIENTE |
| T-43 | Conversaciones con clientes paradas más de una semana | DUET | PENDIENTE |
| T-44 | Investigar qué cobra la competencia en Lima por cada tipo de sistema del catálogo | DUET | HECHA |
| T-45 | Redactar una plantilla de propuesta comercial por tipo de sistema | DUET | HECHA |

---

## Bloque 6 · Convertir laboratorios en servicios

Once laboratorios técnicos documentados y ninguno convertido en servicio
vendible. Este bloque cierra esa distancia. Ver [`../07-SERVICIOS/`](../07-SERVICIOS/).

### Primero: verificar que el espinazo se sostiene

Todo el catálogo descansa en que NetBox pueda alimentar a los demás. **Eso hay
que comprobarlo antes de escribir una sola ficha**, no después.

| ID | Tarea | Resp. | Estado |
|---|---|---|---|
| T-50 | Verificar la integración NetBox → Ansible: inventario dinámico. Qué se instala, qué versión, qué limitaciones | DUET | HECHA |
| T-51 | Verificar la integración NetBox → Zabbix: alta y baja automática de hosts y plantillas | DUET | HECHA |
| T-52 | Verificar la integración NetBox → GLPI: qué sincroniza, en qué sentido, y si está mantenida | DUET | HECHA |
| T-53 | Verificar el despliegue de agentes Wazuh por Ansible sobre inventario de NetBox | DUET | HECHA |
| T-54 | Decidir el espinazo definitivo con lo verificado. Si una integración no se sostiene, decidir el reemplazo | MARK | HECHA |

**Regla para T-50 a T-53:** se reporta qué está **documentado oficialmente**,
qué es de la comunidad y qué no existe. Una integración que solo aparece en un
blog de 2021 no es una integración: es un riesgo.

### En paralelo: migrar lo que ya existe

Los trece repositorios ya tienen la estructura estándar creada y **vacía**. La
mayoría trae además material de runbook en carpetas con otros nombres.

**Esto no es escribir, es migrar.** No depende de T-50 a T-54 y se puede hacer
ya.

| ID | Tarea | Resp. | Estado |
|---|---|---|---|
| T-55 | Migrar el material existente de **S-01 y S-02** a la estructura estándar | CODE | PENDIENTE |
| T-56 | Migrar el de **S-05 · Automatización** | CODE | PENDIENTE |
| T-57 | Migrar el de **S-03 · Monitoreo** y **S-04 · Detección** | CODE | PENDIENTE |
| T-58 | Migrar el resto de servicios de red, identidad y nube | CODE | PENDIENTE |

Regla de cada migración: **no puede quedar el mismo procedimiento en dos
sitios.** Si queda duplicado, el repositorio está peor que antes.

### Después: las fichas y el espinazo

| ID | Tarea | Resp. | Estado | Depende de |
|---|---|---|---|---|
| T-59 | Fichas comerciales de S-01, S-02 y S-05 | DUET | BLOQUEADA | T-55, T-56 |
| T-60 | Implementar el espinazo en el laboratorio propio, de punta a punta | CODE | PENDIENTE | T-54 |
| T-61 | Secciones de riesgos e incidentes, con lo aprendido en T-60 | DUET | BLOQUEADA | T-60 |

Las fichas se escriben **con el material migrado**, no desde cero. Las secciones
de riesgos e incidentes se dejan vacías hasta T-60: rellenarlas antes de una
implementación real sería especular.

### Lo que conecta esto con el producto

| ID | Tarea | Resp. | Estado | Depende de |
|---|---|---|---|---|
| T-62 | Especificar qué ve el cliente en su portal por cada servicio activo | DUET | BLOQUEADA | T-55 a T-59 |
| T-63 | Especificar cómo la plataforma NinjaSec lee de NetBox, GLPI, Zabbix y Wazuh | DUET | HECHA | T-54 |

**T-62 y T-63 son las que convierten instalaciones en suscripción.** Sin portal,
el cliente paga una vez. Con portal, paga todos los meses porque todos los meses
ve algo.

### Gobierno, donde está el margen

| ID | Tarea | Resp. | Estado | Depende de |
|---|---|---|---|---|
| T-64 | Ficha de **S-12 · Acompañamiento SGSI** ISO 27001 | DUET | BLOQUEADA | T-55 a T-59 |
| T-65 | Ficha de **S-13 · Auditoría de sistemas** | DUET | BLOQUEADA | T-55 |
| T-66 | Redactar el argumento comercial: por qué los servicios técnicos abren la puerta a los de gobierno | DUET | BLOQUEADA | T-64, T-65 |

No se puede auditar lo que no está inventariado ni monitoreado. Esa dependencia
técnica **es** el argumento de venta.

---

## Entregables de Duet

Cerradas el 19 de diciembre de 2026.

| ID | Entregable |
|---|---|
| T-10 | https://claude.ai/artifact/VU7RxHdJbysZ5V6gNrE2tD · Recomienda extender FastAPI |
| T-12 | https://claude.ai/artifact/48wMUdwG7RNorEfbpPcw8u · Esquema compartido + RLS forzado |
| T-13 | https://claude.ai/artifact/LyW4gy3vAS396ed8esQiAC · ASVS 5.0.0, nivel L2 + 5 de L3 |
| T-20 a T-23 | Reportes en el chat de Duet · Fuentes oficiales SUNAT |
| T-31 | https://claude.ai/artifact/J65VAZR7rWcKGcm4NEAJxs · Actualizada a los dos roles de cliente aprobados |
| T-44 | https://claude.ai/artifact/RgtSpbger44gXDiHFJK2sh · Precios publicados en Lima |
| T-45 | https://claude.ai/artifact/MqhodTPb9x8qUj6pXLsUoj · 4 plantillas completas + 5 cortas |
| T-50 a T-53 | Reportes en el chat de Duet · Espinazo aguanta en 3 de 4 |
| T-30 | https://claude.ai/artifact/6t2pqz3Ea442gWLxEKAuZj · Qué del portal actual se reutiliza y qué es específico |
| T-63 | https://claude.ai/artifact/1B1C8Q54XCV2MecvqCkUtG · 6 decisiones de MARK dentro del doc y 3 puntos a probar en T-60 |

Con esto pasan a PENDIENTE las decisiones de MARK: T-11 (stack del núcleo),
T-24 (directo a SUNAT, OSE o PSE) y T-54 (espinazo).

Las decisiones que dejan estos entregables están juntas, con recomendación, en
https://claude.ai/artifact/SupcHr28EkT2xMuLWT4nnv. Quedan 20 pendientes.

## Decisiones de MARK

| ID | Fecha | Decisión |
|---|---|---|
| T-11 | 19 dic 2026 | Extender el backend FastAPI existente. No se abre NestJS. |
| T-24 | 19 dic 2026 | Integración por OSE: la empresa genera y firma el comprobante; el OSE lo valida y emite el CDR. |
| T-54 | 19 dic 2026 | NetBox 4.5 como versión base. GLPI queda fuera del espinazo por ahora, solo como mesa de ayuda con su propio inventario. |
| T-12, T-30, T-63 | 19 dic 2026 | Aislamiento: base compartida con RLS forzado; base propia solo si el contrato lo exige. En la plantilla, `organization_id` es la empresa cliente. py-00 no se toca ahora. |
| T-13 | 19 dic 2026 | Nivel de seguridad: ASVS L2 más cinco requisitos de L3. |
| T-13, T-45 | 19 dic 2026 | MFA obligatoria también para usuarios cliente. |
| T-12, T-13 | 19 dic 2026 | Acceso de soporte a la empresa del cliente: máximo 8 horas, renovable, aprobado por el administrador del cliente. |
| T-30, T-31 | 19 dic 2026 | Dos roles de cliente: administrador y usuario. |
| T-04 | 24 dic 2026 | Sistema de diseño de la Forja aprobado. |
| T-14, T-25, T-32 | 24 dic 2026 | En pausa hasta que un proyecto de cliente las pida. |
| — | 24 dic 2026 | Archivar los siete repositorios `ninjatech-base-*`. La Forja es el único punto de partida del código. |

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
