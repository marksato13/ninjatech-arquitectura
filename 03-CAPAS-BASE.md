# Capas base

Lo que lleva **todo** proyecto de NinjaTech, sea una landing de una página o un
ERP. Si falta una de estas, el proyecto no está terminado.

Van separadas del código visual. La razón es simple: lo visual se rehace cada
dos años, lo de abajo no.

---

## 1 · Autenticación y autorización

Inicio de sesión, recuperación de clave, sesiones y **control de permisos por
rol**: qué puede ver y qué puede editar cada quien.

```
auth/
  sesion.ts          Emisión y validación de sesión (JWT u OAuth)
  roles.ts           Definición de roles y de qué puede cada uno
  guardia.ts         El punto por donde pasa toda ruta protegida
```

**La regla que no se negocia:** toda ruta protegida valida rol **y** pertenencia
(`organization_id` o equivalente). Un dato de otro cliente devuelve **404**, no
403: un 403 confirma que ese registro existe.

Referencia: OWASP ASVS, capítulos de autenticación y control de acceso.

---

## 2 · Capa de API

Un lugar centralizado donde se hacen las peticiones. **Nunca** una llamada HTTP
dentro de un botón o de una pantalla.

```
services/
  cliente-http.ts    Instancia única: URL base, cabeceras, manejo de error
  clientes.ts        Un archivo por dominio
  facturas.ts
```

**Por qué importa:** cuando cambie la URL base, la cabecera de autenticación o
el manejo de errores (y va a cambiar), se toca un archivo y no cuarenta.

---

## 3 · Gestión de estado

Datos globales del navegador: usuario conectado, carrito, filtros activos.

**El error común:** meter en el estado global datos que vienen del servidor. Eso
no es estado, es caché, y se maneja con la herramienta de consultas (TanStack
Query o equivalente), no con un almacén global.

| Va al almacén global | Va a la capa de consultas |
|---|---|
| Usuario conectado y su rol | La lista de clientes |
| Tema claro u oscuro | El detalle de una factura |
| Carrito antes de confirmar | Resultados de una búsqueda |

---

## 4 · Validaciones y esquemas

Reglas compartidas que aseguran que un dato es válido **antes** de enviarlo.

```
schemas/
  cliente.ts         Zod: el mismo esquema valida el formulario y la respuesta
  factura.ts
```

**Validación en doble capa, siempre:** en el frontend es experiencia de usuario;
en el backend es seguridad. Nunca se confía en lo que llega del navegador. Son
dos validaciones distintas con propósitos distintos, no una repetida.

---

## 5 · Utilidades

Funciones reutilizables: formato de fecha, de moneda, validación de RUC y DNI,
cálculo de IGV.

```
utils/
  moneda.ts          Formato de soles. Montos en enteros, nunca en flotante.
  fecha.ts           Guardar en UTC, mostrar en America/Lima.
  documento.ts       Validación de RUC (11 dígitos) y DNI (8 dígitos)
  tributario.ts      IGV al 18 %
```

**Dos trampas peruanas que cuestan caro:**

- **El dinero nunca va en `float`.** Se usa `DECIMAL` exacto o enteros en
  céntimos. Un redondeo mal hecho descuadra una caja y eso se ve en una
  auditoría.
- **Las fechas se guardan en UTC** y se convierten a hora local solo al
  mostrarlas. Perú no tiene horario de verano, lo que da una falsa sensación de
  que da igual. Deja de dar igual el día que entra un cliente de otro país.

---

## 6 · Estados de interfaz

Toda vista que muestre datos tiene, como mínimo, **tres estados más** del que se
diseña:

| Estado | Qué ve el usuario |
|---|---|
| **Vacío** | Aún no hay registros. Debe decir qué hacer para que los haya. |
| **Cargando** | Esqueletos, no una pantalla en blanco. |
| **Error** | Qué pasó y qué puede hacer. Nunca un código técnico a secas. |

Diseñar solo el caso ideal lleno de datos produce una pantalla que se ve bien en
captura y falla en el primer día real.
