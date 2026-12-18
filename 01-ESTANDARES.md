# Estándares que seguimos

Nada de lo que hay aquí es invención propia. Cada decisión de estructura viene
de un estándar reconocido, y se cita para que cualquiera pueda ir a la fuente y
discutirla.

Un estándar citado se puede rebatir. Una decisión sin fuente solo se puede
obedecer.

---

## 1 · Interfaz y sistema de diseño

| Estándar | Autor / cuerpo | Qué nos obliga |
|---|---|---|
| **Atomic Design** | Brad Frost | Dividir la interfaz en átomos (botón, campo), moléculas (buscador), organismos (cabecera), plantillas y páginas. De ahí nace `componentes/ui/`. |
| **Design Tokens** | W3C Design Tokens Community Group; Salesforce Lightning | Color, tipografía y espaciado viven en archivos propios (`tokens.json`, variables CSS), no incrustados en componentes. Es lo que permite reusar un sistema entre proyectos y entre Figma y el código. |
| **WCAG 2.2** | W3C | Contraste mínimo, operación por teclado, foco visible, nombres accesibles. No es opcional ni es "para después". |

**Consecuencia práctica:** si para cambiar el color de marca de un proyecto hay
que tocar más de un archivo, los tokens están mal hechos.

---

## 2 · Arquitectura de frontend

| Estándar | Autor | Qué nos obliga |
|---|---|---|
| **Bulletproof React** | Alan Alickovic | Estructura por funcionalidad (`features/`), capa de API aislada, estado y pruebas separados. Referencia principal para apps escalables. |
| **Feature-Sliced Design** | Comunidad FSD | Capas estrictas: `app`, `pages`, `widgets`, `features`, `entities`, `shared`. Para portales y CRMs complejos, donde el crecimiento por funcionalidad se desordena solo. |
| **Screaming Architecture** | Robert C. Martin | Las carpetas de primer nivel deben gritar **de qué trata el negocio** (`facturacion/`, `inventario/`, `clientes/`), no qué framework se usó. |

**Consecuencia práctica:** si al abrir el repositorio lo primero que se ve es
`components/`, `hooks/` y `utils/`, el proyecto grita «React». Debería gritar
«facturación».

---

## 3 · Backend y sistemas empresariales

| Estándar | Autor | Qué nos obliga |
|---|---|---|
| **Patterns of Enterprise Application Architecture** | Martin Fowler · [catálogo](https://martinfowler.com/eaaCatalog/) | Service Layer (las reglas de negocio no viven en el controlador), Repository (la base de datos se aísla), Optimistic / Pessimistic Lock (control de concurrencia). |
| **Domain-Driven Design** | Eric Evans | Dividir en contextos delimitados. Ventas, Contabilidad y Almacén son mini-sistemas con contratos entre ellos, no tablas sueltas de un mismo saco. |
| **Clean Architecture** | Robert C. Martin | El núcleo del negocio no conoce la base de datos ni el framework. |
| **Arquitectura Hexagonal** | Alistair Cockburn | Todo lo externo (pasarela de pago, correo, API de terceros) entra por un adaptador, nunca directo. De ahí `adapters/` e `integrations/`. |
| **Enterprise Integration Patterns** | Gregor Hohpe y Bobby Woolf | Cómo se diseñan webhooks, colas y sincronización entre sistemas. |

**Consecuencia práctica:** si cambiar de proveedor de correo obliga a tocar
código de negocio, el adaptador no existe.

---

## 4 · Operación, nube y seguridad

| Estándar | Cuerpo | Qué nos obliga |
|---|---|---|
| **The Twelve-Factor App** | Comunidad cloud | Configuración por variables de entorno, logs a la salida estándar, procesos sin estado, paridad entre entornos. |
| **OWASP ASVS** | OWASP | Cómo se estructura autenticación, control de acceso por rol y auditoría inalterable. |
| **OWASP Top 10** | OWASP | El mínimo que se revisa antes de exponer algo a internet. |
| **Well-Architected Framework** | AWS · Google Cloud · Azure | Cuándo toca CDN, almacenamiento de objetos, caché y alta disponibilidad. |

**Consecuencia práctica:** una clave en el repositorio es un incumplimiento, no
un descuido.

---

## 5 · Qué estándar domina cada rol

Si en algún momento hay que contratar o repartir trabajo, estos son los términos
exactos que se piden:

| Rol | Debe dominar |
|---|---|
| Diseño UI/UX | Atomic Design · Design Tokens · WCAG |
| Frontend | Bulletproof React · Feature-Sliced Design · gestión de estado |
| Backend | Clean Architecture · DDD · patrones de Fowler |
| DevOps / Nube | Twelve-Factor · CI/CD · OWASP Top 10 y ASVS |
