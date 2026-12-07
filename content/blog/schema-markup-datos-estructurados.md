---
title: "Schema markup: qué datos estructurados agregar y cómo"
slug: schema-markup-datos-estructurados
type: post
status: publish
date: 2026-12-09 09:00
excerpt: "Qué datos estructurados siguen dando resultados enriquecidos en Google en 2026, cuáles ya no, cómo implementarlos en JSON-LD y qué pasa con la búsqueda con IA."
categories: [seo]
tags: [schema markup, datos estructurados, json-ld, seo tecnico, resultados enriquecidos]
featured_image: images/schema-markup-datos-estructurados.png
featured_alt: "Schema markup: qué datos estructurados agregar a tu sitio y cómo hacerlo"
seo_title: "Schema markup: qué datos estructurados agregar | INBOUND"
seo_description: "Qué schema markup agregar a tu sitio en 2026: tipos que Google aún muestra, los que retiró, ejemplos en JSON-LD, herramientas de prueba y errores comunes."
---

El schema markup, o datos estructurados, es un código que agregas a tus páginas para decirle a los buscadores qué es cada cosa: tu empresa, un artículo, un evento, un producto o una reseña. Esta guía es para responsables de marketing, desarrolladores y dueños de negocio en México que quieren saber qué marcado vale la pena implementar hoy, después de dos años en los que Google retiró varios tipos de resultados enriquecidos.

La respuesta corta es que el schema sigue siendo útil, pero ya no es una colección de trucos para ganar estrellas y preguntas desplegables en Google. Hoy sirve para que tu negocio sea identificable sin ambigüedad, para conservar los resultados enriquecidos que siguen vigentes y para que tu información básica sea consistente en todos lados. Aquí verás qué tipos agregar según tu negocio, cuáles ya no tienen caso, cómo implementarlos y cómo probarlos.

<div class="pm-tldr" markdown="1">
**En resumen:** Google admite hoy 25 funciones con datos estructurados en su galería oficial; FAQ, HowTo y otros tipos ya no aparecen. Para una empresa de servicios en México, la base es **Organization** o **LocalBusiness** en el inicio, **Article** y **BreadcrumbList** en el blog, y **Event** o **VideoObject** si publicas eventos o videos. Usa JSON-LD, marca solo lo que se ve en la página y prueba con la herramienta oficial. Google aclara que la búsqueda con IA no exige ningún schema especial.
</div>

[TOC]

## Qué es el schema markup y para qué sirve

