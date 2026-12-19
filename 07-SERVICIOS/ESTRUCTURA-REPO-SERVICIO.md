# Estructura estándar de un repositorio de servicio

Todos los repositorios de servicio de NinjaSec adoptan esta estructura. La misma
en los once, sin variaciones.

**Por qué la misma:** cuando hay que entrar a resolver algo, nadie quiere
averiguar primero dónde guardó las cosas el que lo montó. Si en todos el
procedimiento de recuperación está en `02-RUNBOOK/05-reversion.md`, se llega
ahí sin pensar.

---

## El árbol

```
ninjasec-<servicio>/
│
├── README.md                     Qué es, para quién, en qué estado
│
├── 01-DOCUMENTACION/             QUÉ ES  ·  se lee con tiempo
│   ├── arquitectura.md           Cómo está montado y por qué
│   ├── decisiones.md             Qué se descartó y por qué
│   ├── topologia.md              Dónde encaja en la red del cliente
│   └── diagramas/
│
├── 02-RUNBOOK/                   QUÉ HAGO  ·  se lee bajo presión
│   ├── 00-requisitos-previos.md  Qué debe existir antes de empezar
│   ├── 01-implementacion.md      Paso a paso, con comprobación por paso
│   ├── 02-verificacion.md        Cómo se demuestra que quedó bien
│   ├── 03-operacion.md           Qué se hace cada día, semana y mes
│   ├── 04-incidentes.md          Qué hacer cuando falla
│   └── 05-reversion.md           Cómo deshacerlo sin dejar restos
│
├── 03-AUTOMATIZACION/
│   ├── README.md                 Qué está automatizado y qué NO
│   ├── ansible/
│   └── scripts/
│
├── 04-INTEGRACION/
│   ├── entrada.md                De dónde recibe datos
│   ├── salida.md                 A quién se los entrega
│   └── portal.md                 Qué ve el cliente en la plataforma
│
├── 05-COMERCIAL/                 INTERNO · nunca sale del repositorio privado
│   ├── ficha-servicio.md         Según 07-SERVICIOS/PLANTILLA-FICHA.md
│   ├── guion-venta.md            Cómo se explica a quien firma
│   ├── objeciones.md             Lo que preguntan y qué se responde
│   ├── estimacion-horas.md       Implementación y operación mensual
│   └── entregables.md            Qué recibe el cliente, en qué formato
│
└── 06-EVIDENCIAS/                Capturas y salidas REALES de implementaciones
```

---

## Qué va en cada parte, y qué no

### 01-DOCUMENTACION · qué es

Lo que ya tienes en los repositorios actuales va casi todo aquí. Describe el
sistema y las decisiones.

`decisiones.md` es el que más se agradece al año siguiente: **qué se descartó y
por qué**. Sin eso, alguien vuelve a proponer lo mismo que ya se descartó y
nadie recuerda la razón.

### 02-RUNBOOK · qué hago

Esta es la carpeta que no existe hoy en ningún repositorio, y es la que
convierte el laboratorio en servicio.

Se escribe para alguien que **no estuvo** en la implementación original.

| Archivo | Lo que decide si sirve |
|---|---|
| `00-requisitos-previos.md` | Cada requisito con **cómo se comprueba**. «Debe haber conectividad» no es un requisito; «`ping` a la puerta de enlace responde desde la VLAN de gestión» sí. |
| `01-implementacion.md` | Cada paso con máquina, acción, **comprobación** y qué hacer si falla |
| `02-verificacion.md` | Qué tiene que verse para firmar la entrega. Es lo que se enseña al cliente. |
| `03-operacion.md` | Lo de cada día, semana y mes, **con las horas que cuesta**. Sin esto no se puede cobrar mantenimiento. |
| `04-incidentes.md` | Síntoma → causa probable → qué revisar → cómo se arregla |
| `05-reversion.md` | **El que nadie escribe y el que salva.** Cómo se deshace sin dejar restos. |

