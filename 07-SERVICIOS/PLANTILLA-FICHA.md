# Plantilla de ficha de servicio

Todo servicio del catálogo se documenta con esta estructura, sin saltarse
secciones. Una ficha incompleta significa que el servicio no está listo para
venderse.

El orden no es decorativo: va de lo comercial a lo técnico, porque así se lee
cuando hay un cliente delante.

---

## S-XX · Nombre del servicio

### 1 · Qué resuelve

Una frase, en el lenguaje del cliente. Sin nombres de producto.

> Mal: «Implementación de NetBox como DCIM/IPAM.»
> Bien: «Saber exactamente qué equipos tiene, dónde están y qué dirección usa
> cada uno, sin depender de que alguien se acuerde.»

### 2 · Para quién

Qué tamaño y qué situación de empresa lo necesita. Y **cuándo no vale la pena**:
un servicio que se vende a quien no lo necesita se cancela al tercer mes.

### 3 · Requisitos previos

Lo que debe existir **antes** de empezar. Verificable, no deseable.

| Requisito | Cómo se comprueba |
|---|---|
| | |

Si un requisito no se cumple, no se empieza. Empezar igual es como se queman los
plazos.

### 4 · Qué se entrega

Lista concreta de entregables. El cliente tiene que poder tocarlos.

| Entregable | Formato |
|---|---|
| | |

Un servicio sin entregable tangible se percibe como que no se hizo nada, aunque
funcione perfecto.

### 5 · Procedimiento de implementación

Pasos numerados. Cada uno con:

- **Qué se hace**
- **Desde dónde se ejecuta** (etiqueta de máquina y cuenta)
- **Cómo se comprueba que salió bien**
- **Qué hacer si falla**

```
Paso N · Título
  Máquina:      [etiqueta]
  Acción:       qué se hace
  Comprobación: qué tiene que verse para considerarlo hecho
  Si falla:     qué se revisa
```

La comprobación es obligatoria en cada paso. Un procedimiento sin
comprobaciones no es un procedimiento: es una lista de buenas intenciones.

### 6 · Automatización

Qué parte está automatizada y qué parte sigue siendo manual, **dicho
honestamente**.

| Paso | Automatizado | Con qué |
|---|---|---|
| | | |

La automatización es lo que permite atender a diez clientes con el mismo
esfuerzo que a dos. Lo que no esté automatizado es el techo de cuántos clientes
se pueden tener.

### 7 · Integración con el resto

Cómo se conecta con la fuente de verdad y con los demás servicios.

| Hacia | Qué se sincroniza | En qué sentido |
|---|---|---|
| | | |

### 8 · Qué ve el cliente en su portal

Qué aparece en la plataforma NinjaSec cuando este servicio está activo. **Esto
es lo que justifica el cobro mensual.**

### 9 · Operación continua

Qué hay que hacer después de entregarlo, con qué frecuencia y cuánto cuesta en
horas.

| Tarea | Frecuencia | Horas |
|---|---|---|
| | | |

Sin esta sección no se puede poner precio al mantenimiento, y el mantenimiento
es donde está el negocio.

### 10 · Duración

| Fase | Tiempo |
|---|---|
| Levantamiento | |
| Implementación | |
| Pruebas y entrega | |
| **Total** | |

### 11 · Riesgos conocidos

Lo que ha salido mal antes, o lo que puede salir mal. Con su mitigación.

Esta sección se escribe **después de la primera implementación real**, no antes.
Antes es especulación.

---

## Regla sobre los precios

**Los precios no van en este repositorio.** Es público.

La ficha dice **horas** y **complejidad**. El precio se calcula aparte, por
cliente, y vive en el material comercial privado.
