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
| SEC | T-50, T-51, T-52, T-53 · verificar el espinazo |
| SEC | T-55 a T-58 · migrar material existente a la estructura |
| DEV | T-10, T-12, T-13 · núcleo · T-20 · facturación · T-30, T-31 · portal |
| COM | T-40 a T-44 |

**T-50 a T-53 es lo de mayor impacto**: convierte trece laboratorios parados en
un catálogo vendible, y no depende de que nadie decida nada antes.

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

## Bloque 6 · Convertir laboratorios en servicios

Once laboratorios técnicos documentados y ninguno convertido en servicio
vendible. Este bloque cierra esa distancia. Ver [`../07-SERVICIOS/`](../07-SERVICIOS/).

### Primero: verificar que el espinazo se sostiene

Todo el catálogo descansa en que NetBox pueda alimentar a los demás. **Eso hay
que comprobarlo antes de escribir una sola ficha**, no después.

| ID | Tarea | Resp. | Estado |
|---|---|---|---|
| T-50 | Verificar la integración NetBox → Ansible: inventario dinámico. Qué se instala, qué versión, qué limitaciones | DUET | PENDIENTE |
| T-51 | Verificar la integración NetBox → Zabbix: alta y baja automática de hosts y plantillas | DUET | PENDIENTE |
| T-52 | Verificar la integración NetBox → GLPI: qué sincroniza, en qué sentido, y si está mantenida | DUET | PENDIENTE |
| T-53 | Verificar el despliegue de agentes Wazuh por Ansible sobre inventario de NetBox | DUET | PENDIENTE |
| T-54 | Decidir el espinazo definitivo con lo verificado. Si una integración no se sostiene, decidir el reemplazo | MARK | BLOQUEADA (T-50 a T-53) |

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
| T-60 | Implementar el espinazo en el laboratorio propio, de punta a punta | CODE | BLOQUEADA | T-54 |
| T-61 | Secciones de riesgos e incidentes, con lo aprendido en T-60 | DUET | BLOQUEADA | T-60 |

Las fichas se escriben **con el material migrado**, no desde cero. Las secciones
de riesgos e incidentes se dejan vacías hasta T-60: rellenarlas antes de una
implementación real sería especular.

### Lo que conecta esto con el producto

| ID | Tarea | Resp. | Estado | Depende de |
|---|---|---|---|---|
| T-62 | Especificar qué ve el cliente en su portal por cada servicio activo | DUET | BLOQUEADA | T-55 a T-59 |
| T-63 | Especificar cómo la plataforma NinjaSec lee de NetBox, GLPI, Zabbix y Wazuh | DUET | BLOQUEADA | T-54 |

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
