# C · Portal de cliente y autoservicio

**Finalidad:** usuarios externos autenticados que consultan lo suyo, descargan
documentos o pagan. Portales de soporte, banca, educación, comercio
electrónico.

## Cuándo NO usar esto

Si nadie inicia sesión, es tipo A o B. Si quien entra es personal interno de una
sola empresa, es tipo D (intranet) y conviene conectarlo al directorio de la
empresa en vez de montar usuarios propios.

## Arquitectura

**Monolito modular + API + BFF.** Un solo despliegue, dividido por dominios
dentro. Un backend para el frontend que arma exactamente lo que cada pantalla
necesita, en vez de que el navegador haga seis llamadas.

| | |
|---|---|
| Backend | FastAPI (núcleo de Ninja Tech, T-11), modular |
| Frontend | Next.js |
| Base de datos | PostgreSQL |
| Sesión | JWT de vida corta con refresco |

## Estructura

```
features/
  auth/               Entrada, recuperación de clave, sesión y refresco
  perfil/             Datos del cliente y sus contactos
  documentos/         Descarga con enlaces firmados
  pagos/              Estado de pagos y comprobantes
  tickets/            Solicitudes de soporte y su seguimiento
services/
  api/                Un archivo por dominio
middleware/
  rbac.ts             Rol y pertenencia, en una sola puerta.
                      Toda ruta protegida pasa por aquí
```

## Lo que de verdad decide si esto funciona

**El aislamiento entre clientes.** Todo lo demás es secundario.

| Medida | Qué impide |
|---|---|
| Filtro por pertenencia en **toda** consulta | Que un cliente vea datos de otro |
| Seguridad a nivel de fila en la base de datos | Que un error de código se convierta en fuga |
| **404 en vez de 403** para datos ajenos | Confirmar que un registro existe |
| Auditoría de toda mutación | No poder reconstruir qué pasó |

Esa es la diferencia entre un portal y una demanda.

## Extras propios de este tipo

| Extra | Por qué |
|---|---|
| **Flujos paso a paso** | Un cliente externo no recibe capacitación. Si no se entiende solo, no se usa. |
| **Estados explícitos** | Pagado, pendiente, enviado, rechazado. Con color **y** con texto, nunca solo con color. |
| **Descarga de documentos** | Enlaces firmados y temporales, nunca una URL pública adivinable. |

## Reglas de oro

1. La experiencia aquí depende de que el sistema **nunca** falle en una
   transacción ni exponga un dato ajeno. Invierte ahí antes que en animaciones.
2. Todo lo que el cliente ve, lo ve también el equipo interno. Dos vistas de los
   mismos datos, un solo origen.
3. Sin capacitación previa. Si hace falta explicarlo por teléfono, está mal
   diseñado.

## Estado en NinjaTech

Existe ya a medias dentro de la plataforma NinjaSec. **Se extrae, no se
reescribe.**