Es un vocabulario compartido, el de [Schema.org](https://schema.org/docs/schemas.html), para describir el contenido de una página en un formato que las máquinas entienden. Google lo define en su [introducción a los datos estructurados](https://developers.google.com/search/docs/appearance/structured-data/intro-structured-data) como un formato estandarizado para dar información sobre una página y clasificar su contenido.

Sirve para tres cosas:

- **Resultados enriquecidos.** Google puede mostrar tu página con elementos extra: el logo de tu empresa, la fecha y hora de un evento, la miniatura de un video o el precio de un producto.
- **Desambiguar tu negocio.** Con Organization le dices a Google cuál es tu nombre legal, tu logo, tu dirección y tus perfiles oficiales, para que no te confunda con otra empresa de nombre parecido.
- **Consistencia de datos.** Tu nombre, teléfono y dirección quedan declarados de la misma forma que en tu [perfil de Google Business](https://www.inbound.com.mx/seo-local-google-business-profile/) y en tus redes.

El vocabulario es grande: la versión 30.1 de Schema.org, de septiembre de 2026, tiene 826 tipos y 1,540 propiedades. La buena noticia es que una empresa típica usa menos de diez.

Google publica en esa misma introducción algunos casos: Rotten Tomatoes midió 25% más clics en 100,000 páginas con datos estructurados, y Food Network reportó 35% más visitas tras habilitar funciones de búsqueda en 80% de sus páginas. Son resultados de esas empresas, no un promedio que puedas esperar.

## Qué cambió: los tipos que Google ya no muestra

Google pasó de premiar casi cualquier marcado a mostrar resultados enriquecidos solo donde los considera útiles. Si tu sitio se marcó hace años, es probable que tenga código que ya no hace nada.

| Fecha | Cambio | Fuente |
|---|---|---|
| Agosto de 2023 | Los resultados de FAQ quedan solo para sitios gubernamentales y de salud con autoridad | [Blog de Google Search Central](https://developers.google.com/search/blog/2023/08/howto-faq-changes) |
| Septiembre de 2023 | HowTo deja de mostrarse en todos los dispositivos | El mismo anuncio, actualizado el 14 de septiembre |
| Enero de 2025 | Las migas de pan dejan de verse en móvil; solo aparece el dominio | [Blog de Google Search Central](https://developers.google.com/search/blog/2025/01/simplifying-breadcrumbs) |
| Junio a septiembre de 2025 | Se retiran Course Info, Claim Review, Estimated Salary, Learning Video, Special Announcement y Vehicle Listing | [Blog de Google Search Central](https://developers.google.com/search/blog/2025/06/simplifying-search-results) |
| Noviembre de 2025 a enero de 2026 | Se retira Practice Problem; el marcado Dataset queda solo para Dataset Search | [Registro de cambios de Google](https://developers.google.com/search/updates) |
| Mayo y junio de 2026 | FAQ deja de mostrarse para todos los sitios el 7 de mayo y su documentación se retira en junio | [Registro de cambios de Google](https://developers.google.com/search/updates) |

Google aclaró al anunciar los retiros de 2025 que esos cambios no afectan el posicionamiento: "This update won't affect how pages are ranked." Dejar el marcado viejo en tu página no te penaliza, pero tampoco te da nada. Si tu equipo dedica horas a mantener marcado FAQ o HowTo esperando resultados enriquecidos, ese tiempo rinde más en otra parte.

## Qué datos estructurados siguen funcionando en 2026

La [galería de datos estructurados de Google](https://developers.google.com/search/docs/appearance/structured-data/search-gallery), actualizada en octubre de 2026, lista 25 funciones. Para una empresa mexicana de servicios o de venta B2B, estas son las que importan:

| Tipo | Dónde va | Qué obtienes | Prioridad |
|---|---|---|---|
| Organization | Página de inicio o "Nosotros" | Logo y datos de la empresa en resultados y panel de conocimiento | Alta |
| LocalBusiness | Inicio o página de cada sucursal | Panel de negocio con dirección, horario y teléfono | Alta si atiendes en un lugar físico |
| Article | Entradas del blog y notas | Título e imágenes más grandes en el resultado | Alta si publicas contenido |
| BreadcrumbList | Todas las páginas internas | Ruta de navegación en resultados de escritorio | Media |
| Event | Página de cada evento o webinar | Fecha, lugar y enlace en una experiencia de eventos | Alta si organizas eventos |
| VideoObject | Páginas con video propio | Miniatura y datos del video en resultados | Media |
| Product y Review snippet | Fichas de producto | Precio, disponibilidad y calificación | Alta en comercio electrónico |
| JobPosting | Vacantes publicadas en tu sitio | Aparición en la experiencia de empleos de Google | Media si contratas seguido |

Algunas precisiones que suelen confundir:

- **Organization no tiene propiedades obligatorias**, según su [documentación oficial](https://developers.google.com/search/docs/appearance/structured-data/organization), actualizada en septiembre de 2026. Las recomendadas incluyen name, legalName, logo, url, sameAs, address, contactPoint, telephone, email y taxID, entre otras. En México, taxID puede ser tu RFC.
- **LocalBusiness exige name y address**, y recomienda teléfono, horario, coordenadas y rango de precios, según su [página en Search Central](https://developers.google.com/search/docs/appearance/structured-data/local-business).
- **Las reseñas de tu propio negocio no generan estrellas.** La guía de [review snippet](https://developers.google.com/search/docs/appearance/structured-data/review-snippet) indica que si la entidad reseñada controla las reseñas sobre sí misma, sus páginas de Organization o LocalBusiness no son elegibles. Las estrellas son para productos, recetas, libros y otros elementos reseñados por terceros.
- **Event funciona en México.** La [documentación de eventos](https://developers.google.com/search/docs/appearance/structured-data/event) lo marca disponible en español de Latinoamérica y exige name, startDate, location y la dirección del lugar.

## Datos estructurados y búsqueda con IA: qué dice Google

Google dice que no hace falta ningún marcado especial para aparecer en AI Overviews o AI Mode. En su [guía de optimización para funciones de IA generativa](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide), actualizada el 2 de diciembre de 2026, afirma: "Structured data isn't required for generative AI search".

Eso no vuelve inútil al schema. La misma guía sigue recomendando los datos estructurados porque hacen a la página elegible para resultados enriquecidos. Y un marcado de Organization con tu nombre legal, tus perfiles y tu dirección refuerza la misma información que lees en tu sitio, tus directorios y tus redes, que es lo que cualquier sistema necesita para describir tu empresa con precisión.

Lo que no conviene hacer es crear archivos o marcados nuevos "para la IA" esperando un atajo. Si quieres aparecer en respuestas generadas, el trabajo de fondo está en nuestra guía de [GEO para ChatGPT, Gemini y AI Overviews](https://www.inbound.com.mx/geo-generative-engine-optimization/): contenido que responda preguntas concretas, datos con fuente y presencia en los sitios que esos sistemas consultan.

## Cómo implementar schema markup paso a paso

Usa JSON-LD. Google admite también Microdata y RDFa, pero [recomienda JSON-LD](https://developers.google.com/search/docs/appearance/structured-data/intro-structured-data) cuando tu sitio lo permite, porque va en un bloque aparte y no se mezcla con el HTML visible.

### 1. Haz un inventario de tus tipos de página

Lista las plantillas de tu sitio: inicio, servicios, blog, sucursales, eventos, vacantes. A cada una le corresponde un tipo. No marques página por página: marca la plantilla.

### 2. Escribe el marcado de tu organización

Este es un ejemplo para una empresa ficticia de mantenimiento industrial en Querétaro:

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "name": "Mantenimiento Industrial del Bajío",
  "legalName": "Mantenimiento Industrial del Bajío S.A. de C.V.",
  "url": "https://www.ejemplo.com.mx/",
  "logo": "https://www.ejemplo.com.mx/logo.png",
  "telephone": "+52 442 000 0000",
  "email": "contacto@ejemplo.com.mx",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "Av. Ejemplo 123",
    "addressLocality": "Querétaro",
    "addressRegion": "QRO",
    "postalCode": "76000",
    "addressCountry": "MX"
  },
  "sameAs": [
    "https://www.linkedin.com/company/ejemplo",
    "https://www.facebook.com/ejemplo"
  ]
}
</script>
```

Si atiendes clientes en un local, cambia el tipo a LocalBusiness o a uno de sus subtipos (por ejemplo, Dentist o AutoRepair) y agrega horario y coordenadas.

### 3. Agrega Article y BreadcrumbList al blog

Los complementos de SEO de WordPress, como Yoast o Rank Math, suelen generar por su cuenta el marcado básico de artículos, migas de pan y organización. Revisa que el nombre y el logo de la organización estén bien configurados antes de escribir marcado a mano, para no duplicarlo.

### 4. Prueba antes y después de publicar

- La [prueba de resultados enriquecidos](https://search.google.com/test/rich-results) te dice si tu marcado es válido y para qué resultados es elegible.
- El [validador de Schema.org](https://validator.schema.org/) revisa la sintaxis general sin las reglas específicas de Google.
- Los [informes de resultados enriquecidos de Search Console](https://support.google.com/webmasters/answer/7552505?hl=en) muestran errores en todo el sitio, por tipo de marcado.

### 5. Mantén el marcado al día

Cuando cambies de dirección, teléfono, logo o redes sociales, cambia también el marcado. Inclúyelo en tu [auditoría SEO técnica](https://www.inbound.com.mx/auditoria-seo-tecnica-checklist/) periódica.

## Cuánto se usa el schema markup

Mucho, pero con poca profundidad. El [capítulo de SEO del Web Almanac 2025](https://almanac.httparchive.org/en/2025/seo) de HTTP Archive, publicado en enero de 2026, encontró que el uso de datos estructurados llegó a 50% de las páginas en escritorio y móvil. El [capítulo de datos estructurados de 2024](https://almanac.httparchive.org/en/2024/structured-data) reportó JSON-LD en 41% de las páginas, contra 34% en 2022.

Ese mismo análisis de 2024 muestra que los tipos más comunes son los básicos: WebSite aparece en 12.73% de las páginas móviles, Organization en 7.16% y LocalBusiness en 3.97%. En la práctica, muchos sitios tienen el marcado que genera su complemento de SEO y nada más. Ahí hay una oportunidad para quien completa bien su Organization, sus eventos y sus videos.

## Errores que pueden costarte una acción manual

Las [directrices generales de datos estructurados](https://developers.google.com/search/docs/appearance/structured-data/sd-policies) de Google, actualizadas en julio de 2026, advierten que un problema de marcado puede terminar en una acción manual. La consecuencia es perder la elegibilidad para resultados enriquecidos; según Google, no cambia la posición de la página en la búsqueda web.

Los errores más comunes:

- **Marcar contenido que no se ve.** Si el horario, el precio o la reseña no aparecen en la página, no van en el marcado.
- **Reseñas inventadas o incentivadas sin aviso.** Google añadió en julio de 2026 una directriz explícita contra reseñas falsas o incentivadas sin declarar.
- **Datos que no coinciden.** Un teléfono en el marcado y otro en el pie de página confunde a Google y a tus clientes.
- **Marcado duplicado.** Dos complementos generando Organization con datos distintos en la misma página.
- **Seguir manteniendo FAQ o HowTo esperando resultados.** No es una infracción, pero es trabajo que ya no se ve en Google.

Y un recordatorio que Google repite en esas directrices: tener marcado válido no garantiza que aparezca el resultado enriquecido.

## Preguntas frecuentes

### ¿Qué es el schema markup en SEO?

Es un código, normalmente en formato JSON-LD, que describe el contenido de una página con el vocabulario de Schema.org. Ayuda a Google a entender qué es cada elemento y puede hacer a la página elegible para resultados enriquecidos. No es un factor directo de posicionamiento.

### ¿Los datos estructurados mejoran el posicionamiento?

No de forma directa. Google indica que los cambios en resultados enriquecidos no afectan cómo se ordenan las páginas. Lo que sí pueden mejorar es la apariencia del resultado y, con ello, los clics, como en los casos que publica Google.

### ¿Todavía sirve el marcado FAQPage?

Ya no genera resultados enriquecidos en Google: dejaron de mostrarse para todos los sitios el 7 de mayo de 2026. El marcado sigue siendo válido en Schema.org y no te perjudica, así que no hace falta borrarlo. Simplemente no esperes que Google lo muestre.

### ¿Necesito schema especial para aparecer en AI Overviews?

No. Google afirma en su guía de optimización para IA generativa que los datos estructurados no son un requisito para esas funciones. Lo que importa es que tu contenido sea útil, claro y esté bien rastreado e indexado.

### ¿Qué tipo de schema debe tener una pyme mexicana?

Como mínimo, Organization en la página de inicio, o LocalBusiness si atiende en un local físico. Si tiene blog, Article y BreadcrumbList; si organiza eventos o publica videos, Event y VideoObject. Con eso cubre lo que la mayoría de las empresas de servicios puede aprovechar.

### ¿Cómo sé si mi schema está bien implementado?

Pasa la URL por la prueba de resultados enriquecidos de Google y por el validador de Schema.org. Después revisa los informes de resultados enriquecidos en Search Console, que muestran errores por tipo en todo el sitio.

## Fuentes

- [Intro to How Structured Data Markup Works, Google Search Central (actualizado en diciembre de 2025)](https://developers.google.com/search/docs/appearance/structured-data/intro-structured-data)
- [Structured Data Markup that Google Search Supports, Google Search Central (actualizado en octubre de 2026)](https://developers.google.com/search/docs/appearance/structured-data/search-gallery)
- [Changes to HowTo and FAQ rich results, Google Search Central (agosto de 2023)](https://developers.google.com/search/blog/2023/08/howto-faq-changes)
- [Simplifying the visible URL element on mobile search results, Google Search Central (enero de 2025)](https://developers.google.com/search/blog/2025/01/simplifying-breadcrumbs)
- [Simplifying the search results page, Google Search Central (junio de 2025)](https://developers.google.com/search/blog/2025/06/simplifying-search-results)
- [Latest Google Search Documentation Updates, Google Search Central](https://developers.google.com/search/updates)
- [Optimizing your website for generative AI features on Google Search, Google Search Central (diciembre de 2026)](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide)
- [General Structured Data Guidelines, Google Search Central (julio de 2026)](https://developers.google.com/search/docs/appearance/structured-data/sd-policies)
- [Organization Schema Markup, Google Search Central (septiembre de 2026)](https://developers.google.com/search/docs/appearance/structured-data/organization)
- [Local Business Structured Data, Google Search Central](https://developers.google.com/search/docs/appearance/structured-data/local-business)
- [Review Snippet Structured Data, Google Search Central](https://developers.google.com/search/docs/appearance/structured-data/review-snippet)
- [Event Structured Data, Google Search Central](https://developers.google.com/search/docs/appearance/structured-data/event)
- [Rich result report overview, Ayuda de Search Console](https://support.google.com/webmasters/answer/7552505?hl=en)
- [Schemas, Schema.org (versión 30.1, septiembre de 2026)](https://schema.org/docs/schemas.html)
- [Web Almanac 2025: SEO, HTTP Archive (enero de 2026)](https://almanac.httparchive.org/en/2025/seo)
- [Web Almanac 2024: Structured Data, HTTP Archive (noviembre de 2024)](https://almanac.httparchive.org/en/2024/structured-data)

**Sigue leyendo:**

- [Auditoría SEO técnica: checklist de 25 puntos para tu sitio](https://www.inbound.com.mx/auditoria-seo-tecnica-checklist/)
- [SEO local: Google Business Profile paso a paso](https://www.inbound.com.mx/seo-local-google-business-profile/)
- [GEO: cómo aparecer en ChatGPT, Gemini y AI Overviews desde México](https://www.inbound.com.mx/geo-generative-engine-optimization/)

¿No sabes qué marcado tiene hoy tu sitio ni si le sirve? [Pide un diagnóstico gratis](https://www.inbound.com.mx/contacto/) y revisamos contigo tu SEO técnico.

<script type="application/ld+json">{"@context": "https://schema.org", "@type": "FAQPage", "mainEntity": [{"@type": "Question", "name": "¿Qué es el schema markup en SEO?", "acceptedAnswer": {"@type": "Answer", "text": "Es un código, normalmente en formato JSON-LD, que describe el contenido de una página con el vocabulario de Schema.org. Ayuda a Google a entender qué es cada elemento y puede hacer a la página elegible para resultados enriquecidos. No es un factor directo de posicionamiento."}}, {"@type": "Question", "name": "¿Los datos estructurados mejoran el posicionamiento?", "acceptedAnswer": {"@type": "Answer", "text": "No de forma directa. Google indica que los cambios en resultados enriquecidos no afectan cómo se ordenan las páginas. Lo que sí pueden mejorar es la apariencia del resultado y, con ello, los clics, como en los casos que publica Google."}}, {"@type": "Question", "name": "¿Todavía sirve el marcado FAQPage?", "acceptedAnswer": {"@type": "Answer", "text": "Ya no genera resultados enriquecidos en Google: dejaron de mostrarse para todos los sitios el 7 de mayo de 2026. El marcado sigue siendo válido en Schema.org y no te perjudica, así que no hace falta borrarlo. Simplemente no esperes que Google lo muestre."}}, {"@type": "Question", "name": "¿Necesito schema especial para aparecer en AI Overviews?", "acceptedAnswer": {"@type": "Answer", "text": "No. Google afirma en su guía de optimización para IA generativa que los datos estructurados no son un requisito para esas funciones. Lo que importa es que tu contenido sea útil, claro y esté bien rastreado e indexado."}}, {"@type": "Question", "name": "¿Qué tipo de schema debe tener una pyme mexicana?", "acceptedAnswer": {"@type": "Answer", "text": "Como mínimo, Organization en la página de inicio, o LocalBusiness si atiende en un local físico. Si tiene blog, Article y BreadcrumbList; si organiza eventos o publica videos, Event y VideoObject. Con eso cubre lo que la mayoría de las empresas de servicios puede aprovechar."}}, {"@type": "Question", "name": "¿Cómo sé si mi schema está bien implementado?", "acceptedAnswer": {"@type": "Answer", "text": "Pasa la URL por la prueba de resultados enriquecidos de Google y por el validador de Schema.org. Después revisa los informes de resultados enriquecidos en Search Console, que muestran errores por tipo en todo el sitio."}}]}</script>
