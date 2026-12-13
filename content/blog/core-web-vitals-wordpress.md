---
title: "Core Web Vitals en WordPress: cómo medir y mejorar la velocidad"
slug: core-web-vitals-wordpress
type: post
status: publish
date: 2026-12-16 09:00
excerpt: "Qué son LCP, INP y CLS, cómo medirlos en tu sitio WordPress con datos reales y qué cambios de tema, plugins, imágenes y hosting mejoran cada métrica."
categories: [desarrollo-web]
tags: [core web vitals, wordpress, velocidad web, seo tecnico, inp]
featured_image: images/core-web-vitals-wordpress.png
featured_alt: "Core Web Vitals en WordPress: cómo medir y mejorar LCP, INP y CLS"
seo_title: "Core Web Vitals en WordPress: medir y mejorar | INBOUND"
seo_description: "Guía de Core Web Vitals para WordPress: umbrales de LCP, INP y CLS, cómo medirlos con datos reales y qué arreglar primero en tema, plugins y hosting."
---

Core Web Vitals son las tres métricas con las que Google mide si una página se siente rápida y estable para quien la usa: cuánto tarda en aparecer lo principal (LCP), qué tan rápido responde cuando haces clic o tocas algo (INP) y cuánto se mueve el contenido mientras carga (CLS). Esta guía es para dueños de sitios, responsables de marketing y desarrolladores que tienen un sitio en WordPress y quieren saber dónde están parados y qué arreglar primero.

WordPress merece su propia guía por una razón: es el CMS más usado y, al mismo tiempo, uno de los que peor sale en estas métricas. No porque WordPress sea lento por naturaleza, sino por cómo se suele construir: temas pesados, constructores visuales y una pila de plugins que nadie revisa.

<div class="pm-tldr" markdown="1">
**En resumen:** para aprobar Core Web Vitals, el 75% de las visitas reales debe tener LCP de 2.5 segundos o menos, INP de 200 milisegundos o menos y CLS de 0.1 o menos. Según el Web Almanac 2025, solo el **45%** de los sitios WordPress aprueba en móvil. Mide con datos de campo (Search Console y PageSpeed Insights), ataca primero el LCP con imágenes y hosting, después el INP con menos JavaScript y plugins, y por último el CLS reservando espacio a imágenes, anuncios y fuentes.
</div>

[TOC]

## Qué son las Core Web Vitals y cuáles son los umbrales

Son tres métricas de experiencia de usuario que Google publica en web.dev y usa como parte de sus señales de experiencia de página. Cada una tiene un umbral de "bueno" y uno de "malo", y se evalúan sobre el percentil 75 de las visitas reales, separando móvil y escritorio.

| Métrica | Qué mide | Bueno | Necesita mejorar | Malo |
|---|---|---|---|---|
| LCP (Largest Contentful Paint) | Tiempo hasta que se pinta el elemento principal visible | 2.5 s o menos | De 2.5 a 4 s | Más de 4 s |
| INP (Interaction to Next Paint) | Tiempo de respuesta a clics, toques y teclas | 200 ms o menos | De 200 a 500 ms | Más de 500 ms |
| CLS (Cumulative Layout Shift) | Cuánto se mueve el contenido de forma inesperada | 0.1 o menos | De 0.1 a 0.25 | Más de 0.25 |

