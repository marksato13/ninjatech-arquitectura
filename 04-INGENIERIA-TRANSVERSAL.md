# Ingeniería transversal · de la decisión a la prueba

[Mapa](00-MAPA-DE-SISTEMAS.md) · [Capas](03-CAPAS-BASE.md) · [Evolución](08-EVOLUCION.md)

Para cada flujo anotar responsable, expectativa de servicio, riesgo, evidencia y fecha de revisión. En una web estática se puede justificar que una capa no aplica. En un sistema con escritura, toda transición crítica debe poder probarse sin información de clientes.

## 1 · Datos y migraciones

| Tema | Decisión de proyecto | Criterio de aceptación |
|---|---|---|
| Cambios de esquema | Migraciones versionadas, revisadas y probadas. Elegir la herramienta del stack, por ejemplo [Alembic](https://alembic.sqlalchemy.org/en/latest/tutorial.html) para SQLAlchemy. | Una base nueva y una copia sintética de la versión anterior llegan al esquema esperado. |
| Cambio incompatible | Agregar el campo nuevo, admitir ambas versiones, completar datos, validar y después retirar el anterior. Definir reparación hacia delante cuando una reversión pierda datos. | El consumidor anterior sigue operando durante la transición y se ensaya el regreso antes del retiro. |
| Dinero | Importe [decimal exacto](https://www.postgresql.org/docs/16/datatype-numeric.html) o unidades menores enteras, moneda y política de redondeo por operación. | Suma de líneas, impuestos y total coinciden. Probar límites y conciliación. |
| Tiempo | Distinguir [instante, fecha civil y zona](https://www.postgresql.org/docs/16/datatype-datetime.html). Guardar instantes en UTC, mostrarlos en la zona del usuario (`America/Lima` en Perú) y conservar la zona de cortes comerciales y recurrencias. | El vencimiento de una oferta no cambia de día al consultarla desde otra zona. |
| Concurrencia | Aplicar transacción y restricción, versión optimista o bloqueo según la regla. Reintento con identificador de operación. | Dos confirmaciones concurrentes producen un único movimiento válido. |
| Aislamiento | Autorizar el objeto con el contexto de organización en consultas, adjuntos, exportaciones y tareas. Evaluar [políticas por fila](https://www.postgresql.org/docs/16/ddl-rowsecurity.html) como protección adicional. | Probar con dos organizaciones, el rol real de aplicación y usuarios de distinto alcance. |
| Retención | Acordar por clase de dato qué se corrige, anonimiza, anula o elimina, con validación del responsable correspondiente. | La trazabilidad exigida sobrevive sin conservar información personal innecesaria. |

**Recuperación.** Acordar cuántos datos se pueden perder (RPO) y cuánto se puede tardar en restaurar (RTO). Con esos objetivos fijar frecuencia, ubicación independiente, acceso y retención de base, archivos y configuración recuperable. Una copia diaria por sí sola deja intervalos sin cubrir. En PostgreSQL la [recuperación a un punto en el tiempo](https://www.postgresql.org/docs/16/continuous-archiving.html) necesita una copia base y archivo continuo de WAL. Una exportación lógica aislada sirve para otro tipo de restauración.

**Ensayo mínimo.** Restaurar en un entorno aislado, comprobar una relación y abrir su archivo adjunto. Anotar última operación recuperada, tiempo real y brecha frente a los objetivos. Repetir al cambiar el almacenamiento o el procedimiento.

## 2 · Observabilidad y auditoría

| Señal | Ejemplo | Respuesta esperada |
|---|---|---|
| Disponibilidad | Página pública, lectura no sensible por API y estado de dependencias | Distinguir fallo de proxy, aplicación o datos. Elegir intervalo según el impacto. |
| Latencia y volumen | Percentil 95 del trámite, tasa de error, antigüedad del envío más antiguo | Comparar con la línea base, acordar cuándo alertar y a quién. |
| Trazas y eventos | [Correlación](https://www.w3.org/TR/trace-context/) entre petición, trabajo y proveedor | Seguir un error sin copiar mensajes privados. |
| Auditoría | Actor autorizado, alcance, acción, objeto, resultado y hora | Restringir modificación y acceso. Probar integridad, retención y manejo de fallos antes de afirmar inmutabilidad. |

Usar una lista explícita de campos para [registros seguros](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html). Omitir secretos, tokens y cuerpos sensibles. Separar el diagnóstico técnico de la evidencia del negocio. Enviar alertas con responsable, enlace al procedimiento y criterio de cierre.

## 3 · Entrega por ambientes

- **Desarrollo.** Datos ficticios y pruebas rápidas. Para sitios estáticos puede bastar una previsualización aislada.
- **QA.** Probar la versión candidata, migraciones, cambios de sesión, contratos y proveedores de prueba. Igualar componentes relevantes de producción y documentar diferencias. Usar claves y datos independientes.
- **Producción.** Promover una versión aprobada, comprobar el recorrido esencial y observar el resultado. Conservar una salida practicable si falla.

Los [secretos](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html) se inyectan por ambiente, con responsable de rotación. Aplicar límites a formularios, validación en servidor y permisos por acción. Las [banderas de función](https://openfeature.dev/docs/reference/intro/) controlan disponibilidad. Mantener autorización independiente. Registrar dueño, valor por defecto, fecha de retiro y comportamiento si la interfaz y el servidor discrepan.

## 4 · Puertas de calidad por cambio

| Cambio | Probar antes de promover | Si falla |
|---|---|---|
| Interfaz | Accesibilidad, estados, rutas, enlaces, regresión de la acción principal | Reponer vista anterior y conservar datos válidos. |
| API | Comparar contrato, probar cliente anterior, permisos y errores | Mantener temporalmente el contrato compatible. |
| Tarea externa | Éxito, caída, reintento y entrega repetida | Pausar consumidor y conciliar operaciones pendientes antes de reanudar. |
| Datos | Migración desde versiones soportadas, concurrencia y restauración | Aplicar el procedimiento ensayado para ese cambio. |

**Qué probar primero.** Unitarias para reglas de negocio y utilidades, integración para comprobar que las capas se entienden y extremo a extremo para los caminos que el cliente recorre. Empezar por los caminos críticos, no por el 100 % de cobertura.

Registrar cada control como **pasó**, **falló** o **no ejecutado** con motivo y evidencia. Una prueba omitida deja un riesgo que el responsable debe conocer.

## 5 · Entrega vertical

Un primer caso para un CRM es crear y recuperar un cliente. Incluye formulario accesible, contrato, permisos, persistencia, auditoría, prevención de duplicados, vista de resultado y prueba con dos organizaciones. Presentar ese recorrido a quien lo operará antes de ampliar el módulo. La duración depende de dependencias y riesgo.
