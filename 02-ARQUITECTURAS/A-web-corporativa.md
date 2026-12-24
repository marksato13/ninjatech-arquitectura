# A · Web corporativa y landing page

**Finalidad:** presencia, posicionamiento, velocidad y captación de contactos.

## Cuándo NO usar esto

Si el cliente necesita que alguien inicie sesión y vea **lo suyo**, esto no es
una web corporativa: es un portal de cliente, y va al tipo C.

## Arquitectura

**JAMstack / generación estática.** Las páginas se pre-renderizan a HTML y se
sirven desde una red de distribución. No hay servidor que mantener ni que se
caiga.

| | |
|---|---|
| Framework | Astro o Next.js con exportación estática |
| Base de datos | **Ninguna.** Contenido en JSON o Markdown versionado |
| Despliegue | Cualquier hosting estático o CDN |
| Coste de operación | Casi cero |

## Estructura

```
contenido/
  sitio.json          Todo lo que el sitio dice. Si falta un dato, falla el build,
                      no la presentación ante el cliente.
componentes/
  ui/                 Átomos y moléculas
  secciones/          Organismos: portada, servicios, preguntas
app/                  Rutas
lib/
  analitica.ts        Carga diferida, respetando consentimiento
  seo.ts              Metadatos, OpenGraph, datos estructurados
  formularios.ts      Envío por webhook
publico/              Imágenes, siempre con ancho y alto declarados
```

## Extras propios de este tipo

| Extra | Por qué |
|---|---|
| **SEO y metadatos** | Sitemap automático, OpenGraph, datos estructurados de organización local. Es el único motivo por el que el cliente paga. |
| **Analítica** | Integración limpia, cargada después del contenido. Nunca bloqueando el render. |
| **Formularios por webhook** | El formulario de contacto va directo al correo o a una herramienta externa. **No se monta una base de datos para guardar diez mensajes al mes.** |

## Reglas de oro

1. **No construyas un panel de administración** si el contenido cambia dos veces
   al año. Editar un JSON versionado es más rápido, más barato y no se hackea.
2. Si el cliente va a editar contenido cada semana, ya no es tipo A: es tipo B.
3. El rendimiento es la funcionalidad. Una corporativa lenta no cumple su único
   propósito.

## Medida de éxito

| Qué se mide | Objetivo |
|---|---|
| Contactos recibidos al mes | Lo acuerda el cliente antes de empezar |
| Núcleos web vitales | En verde en móvil, con datos de campo |
| Peso de la portada | Lo menor posible sin sacrificar lo que vende |

Las métricas de rendimiento solo se reportan **medidas**. Un número que no se
midió no se publica.