Fuente de los umbrales: [web.dev, cómo se definieron los umbrales de Core Web Vitals](https://web.dev/articles/defining-core-web-vitals-thresholds).

El percentil 75 es importante: no basta con que tu página cargue rápido en tu computadora de la oficina. Tres de cada cuatro visitas reales tienen que estar en verde, incluidas las del celular de gama media con datos móviles.

Si leíste guías viejas, verás FID (First Input Delay) en lugar de INP. [INP reemplazó a FID como Core Web Vital el 12 de marzo de 2024](https://web.dev/blog/inp-cwv-march-12). INP es más exigente porque mide todas las interacciones de la visita, no solo la primera, y ahí es donde muchos sitios WordPress con mucho JavaScript se quedan cortos.

## Cómo le va a WordPress en Core Web Vitals

Mal en comparación con otras plataformas, aunque está mejorando. Dos fuentes con datos públicos de Chrome:

- El [capítulo de CMS del Web Almanac 2025](https://almanac.httparchive.org/en/2025/cms) de HTTP Archive calcula que WordPress representa cerca del 64% de los sitios construidos con un CMS y que el 45% de los sitios WordPress aprueba las tres métricas en móvil. En LCP, solo el 53% está en verde.
- Con el informe de tecnologías de Core Web Vitals de junio de 2025, [Search Engine Journal](https://www.searchenginejournal.com/2025-core-web-vitals-cms-rankings/552679/) comparó plataformas. Estos fueron los porcentajes de sitios con buenas Core Web Vitals:

| Plataforma | Sitios con Core Web Vitals buenas (junio de 2025) |
|---|---|
| Duda | 83.63% |
| Shopify | 75.22% |
| Wix | 70.76% |
| Squarespace | 67.66% |
| Drupal | 59.07% |
| WordPress | 43.44% |

Para dar contexto, el [capítulo de rendimiento del Web Almanac 2025](https://almanac.httparchive.org/en/2025/performance), con datos de julio de 2025, reporta que 48% de todos los sitios aprueba en móvil y 56% en escritorio. WordPress está por debajo del promedio de la web.

¿Por qué las plataformas cerradas salen mejor? Porque controlan el hosting, el tema y el código. En WordPress cada sitio decide todo eso, para bien y para mal. Un WordPress bien construido puede estar en verde sin problema; uno armado con un tema multipropósito, un constructor visual y 40 plugins casi nunca lo está.

## Cómo medir las Core Web Vitals de tu sitio WordPress

Usa datos de campo para saber si apruebas y datos de laboratorio para encontrar la causa. Son cosas distintas y conviene no confundirlas.

**Datos de campo** (visitas reales de usuarios de Chrome):

- **Google Search Console, informe de Core Web Vitals.** Agrupa tus URL por estado y por problema, en móvil y escritorio. Es el punto de partida.
- **PageSpeed Insights.** La parte superior, "Descubre qué experimentan tus usuarios reales", muestra datos de campo de la URL o del dominio si hay suficiente tráfico.
- **Chrome UX Report (CrUX).** La fuente pública de esos datos, consultable con su panel o su API.

**Datos de laboratorio** (una prueba simulada):

- **La parte de diagnóstico de PageSpeed Insights y Lighthouse.** Te dice qué recurso es el LCP, qué scripts bloquean y qué elementos se mueven.
- **Chrome DevTools, panel de rendimiento.** Para ver interacciones lentas y qué script las causa, útil sobre todo para INP.

Una regla práctica: si Search Console dice que estás en verde, no persigas el 100 de Lighthouse. Si dice que estás en rojo, usa el laboratorio para encontrar por qué.

También vale la pena medir por plantilla y no por página. En WordPress, el inicio, las entradas del blog, las páginas de servicio y las fichas de producto suelen usar plantillas distintas. Si una plantilla falla, fallan todas las páginas que la usan, y al arreglarla se arreglan todas.

## Cómo mejorar el LCP en WordPress

El LCP se mejora haciendo que el elemento principal, casi siempre la imagen destacada o el bloque de portada, llegue y se pinte lo antes posible. Estas son las palancas, de mayor a menor impacto habitual:

1. **Hosting y caché de página.** Si el servidor tarda en responder, todo lo demás llega tarde. Usa un hosting con PHP actualizado, caché de página completa y, de preferencia, un CDN con nodos cercanos a México. Revisa el tiempo de respuesta del servidor (TTFB) en PageSpeed Insights.
2. **La imagen LCP no debe tener carga diferida.** WordPress agrega `loading="lazy"` a muchas imágenes. Si la imagen principal lo tiene, el navegador la pide tarde. Verifica que la imagen de portada o destacada se cargue sin diferir y, si tu tema lo permite, con prioridad alta (`fetchpriority="high"`).
3. **Imágenes del tamaño correcto y en formato moderno.** Sube imágenes a la medida del contenedor, sirve WebP o AVIF y deja que WordPress genere los tamaños responsivos. Un plugin de optimización de imágenes ayuda, pero no sustituye subir bien desde el principio.
4. **Menos CSS y JavaScript que bloquee el render.** Los temas multipropósito y los constructores visuales cargan estilos y scripts de todos sus módulos en cada página. Desactiva los que no uses y carga solo lo necesario por plantilla.
5. **Fuentes web bajo control.** Aloja las fuentes en tu propio servidor, usa pocas variantes y precarga la principal.

WordPress también ayuda desde el núcleo. La versión 6.8 incorporó la [carga especulativa](https://make.wordpress.org/core/2025/04/16/wordpress-6-8-performance-improvements/), que usa la Speculation Rules API para precargar la página a la que el usuario probablemente va a navegar cuando interactúa con un enlace. No mejora la primera visita, pero sí la navegación entre páginas. Mantener WordPress actualizado es, literalmente, una mejora de velocidad.

## Cómo mejorar el INP en WordPress

El INP se mejora reduciendo el trabajo de JavaScript que el navegador tiene que hacer cuando el usuario interactúa. En WordPress, el problema casi siempre viene de plugins y del constructor visual, no de WordPress en sí.

- **Haz un inventario de plugins.** Para cada uno pregunta: ¿se usa?, ¿carga scripts en todas las páginas aunque solo sirva en una? Formularios, sliders, chats, pop ups y plugins de redes sociales son los sospechosos habituales.
- **Retrasa los scripts de terceros.** Chat, mapas de calor, píxeles de publicidad y widgets pueden cargarse después de la primera interacción o cuando el usuario llega a la sección donde se usan.
- **Evita menús y filtros muy pesados.** Los mega menús con animaciones y los filtros de catálogo que recalculan toda la página en cada clic son causas típicas de INP alto.
- **Revisa con DevTools la interacción lenta.** El panel de rendimiento te muestra qué función tarda. Si es de un plugin, busca una alternativa más ligera o configúralo para cargarse solo donde se necesita.

El estudio de [Search Engine Journal](https://www.searchenginejournal.com/2025-core-web-vitals-cms-rankings/552679/) reportó que 85.89% de los sitios WordPress tenía buen INP en junio de 2025, así que para muchos sitios no es el cuello de botella principal. Pero cuando falla, suele fallar en las páginas que más importan: catálogos, cotizadores y formularios.

## Cómo mejorar el CLS en WordPress

El CLS se corrige reservando el espacio de todo lo que carga después del texto. El Web Almanac 2025 ubica a WordPress alrededor del 84% de sitios con buen CLS en móvil, así que suele ser la métrica más fácil de arreglar.

- **Ancho y alto en todas las imágenes y videos.** WordPress los agrega a las imágenes de la biblioteca de medios, pero no siempre a las que mete un constructor visual o un plugin. Revisa también los iframes de YouTube y mapas.
- **Espacio fijo para anuncios, banners y avisos de cookies.** Si un banner empuja el contenido hacia abajo cuando aparece, suma CLS. Colócalo encima del contenido o resérvale su espacio.
- **Fuentes que no cambien de tamaño al cargar.** Usa una fuente de respaldo con métricas parecidas o ajusta `size-adjust` para que el texto no salte cuando llega la fuente web.
- **Nada de contenido inyectado arriba.** Pop ups, barras de promoción o recomendaciones que se insertan sobre el contenido ya visible son la causa más común de CLS alto.

## Qué arreglar primero: plan de 30 días

Si tienes poco tiempo o presupuesto, este orden suele dar el mayor efecto con el menor esfuerzo:

| Semana | Acción | Métrica que mejora |
|---|---|---|
| 1 | Revisar Search Console, identificar plantillas en rojo y medir TTFB | Diagnóstico |
| 1 | Actualizar WordPress, tema y plugins; activar caché de página y CDN | LCP |
| 2 | Corregir la imagen LCP de cada plantilla: sin carga diferida, con prioridad y tamaño correcto | LCP |
| 2 | Eliminar plugins sin uso y limitar scripts a las páginas donde se necesitan | INP y LCP |
| 3 | Retrasar scripts de terceros (chat, píxeles, widgets) | INP |
| 3 | Reservar espacio a imágenes, iframes, banners y aviso de cookies | CLS |
| 4 | Validar la corrección en Search Console y documentar reglas para el equipo | Mantenimiento |

Ten en cuenta que los datos de campo se actualizan con retraso: después de corregir, Search Console tarda varias semanas en reflejar el cambio. Por eso vale la pena iniciar la validación en cuanto termines.

Si el problema es el tema o el constructor visual, ninguna optimización lo arregla del todo. En ese caso conviene evaluar una reconstrucción por etapas con [growth driven design](https://www.inbound.com.mx/growth-driven-design/) en lugar de un rediseño completo, y aprovechar para incluir la velocidad como requisito desde el [launch pad](https://www.inbound.com.mx/launch-pad-website-growth-driven-design/).

## Errores comunes con Core Web Vitals en WordPress

- **Instalar tres plugins de optimización a la vez.** Se pisan entre sí, duplican minificación y caché, y a veces rompen el sitio. Uno bien configurado es suficiente.
- **Perseguir el puntaje de Lighthouse en lugar de los datos de campo.** El 100 en laboratorio no garantiza aprobar con usuarios reales, y un 70 no significa que repruebes.
- **Optimizar solo la página de inicio.** Google evalúa grupos de URL; tus entradas de blog y páginas de servicio suelen tener más tráfico orgánico que el inicio.
- **Olvidar el móvil.** En México, el 84.6% de las personas de 6 años o más usa teléfono celular, según la [ENDUTIH 2025 del INEGI](https://www.inegi.org.mx/contenidos/saladeprensa/boletines/2026/endutih/ENDUTIH_25.pdf), y es en móvil donde los umbrales cuestan más.
- **Hacerlo una vez y olvidarse.** Cada plugin nuevo, cada script de marketing y cada cambio de tema puede devolverte a rojo. Inclúyelo en tu [auditoría SEO técnica](https://www.inbound.com.mx/auditoria-seo-tecnica-checklist/) periódica.

## Preguntas frecuentes

### ¿Qué son las Core Web Vitals?

Son tres métricas de Google que miden la experiencia de carga, interacción y estabilidad visual de una página: LCP, INP y CLS. Se calculan con datos de visitas reales de Chrome y se consideran buenas cuando el 75% de las visitas está dentro del umbral recomendado.

### ¿Cuáles son los valores buenos de LCP, INP y CLS?

LCP de 2.5 segundos o menos, INP de 200 milisegundos o menos y CLS de 0.1 o menos. Los umbrales son los mismos para móvil y escritorio, pero cada dispositivo se evalúa por separado.

### ¿Las Core Web Vitals afectan el posicionamiento en Google?

Forman parte de las señales de experiencia de página que Google considera, pero la relevancia del contenido pesa más. En la práctica, su mayor efecto está en la conversión: una página lenta o inestable pierde visitantes y contactos aunque aparezca bien posicionada.

### ¿Por qué mi sitio WordPress es lento?

Las causas más frecuentes son un hosting sin caché, un tema o constructor visual pesado, imágenes sin optimizar y demasiados plugins que cargan scripts en todas las páginas. Rara vez es culpa del núcleo de WordPress, que en versiones recientes incluye mejoras de rendimiento.

### ¿Qué plugin uso para mejorar Core Web Vitals en WordPress?

Uno de caché y optimización bien configurado suele bastar, junto con uno de optimización de imágenes si tu hosting no lo resuelve. Más importante que el plugin es quitar lo que sobra: plugins sin uso, scripts de terceros y módulos del tema que no necesitas.

### ¿Cuánto tarda Google en reconocer las mejoras?

Los datos de campo se calculan sobre un periodo móvil de varias semanas, así que el informe de Search Console tarda en reflejar los cambios. Puedes iniciar la validación en cuanto termines las correcciones y revisar el avance cada semana.

## Fuentes

- [How the Core Web Vitals metrics thresholds were defined, web.dev](https://web.dev/articles/defining-core-web-vitals-thresholds)
- [Interaction to Next Paint becomes a Core Web Vital on March 12, web.dev (enero de 2024)](https://web.dev/blog/inp-cwv-march-12)
- [Web Almanac 2025, capítulo CMS, HTTP Archive](https://almanac.httparchive.org/en/2025/cms)
- [Web Almanac 2025, capítulo de rendimiento, HTTP Archive](https://almanac.httparchive.org/en/2025/performance)
- [2025 Core Web Vitals Challenge: WordPress Versus Everyone, Search Engine Journal (agosto de 2025)](https://www.searchenginejournal.com/2025-core-web-vitals-cms-rankings/552679/)
- [Comunicado de prensa ENDUTIH 2025, INEGI (junio de 2026)](https://www.inegi.org.mx/contenidos/saladeprensa/boletines/2026/endutih/ENDUTIH_25.pdf)
- [WordPress 6.8 performance improvements, Make WordPress Core (abril de 2025)](https://make.wordpress.org/core/2025/04/16/wordpress-6-8-performance-improvements/)

**Sigue leyendo:**

- [Auditoría SEO técnica: checklist de 25 puntos para tu sitio](https://www.inbound.com.mx/auditoria-seo-tecnica-checklist/)
- [HubSpot CMS vs. WordPress: cuál conviene a tu empresa](https://www.inbound.com.mx/hubspot-cos-vs-wordpress-cms/)
- [Schema markup: qué datos estructurados agregar y cómo](https://www.inbound.com.mx/schema-markup-datos-estructurados/)

¿Tu sitio WordPress está en rojo y no sabes por dónde empezar? [Pide un diagnóstico gratis](https://www.inbound.com.mx/contacto/) y te decimos qué plantilla, plugin o recurso está frenando tu velocidad.

<script type="application/ld+json">{"@context":"https://schema.org","@type":"FAQPage","mainEntity":[{"@type":"Question","name":"¿Qué son las Core Web Vitals?","acceptedAnswer":{"@type":"Answer","text":"Son tres métricas de Google que miden la experiencia de carga, interacción y estabilidad visual de una página: LCP, INP y CLS. Se calculan con datos de visitas reales de Chrome y se consideran buenas cuando el 75% de las visitas está dentro del umbral recomendado."}},{"@type":"Question","name":"¿Cuáles son los valores buenos de LCP, INP y CLS?","acceptedAnswer":{"@type":"Answer","text":"LCP de 2.5 segundos o menos, INP de 200 milisegundos o menos y CLS de 0.1 o menos. Los umbrales son los mismos para móvil y escritorio, pero cada dispositivo se evalúa por separado."}},{"@type":"Question","name":"¿Las Core Web Vitals afectan el posicionamiento en Google?","acceptedAnswer":{"@type":"Answer","text":"Forman parte de las señales de experiencia de página que Google considera, pero la relevancia del contenido pesa más. En la práctica, su mayor efecto está en la conversión: una página lenta o inestable pierde visitantes y contactos aunque aparezca bien posicionada."}},{"@type":"Question","name":"¿Por qué mi sitio WordPress es lento?","acceptedAnswer":{"@type":"Answer","text":"Las causas más frecuentes son un hosting sin caché, un tema o constructor visual pesado, imágenes sin optimizar y demasiados plugins que cargan scripts en todas las páginas. Rara vez es culpa del núcleo de WordPress, que en versiones recientes incluye mejoras de rendimiento."}},{"@type":"Question","name":"¿Qué plugin uso para mejorar Core Web Vitals en WordPress?","acceptedAnswer":{"@type":"Answer","text":"Uno de caché y optimización bien configurado suele bastar, junto con uno de optimización de imágenes si tu hosting no lo resuelve. Más importante que el plugin es quitar lo que sobra: plugins sin uso, scripts de terceros y módulos del tema que no necesitas."}},{"@type":"Question","name":"¿Cuánto tarda Google en reconocer las mejoras?","acceptedAnswer":{"@type":"Answer","text":"Los datos de campo se calculan sobre un periodo móvil de varias semanas, así que el informe de Search Console tarda en reflejar los cambios. Puedes iniciar la validación en cuanto termines las correcciones y revisar el avance cada semana."}}]}</script>