`05-reversion.md` merece la insistencia: es lo que permite probar en producción
sin miedo, y por tanto lo que permite entregar rápido. Un servicio que no se
puede deshacer se implementa con lentitud, porque nadie se atreve.

### 03-AUTOMATIZACION

El `README.md` dice, con honestidad, **qué sigue siendo manual**.

Lo que no esté automatizado es el techo de cuántos clientes puedes atender. Si
instalar un agente toma media hora manual, diez clientes son cinco horas cada
vez que haya que actualizar.

### 04-INTEGRACION

Cómo encaja en el espinazo. Ver [`README.md`](README.md).

`portal.md` es el que enlaza con el producto: qué aparece en la plataforma
NinjaSec cuando este servicio está activo. **Es lo que justifica la mensualidad.**

### 05-COMERCIAL · interno

Nunca sale del repositorio privado. Nada de esto se copia al repositorio público
de arquitectura.

`objeciones.md` es el más rentable de escribir: las PYMEs preguntan casi siempre
lo mismo («¿y si se cae?», «¿nos deja amarrados a ustedes?», «¿por qué pagar
todos los meses?»). Tener la respuesta escrita y acordada ahorra la mitad de una
reunión.

`estimacion-horas.md` lleva **horas, no precios**. El precio se calcula por
cliente a partir de las horas.

### 06-EVIDENCIAS

Capturas y salidas de implementaciones **reales**. Se añaden después de cada
una, no antes.

Es lo que convierte una propuesta en creíble: no «implementamos Wazuh», sino
«así se ve el panel de un cliente de su tamaño al mes de instalado».

---

## La regla de honestidad

Una sección que no se ha hecho se marca `PENDIENTE`. **No se rellena de relleno.**

Un runbook con pasos inventados es peor que no tener runbook: con uno vacío
sabes que tienes que pensar; con uno inventado, lo sigues y rompes algo.

Lo mismo con `06-EVIDENCIAS`: una captura de laboratorio presentada como
implementación de cliente es una mentira comercial, y se descubre.

---

## Antes de escribir nada: migrar

La mayoría de los repositorios **ya tienen material de runbook**, en carpetas
con otros nombres. Reescribirlo sería tirar trabajo hecho y, peor, producir dos
versiones del mismo procedimiento que se contradicen al tercer mes.

El orden correcto es:

1. **Inventariar** qué hay ya en el repositorio y a qué archivo de la estructura
   corresponde
2. **Mover** el contenido existente al archivo que le toca
3. **Marcar** lo que falte dentro de cada archivo, no el archivo entero
4. **Dejar una nota** en la ubicación antigua diciendo a dónde se movió, para
   que nadie siga editando la copia vieja

Solo lo que no exista en ninguna parte se escribe de cero.

**Comprobación antes de dar por migrado un repositorio:** no debe quedar ningún
procedimiento duplicado en dos sitios. Si queda, el repositorio está peor que
antes de empezar.

---

## Orden de llenado

No se llenan los once a la vez ni las seis carpetas de golpe.

| Orden | Qué | Por qué |
|---|---|---|
| 1 | `02-RUNBOOK/00` y `01` | Sin requisitos previos y procedimiento no se puede implementar dos veces igual |
| 2 | `02-RUNBOOK/02` verificación | Sin esto no se puede entregar ni cobrar |
| 3 | `05-COMERCIAL/ficha-servicio.md` | Con 1 y 2 hechos, la ficha se escribe sola |
| 4 | `04-INTEGRACION/` | Cuando el espinazo esté verificado |
| 5 | `02-RUNBOOK/03`, `04` y `05` | Operación, incidentes y reversión |
| 6 | `03-AUTOMATIZACION/` | Se automatiza lo que ya se hizo a mano dos veces |
| 7 | `06-EVIDENCIAS/` | Después de la primera implementación real |

**El punto 6 tiene su razón:** automatizar un procedimiento que nunca se ejecutó
a mano produce automatización que no funciona. Primero se hace dos veces, luego
se automatiza lo que dolió.
