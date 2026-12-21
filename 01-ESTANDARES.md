# Referencias de ingeniería y cómo aplicarlas

[Mapa de sistemas](00-MAPA-DE-SISTEMAS.md) · [Capas](03-CAPAS-BASE.md) · [Operación](04-INGENIERIA-TRANSVERSAL.md) · [Cómo evaluar un cambio](08-EVOLUCION.md)

Hay tres niveles de decisión. Una especificación fija un lenguaje común, una guía propone patrones y el equipo elige convenciones para cada proyecto. La ruta `features/`, por ejemplo, es una convención. Al adoptar una práctica, indicar qué problema resuelve, la fuente, la versión relevante y una prueba.

## Diseño y frontend

| Referencia | En qué ayuda | Evidencia que pedir |
|---|---|---|
| [Atomic Design · Brad Frost](https://atomicdesign.bradfrost.com/chapter-2/) | Distinguir componentes básicos, combinaciones y páginas. Empezar con los que se repiten. | Una etiqueta de estado se reconoce en tabla, ficha y pantalla pequeña. |
| [Design Tokens Community Group · formato 2025.10](https://www.designtokens.org/tr/2025.10/) | Compartir nombres semánticos de color, espaciado y tipografía. Es un informe de grupo comunitario. | Cambiar la marca en el origen y verificar foco, contraste y estados. |
| [WCAG 2.2 · W3C](https://www.w3.org/TR/WCAG22/) | Fijar criterios verificables de accesibilidad. Acordar nivel y alcance. | Recorrer el formulario con teclado, identificar errores y volver al campo. |
| [Bulletproof React](https://github.com/alan2207/bulletproof-react/blob/master/docs/project-structure.md) y [Feature-Sliced Design](https://feature-sliced.design/docs/reference/layers) | Elegir una organización por función y fijar dependencias permitidas. | Sustituir una vista sin duplicar llamadas HTTP ni reglas de negocio. |
| [Screaming Architecture · Robert C. Martin](https://blog.cleancoder.com/uncle-bob/2011/09/30/Screaming-Architecture.html) | Conservar el vocabulario del negocio incluso dentro de un framework. | Una persona nueva ubica la conversión de una cotización a orden. |

## Negocio e integración

| Referencia | Aplicación | Comprobación |
|---|---|---|
| [Service Layer](https://martinfowler.com/eaaCatalog/serviceLayer.html) y [patrones empresariales de Fowler](https://martinfowler.com/eaaCatalog/) | Reunir la operación y definir su transacción. Incorporar repositorios o bloqueo cuando simplifiquen un riesgo real. | Dos confirmaciones concurrentes tienen un único efecto. |
| [Contextos delimitados de DDD](https://martinfowler.com/bliki/BoundedContext.html) | Definir quién es responsable de cada término. Una solicitud de servicio y una orden aprobada tienen estados diferentes. | Contrato de traspaso con responsable y regla de rechazo. |
| [Arquitectura hexagonal · Cockburn](https://alistair.cockburn.us/hexagonal-architecture/) y [Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html) | Aislar la política de negocio del proveedor cuando tenga sentido. | Cambiar el transporte del correo manteniendo la vigencia y el uso único del enlace. |
| [Enterprise Integration Patterns · receptor idempotente](https://www.enterpriseintegrationpatterns.com/patterns/messaging/IdempotentReceiver.html) | Identificar entregas repetidas y efectos ya aplicados. | La misma notificación recibida dos veces produce una sola transición. |
| [OpenAPI](https://spec.openapis.org/oas/latest.html) | Publicar operaciones, esquemas y errores para consumidores identificados. | Comparar versiones y ejecutar el consumidor anterior con la API candidata. |

## Operación, seguridad y arquitectura

| Referencia | Qué adoptar según el escenario |
|---|---|
| [Twelve-Factor](https://12factor.net/es/) y [OpenTelemetry](https://opentelemetry.io/docs/concepts/signals/) | Configuración por ambiente, procesos reproducibles y señales útiles para diagnosticar fallos. |
| [OWASP ASVS](https://github.com/OWASP/ASVS) y [OWASP Top 10](https://owasp.org/www-project-top-ten/) | El Top 10 sirve para orientar riesgos. Elegir requisitos versionados de ASVS y registrar verificación y excepciones. Evitar declarar cumplimiento sin evaluación. |
| [AWS](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html), [Google Cloud](https://cloud.google.com/architecture/framework) y [Azure](https://learn.microsoft.com/en-us/azure/well-architected/) | Revisar fiabilidad, operación, seguridad y coste. Anotar el límite observado antes de introducir un componente de infraestructura. |
| [C4](https://c4model.com/diagrams), [arc42](https://github.com/arc42/arc42-template) y [MADR](https://github.com/adr/madr) | Mostrar contexto y contenedores, documentar restricciones y registrar decisiones. Para un cambio pequeño basta una ficha breve. |

## Qué entrega cada especialidad

- **Diseño y frontend** entregan flujo, estados, accesibilidad y prueba del consumidor.
- **Backend y datos** entregan contrato, reglas de autorización, transacción, migración y manejo de reintentos.
- **Plataforma y QA** entregan ambiente reproducible, pruebas, señales de alerta, recuperación y límites de lo verificado.
- **Producto y negocio** acuerdan el resultado, las exclusiones y quién puede aceptar o revertir el cambio.

Cada equipo puede cubrir varios roles. Registrar la responsabilidad concreta en la [ficha de evolución](08-EVOLUCION.md).
