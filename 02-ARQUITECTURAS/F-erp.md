# F · ERP · inventario, facturación, contabilidad

**Finalidad:** control financiero, trazabilidad exacta, cumplimiento tributario
y procesos operativos.

## Cuándo NO usar esto

Casi siempre. Esta es la arquitectura más cara de construir y de mantener, y
aplicarla a algo que no lo necesita cuesta meses. Solo entra aquí un sistema
donde **un error de datos cuesta dinero real**: stock negativo, caja
descuadrada, factura mal emitida.

## Arquitectura

**Monolito modular con DDD + arquitectura hexagonal.** Cada área es un módulo
aislado que se comunica con los demás por contratos estrictos.

| | |
|---|---|
| Backend | FastAPI (núcleo de Ninja Tech, T-11), por dominios |
| Base de datos | PostgreSQL, relacional estricta, transacciones ACID |
| Colas | Para reportes pesados y emisión de documentos |
| Multi-empresa | Desde el día uno, no añadido después |

## Estructura

```
domains/
  inventario/         Stock, almacenes y movimientos
  facturacion/        Comprobantes electrónicos
  compras/            Órdenes, recepciones y proveedores
  contabilidad/       Asientos, plan de cuentas y cierres
shared/
  audit-logs/         Registro inalterable
  tenancy/            Aislamiento multi-empresa. Toda consulta filtra por empresa
  money/              Tipos de dinero. Nunca flotante.
jobs/
  reportes/           PDF y Excel pesados, en segundo plano
```

## Las cuatro reglas que no se negocian

**1 · Nunca se borra físicamente.** Borrado lógico o asiento de anulación. Un
registro contable borrado es un agujero en la auditoría.

**2 · Transacciones ACID y control de concurrencia.** Dos vendedores no pueden
vender la misma última unidad. Se resuelve con bloqueo optimista o pesimista
según el caso (Fowler), no con suerte.

**3 · Auditoría inalterable.** Quién creó, modificó o eliminó cada registro, y
cuándo. Solo se añade, nunca se edita.

**4 · El dinero en `DECIMAL` o en céntimos enteros.** Jamás en coma flotante.
`0.1 + 0.2` no es `0.3`, y eso descuadra una caja.

Las reglas de negocio viven en la capa de servicio, no en el controlador. La tasa
del IGV se guarda con su fecha de vigencia y el redondeo tributario se define una
sola vez.

## Extras propios de este tipo

| Extra | Por qué |
|---|---|
| **Generador de documentos** | Facturas, boletas, guías, en PDF. En segundo plano, no en la petición. |
| **Exportación a Excel** | El contador lo va a pedir. Siempre. |
| **Multi-empresa** | Varias empresas o sucursales en el mismo sistema, con datos completamente aislados |

## El caso peruano: facturación electrónica

Esta es la parte que convierte un ERP en un producto vendible en Perú, y la que
casi nadie integra:

| Pieza | Qué es |
|---|---|
| **Comprobantes** | Factura, boleta, nota de crédito, nota de débito, guía de remisión |
| **Formato** | XML UBL 2.1, firmado digitalmente |
| **Envío** | A SUNAT directamente o a través de un OSE |
| **Respuesta** | CDR, que hay que guardar: es el comprobante de que se aceptó |
| **Contingencia** | Qué pasa cuando SUNAT no responde. Tiene que estar resuelto antes de lanzar. |

**Es obligatorio por ley.** Por eso convierte un proyecto de una sola vez en una
suscripción mensual: el cliente no puede dejar de usarlo.

## Diseño

Tablas con filtros múltiples, atajos de teclado, formularios rápidos de captura
y consistencia absoluta entre pantallas.

Quien usa un ERP lo usa ocho horas al día. Prioriza la velocidad de captura
sobre cualquier otra cosa.
