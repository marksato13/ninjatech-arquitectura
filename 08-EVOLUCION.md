# Cómo decidir y ejecutar un cambio

[Mapa](00-MAPA-DE-SISTEMAS.md) · [Tipos A–G](02-ARQUITECTURAS/README.md) · [Catálogo de servicios](07-SERVICIOS/README.md) · [Criterios de operación](04-INGENIERIA-TRANSVERSAL.md)

**Regla de decisión.** Empezar por una acción observable de un usuario, el efecto que se debe conservar y el fallo que más cuesta. Elegir la intervención más pequeña que resuelve el problema con una salida comprobable.

## Dónde hacer cada cambio

| Pregunta | Fuente que se actualiza | Quién valida |
|---|---|---|
| ¿Cómo se clasifica el caso y qué alternativas hay? | Arquitectura, ficha del escenario y decisión técnica. | Responsable de producto y arquitectura. |
| ¿Qué estructura recibe un proyecto nuevo? | Base del tipo correspondiente, con ejemplo de primera entrega. | Persona que arranca un proyecto limpio. |
| ¿Existe una implementación reutilizable? | [Forja](https://github.com/marksato13/ninjatech-forja), con versión, dependencias y prueba de consumo. | Mantenedor y consumidor. |
| ¿Qué hace realmente una aplicación? | Su propio repositorio, rutas, contrato, migraciones, prueba y procedimiento de despliegue. | Equipo del producto. |
| ¿Cómo se opera el servicio que produce la evidencia? | Ficha de servicio y procedimiento de operación. | Responsable de servicio. |

Describir un control aquí establece una expectativa. El repositorio consumidor acredita la versión y el resultado. Los ejemplos públicos usan datos ficticios. Mantener compromisos comerciales y configuraciones reales fuera de las guías abiertas.

## Recorrido de cambio

```mermaid
flowchart TB
    N["Problema medido y responsable"] --> O{"¿Se resuelve con<br/>contenido o configuración?"}
    O -->|Sí| C["Ajuste reversible y previsualización"]
    O -->|No| F["Cambiar una operación completa<br/>en su módulo propietario"]
    F --> R{"¿Otra aplicación necesita<br/>la misma regla y contrato?"}
    R -->|Sí| P["Evaluar versión reutilizable en Forja"]
    R -->|No| L["Mantener la solución local"]
    P --> Q["QA de consumidor y reversión"]
    L --> Q
    C --> Q
    Q --> B{"¿Cumple el resultado<br/>y los límites de acceso?"}
    B -->|Sí| E["Promover, observar y documentar"]
    B -->|No| D["Volver a la última versión válida<br/>y registrar la causa"]
    classDef base fill:#eaf1ff,stroke:#1649a5,color:#0f1c2e
    classDef ok fill:#e0f6f1,stroke:#0f766e,color:#0f1c2e
    class N,O,C,F,R,P,L,Q,B base
    class E ok
```

## Señales que justifican invertir

| Señal y evidencia a recoger | Primera intervención | Escalar si persiste | Cómo comprobar y volver |
|---|---|---|---|
| Ediciones frecuentes bloqueadas por despliegues. Medir espera desde solicitud a publicación. | Separar contenido del componente. Definir revisión y vista previa. | CMS con revisiones y publicación por permiso cuando el negocio necesite autonomía. | Publicar una pieza y recuperar la anterior sin exponer borradores. |
| Archivos agotan disco, capacidad de transferencia o tiempo de recuperación. Medir volumen y duración del ensayo. | Separar metadatos y archivo, política de acceso y copia verificable. | Almacenamiento de objetos. CDN para contenido apto y autorizaciones independientes en descargas privadas. | Cotejar integridad, contar faltantes y mantener lectura del origen durante la transición. |
| Buscar o abrir una ficha supera el objetivo acordado. Medir p95 y consultas. | Paginar, revisar índices y proyección. | Caché con clave por alcance e invalidación, o índice de búsqueda si falla relevancia. | Comparar resultados y permisos antes y después. Desactivar la lectura derivada si entrega datos antiguos. |
| El proveedor demora o repite eventos. Medir pendientes, latencia y duplicados. | Separar el efecto externo y deduplicar por operación. | Persistir intención junto al cambio de negocio y usar un consumidor con reintentos acotados cuando no se pueda perder el envío. | Reproducir demora, caída y duplicado. Pausar el consumidor y conciliar sin repetir el efecto. |
| Dos equipos necesitan publicar de manera independiente o un pico degrada otras funciones. | Separar módulos y medir recursos por operación. | Extraer un proceso o servicio con contrato, dueño y presupuesto de operación. | Mantener el contrato anterior durante la transición. Evitar dos escritores simultáneos del mismo dato. |
| Una organización necesita inicio único y baja centralizada. | Revisar ciclo de alta, vínculo, revocación y recuperación. | Integrar identidad corporativa cuando exista un directorio responsable. | Probar altas, bajas y proveedor caído con cuentas de QA. Mantener contingencia autorizada. |

No hay un número universal de usuarios para justificar una cola, un proveedor o un servicio. Registrar volumen, coste de mantener la opción actual, impacto de fallar y objetivo que debe mejorar.

## Ejemplo de decisión · dos tipos de solicitud

Una consultora publica un catálogo. Un visitante desea una orientación y un cliente busca una oferta que pueda aprobar. Si ambos botones dicen «Cotizar», se pierde la expectativa del siguiente paso.

- **Cambio inicial.** Distinguir «Consultar servicio» de «Solicitar trabajo con cotización». Mostrar responsable, estado, referencia y próximo paso.
- **Evolución.** Si se necesita convertir una consulta, registrar el origen y crear una solicitud formal una sola vez dentro del mismo cliente y organización.
- **Pruebas.** Doble clic, recarga, permiso insuficiente y proveedor de avisos caído. El origen se conserva y la oferta todavía requiere aprobación.
- **Reversión.** Desactivar la nueva acción de conversión. Conservar la consulta y los documentos emitidos con sus referencias.

## Ficha breve para otra decisión

Copiar en el repositorio que es dueño del cambio. Inspirada en [MADR](https://github.com/adr/madr). Una nueva decisión sustituye la anterior mediante un enlace.

| Campo | Completar |
|---|---|
| Identidad | ID, fecha, responsable, estado propuesto, aceptado o sustituido. |
| Necesidad | Actor, disparador, dolor medido y resultado esperado. |
| Reglas | Dato definitivo, derechos, transición permitida, concurrencia y auditoría. |
| Alternativas | Mantener lo actual, ajuste pequeño y cambio estructural. Comparar coste inicial, operación, dependencia y riesgos. |
| Cambio | Contrato anterior y nuevo, consumidores, migración y compatibilidad. |
| Evidencia | Prueba por perfil, fallo parcial, estado de CI y enlace al resultado depurado. |
| Salida | Condición para detener, reversión, responsable y fecha para retirar la versión antigua. |
