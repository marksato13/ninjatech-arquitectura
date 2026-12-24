# Capas por responsabilidad

[Tipos de sistema](02-ARQUITECTURAS/README.md) · [Criterios de entrega](04-INGENIERIA-TRANSVERSAL.md) · [Evaluar un cambio](08-EVOLUCION.md)

Cada proyecto revisa estas responsabilidades. Se implementan solo las que requiere el recorrido. Una página estática con un enlace de contacto puede prescindir de usuarios, API propia y almacenamiento persistente. Una descarga privada requiere autorización del servidor desde la primera entrega.

## 1 · Autenticación y autorización

El proveedor de identidad acredita a la persona. El servidor comprueba cuenta habilitada, organización, acción y relación con el objeto antes de devolver datos o cambiar un estado. La visibilidad del menú ayuda a orientarse. También hay que probar las rutas directas y las descargas.

| Decisión | Comprobación en QA |
|---|---|
| Una entrada y varios perfiles | El servidor determina el destino. Un usuario dado de baja pierde el acceso según la política de sesiones. |
| Acceso a un documento | El propietario lo descarga. Otro cliente o aliado sin asignación recibe una denegación sin datos del recurso. |
| Respuesta de error | Según el [contrato HTTP](https://www.rfc-editor.org/rfc/rfc9110.html#name-403-forbidden), distinguir falta de autenticación de acceso denegado. Usar 404 si la política requiere ocultar la existencia del recurso. |

Elegir controles verificables de [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/). El nombre de una carpeta y el uso de un proveedor de identidad no demuestran aislamiento.

## 2 · Capa de API y servicio de negocio

Ejemplo para una cotización. Los nombres son ilustrativos. Conviene mantener la convención de cada base.

```text
frontend/
  cotizaciones/vista          estados, formulario y acciones
  cotizaciones/api            contrato del recurso y errores
  compartido/http             sesión, tiempo de espera y correlación
backend/
  cotizaciones/rutas          valida datos y contexto de la petición
  cotizaciones/servicio       autoriza, controla transición y transacción
  cotizaciones/datos          consultas con alcance de organización
  integraciones/correo        adapta el proveedor
tests/
  cotizaciones                aceptación, permisos y concurrencia
```

Las llamadas a la API van en su propia capa, un archivo por dominio, nunca dentro de un botón. La interfaz solicita la operación. El servicio controla que una cotización aún esté vigente y se confirme una sola vez. El proveedor de correo puede fallar después. La aplicación conserva el resultado comercial y permite reintentar únicamente la notificación.

## 3 · Gestión de estado

| Dato | Responsable | Cuándo limpiarlo o actualizarlo |
|---|---|---|
| Campo sin guardar o diálogo | Vista local | Cancelar o confirmar. Avisar si se perderán cambios. |
| Filtros y página no sensibles | URL si son compartibles | Al cambiar el contexto o limpiar filtros. |
| Perfil, permisos, lista y detalle | API y caché de consulta por identidad y organización | Invalidar al guardar, salir o cambiar de organización. La autorización se comprueba en el servidor. |
| Preferencia común de interfaz | Estado compartido si varias vistas la usan | Restablecer al cambiar de usuario si es personal. |

## 4 · Validación y contrato

El cliente orienta con errores por campo. El servidor valida forma, límites, valores permitidos, permisos, reglas de negocio y unicidad. La base protege las invariantes que deben sobrevivir a dos solicitudes simultáneas. Un esquema de creación y una respuesta de lectura pueden exponer campos diferentes.

En una API con varios lenguajes, registrar el esquema en [OpenAPI](https://spec.openapis.org/oas/latest.html), comprobar compatibilidad en CI y probar el consumidor anterior. Compartir tipos solo donde se puedan mantener y regenerar.

## 5 · Utilidades y reglas

Colocar formato de moneda, fecha, traducción de errores y validación de RUC y DNI en utilidades pequeñas. Conservar cálculo de precio, tasas vigentes y fecha de vencimiento en el dominio responsable. Guardar la moneda y definir precisión y redondeo. Distinguir instantes UTC de fechas civiles y de horarios pactados en una zona. [Criterios de datos y migración](04-INGENIERIA-TRANSVERSAL.md).

## 6 · Estados de interfaz

| Situación | Resultado visible y prueba |
|---|---|
| Cargando | Mantener contexto y anunciar progreso. Bloquear el envío repetido. |
| Vacío | Explicar cómo crear el primer registro si está permitido. Distinguir filtros sin coincidencias. |
| Error o conexión perdida | Preservar el trabajo en curso de forma segura. Confirmar el resultado antes de reenviar. |
| Sin permiso | Explicar la vía de acceso sin revelar datos del titular. |
| Conflicto de edición | Mostrar que existe una versión nueva y permitir cotejar antes de sobrescribir. |
| Éxito | Mostrar referencia y siguiente acción. Al recargar debe persistir el mismo resultado. |

Recorrer con teclado, comprobar foco y lectura en móvil. [Referencias de diseño y desarrollo](01-ESTANDARES.md).
