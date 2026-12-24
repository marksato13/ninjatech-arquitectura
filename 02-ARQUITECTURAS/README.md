# Arquitecturas por tipo de sistema

[Mapa de sistemas](../00-MAPA-DE-SISTEMAS.md) · [Decisiones y cambios](../08-EVOLUCION.md)

Se clasifica cada operación por el dato que controla. Un producto puede combinar varias letras. Definir la principal por el resultado contratado y documentar las interfaces con las secundarias.

## Árbol de decisión

1. Identifica el resultado y quién tiene permiso de confirmarlo. Señala el sistema que conserva el dato definitivo.
2. Si el producto decide saldos, existencias o documentos contables, aplica los controles de **F** a esa escritura. Si otro sistema confirma, documenta el intercambio y la conciliación.
3. Si intervienen dos partes independientes que publican, contratan o liquidan, evalúa **G**. Distingue coordinación, cobro y administración del saldo.
4. Para el resto, separa seguimiento comercial **E**, trabajo interno **D**, autoservicio externo **C**, publicación editorial **B** y presencia pública **A**.
5. Elige el componente mínimo que completa el primer recorrido. Registra las necesidades que justificarían ampliar la base.

## Cuadro comparativo

| Tipo y ficha de referencia | Qué debe funcionar primero | Qué se puede diferir hasta tener evidencia |
|---|---|---|
| [A · Web corporativa](A-web-corporativa.md) | Publicar una oferta rápida y accesible, recibir una consulta. | Sesiones y editor propio si la actualización es ocasional. |
| [B · Portal y CMS](B-portal-cms.md) | Preparar, revisar, publicar y recuperar una versión. | CMS desacoplado, búsqueda dedicada, Redis o CDN por volumen y canales. |
| [C · Portal de cliente](C-portal-cliente.md) | Mostrar información privada según titular y organización. | Backend específico por interfaz si hay consumidores con necesidades distintas. |
| [D · Intranet](D-intranet.md) | Aprobar una solicitud con autorización interna y bajas controladas. | Servicios independientes si tienen equipos o disponibilidad diferentes. |
| [E · CRM](E-crm.md) | Asignar una oportunidad y hacer seguimiento hasta el cierre. | Cola distribuida cuando haya reintentos durables o saturación medible. |
| [F · ERP](F-erp.md) | Cerrar una transacción consistente y rastreable bajo concurrencia. | Extracción de dominios hasta estabilizar sus límites y conciliación. |
| [G · Marketplace](G-marketplace.md) | Coordinar dos roles, reserva y confirmación sin duplicados. | Actualización en tiempo real, geolocalización y reparto de pagos según contrato. |

Las tecnologías de cada ficha son alternativas de referencia. El alcance aprobado de cada caso especifica cuáles aplicar, cuáles omitir y cómo demostrar el resultado.

## Dos casos para calibrar

**Una tienda con ERP externo.** El catálogo es A o B, el historial de pedidos es C y la gestión del stock pertenece al ERP. Ante un corte de conexión, conservar el estado «pendiente de confirmación» y conciliar con el ERP antes de comprometer unidades.

**Una consultora.** La web A capta una consulta, el equipo E trabaja la oportunidad, el panel interno D coordina la entrega y el portal C comparte evidencia autorizada. Incorporar B si se delega la edición. Los datos privados de entrega requieren una autorización independiente para aparecer como caso público.

## Lo que todos comparten

Revisar [capas](../03-CAPAS-BASE.md) y [operación](../04-INGENIERIA-TRANSVERSAL.md). El [mapa](../00-MAPA-DE-SISTEMAS.md) indica qué plantillas de la Forja están listas. Una estructura documentada y una plantilla ejecutable representan niveles de avance diferentes.
