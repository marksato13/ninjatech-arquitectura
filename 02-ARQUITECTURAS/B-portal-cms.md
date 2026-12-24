# B · Portal de contenidos y CMS

**Finalidad:** publicación constante, búsqueda rápida y mucho tráfico de
lectura. Medios, blogs, catálogos públicos, bases de conocimiento.

## Cuándo NO usar esto

Si el contenido cambia dos veces al año, es tipo A y montar un CMS es tirar
dinero. Si los lectores necesitan iniciar sesión para ver cosas distintas cada
uno, es tipo C.

## Arquitectura

**CMS desacoplado + renderizado híbrido + caché.** El gestor donde escriben los
editores vive separado de la web pública.

| | |
|---|---|
| Gestor | Payload, Strapi o Sanity |
| Web pública | Next.js con regeneración incremental |
| Base de datos | PostgreSQL |
| Caché | Redis |
| Archivos | Cloudflare R2 o AWS S3, con CDN delante |

## Estructura

```
app/
  [categoria]/[slug]/   Rutas dinámicas
services/
  cms.ts                Única puerta al gestor. Ninguna pantalla lo llama directo
schemas/                Validación de lo que devuelve el gestor
componentes/
  bloques/              Un componente por tipo de bloque del editor
lib/
  cache.ts              Política de caché y de invalidación
  busqueda.ts           Índice y consultas
  almacenamiento.ts     Subida a S3 o R2
```

## Extras propios de este tipo

| Extra | Por qué |
|---|---|
| **Almacenamiento con CDN** | Imágenes, PDF y vídeo salen a S3 o R2. Nunca al servidor web, nunca a la base de datos. |
| **Motor de búsqueda** | Meilisearch o Algolia, o consultas indexadas si el volumen es bajo. Un `LIKE %texto%` sobre una tabla grande se cae solo. |
| **Caché** | Redis para lo que se repite. Es la diferencia entre aguantar una campaña y caerse en ella. |

## Reglas de oro

1. **Jamás guardes multimedia en la base de datos ni en el disco del servidor
   web.** Es el error que más veces hunde un portal: la base crece sin control y
   los respaldos se vuelven impracticables.
2. El bloque dinámico es el contrato entre el editor y el código. Un bloque
   nuevo se añade en los dos sitios a la vez o no se añade.
3. La invalidación de caché se diseña el primer día, no cuando el cliente
   reclame que su artículo no aparece.
4. Lo que devuelve el gestor se valida antes de mostrarlo: puede cambiar sin
   avisar.

## Diseño

Legibilidad por encima de todo: jerarquía tipográfica clara, medida de línea
controlada, navegación por categorías y tarjetas que digan de qué va el
contenido sin tener que entrar.
