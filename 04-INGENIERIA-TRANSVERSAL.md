# Ingeniería transversal

Decisiones que no son de arquitectura ni de carpetas, pero que deciden si el
sistema sobrevive en producción o se vuelve inmantenible.

---

## 1 · Datos y migraciones

**Nunca se modifica una tabla a mano en producción.** Cada cambio de base de
datos queda en código, versionado y reversible.

| Stack | Herramienta |
|---|---|
| Python / FastAPI | Alembic |
| Node / NestJS | Prisma Migrate o Drizzle |
| Cualquiera | Flyway |

**Respaldos:** copias automáticas diarias con recuperación a un punto en el
tiempo. Y se prueba restaurar **al menos una vez antes de lanzar**. Un respaldo
que nunca se restauró no es un respaldo: es una suposición.

**Borrado:** en sistemas con valor contable no se borra físicamente. Se usa
borrado lógico o asiento de anulación. Lo que se borró sin rastro no se puede
auditar.

---

## 2 · Observabilidad

Saber qué pasó **antes** de que el cliente llame a reclamar.

| Pieza | Qué resuelve |
|---|---|
| **Captura de errores** (Sentry o equivalente) | Te enteras del fallo en el navegador o el servidor en el momento |
| **Logs estructurados** | JSON con identificador de usuario, de petición y nivel. Permite reconstruir qué hizo alguien antes de un fallo |
| **Monitor de disponibilidad** | Revisa cada minuto si el sistema responde y avisa si cae |

`console.log` no es observabilidad. Un log sin identificador de petición no
sirve para rastrear nada.

---

## 3 · Seguridad práctica

| Medida | Dónde |
|---|---|
| **Límite de peticiones** | Login, registro y todo formulario público. Sin esto, la fuerza bruta es cuestión de tiempo. |
| **Validación en doble capa** | Frontend por experiencia, backend por seguridad |
| **Gestión de secretos** | Variables de entorno o bóveda. Jamás en el repositorio. |
| **Auditoría** | Quién creó, modificó o eliminó cada registro, y cuándo. Inalterable. |

---

## 4 · Entornos

Tres, como mínimo, aislados entre sí:

| Entorno | Para qué | Con qué datos |
|---|---|---|
| **Local** | Desarrollo | Datos ficticios |
| **Pruebas / QA** | Copia idéntica a producción | Datos ficticios |
| **Producción** | Usuarios reales | Datos reales |

**Banderas de funcionalidad:** permiten subir código nuevo apagado y encenderlo
solo para un cliente de prueba. Reducen el riesgo de un lanzamiento grande a
cambio de muy poco trabajo.

**Contratos de API tipados:** si hay TypeScript a los dos lados, o OpenAPI, los
tipos se comparten. Así un cambio de nombre de campo en el backend rompe la
compilación del frontend en vez de romper la pantalla de un cliente.

---

## 5 · Cómo se construye, para no morir antes de lanzar

**Rebanadas verticales.** No tres meses de base de datos, luego tres de backend
y al final el diseño. Una funcionalidad completa de punta a punta en una semana,
y se prueba.

Ejemplo concreto: «crear cliente» con su formulario, su validación, su
endpoint, su tabla, su log de auditoría y su estado vacío. Funcionando. Después
la siguiente.

**Por qué:** una rebanada terminada se puede enseñar, cobrar y corregir. Tres
capas a medias no se pueden ni probar.
