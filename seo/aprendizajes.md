# Aprendizajes del sistema SEO

Memoria a largo plazo del agente. Cada entrada: fecha, qué se aprendió y en
qué se basa. Las entradas de "preferencias de Marisol" mandan sobre los
criterios generales.

## Preferencias de Marisol
- 2026-11-20: Marisol prefiere cambiar ella misma los textos en WordPress en vez de marcar
  propuestas. Sus descripciones llevan precio («desde 16,90 €»), plazo de envío («24/48 h»)
  y una llamada a la acción («¡Pide ya!»). Usar ese estilo en las propuestas.
- (vacío: se irá llenando con lo que apruebe, rechace o comente)
- 2026-11-10: aún sin respuestas a las propuestas. No acumular demasiadas: si pasan
  días sin respuesta, proponer menos y recordar las pendientes en el resumen.

## Qué ha funcionado / qué no
- 2026-11-20: cambios de Marisol en /regalos-navidad/, /rolletes-cuenca/ y sequillos 200 g.
  Medir en Search Console a partir del 4-18 de diciembre (clics e impresiones).
- (vacío: se rellena midiendo con Search Console 2-4 semanas después de cada cambio)

## Datos de la web
- 2026-11-23: el cortafuegos se endureció: con 2 páginas a la vez bloqueó 75 de 88. Ahora se
  revisa una página cada 2,5 s (unos 4 minutos) y se reintentan las bloqueadas tras 1 minuto.
- 2026-11-17: el hosting tiene un cortafuegos anti-robots (servidor «openresty», pantalla
  «One moment, please...»). Se activa si se piden páginas muy seguidas: auditar despacio
  (2 a la vez) y no confundir esa pantalla con una página sin título.
- 2026-11-09: WordPress + WooCommerce + Rank Math, Wordfence, WP Super Cache,
  Jetpack. ~47 productos publicados. Sitemap: /sitemap_index.xml.
- 2026-11-10: la barra superior de la web anuncia «Envío GRATIS en península desde 60 €»
  y «pedidos antes de las 13:00 (lun–vie) salen hoy». Usar esos datos en las descripciones.
- 2026-11-16: una semana entera sin respuesta a PROPUESTAS.md. Marisol sí publica en la web.
  Probablemente no entra en GitHub: ofrecer otra forma de aprobar más cómoda.
- 2026-11-14: Marisol ha publicado 3 entradas más (cesta de Navidad, conservar dulces,
  sequillos), largas y bien hechas, enlazadas desde el blog. Sus títulos tienden a pasarse
  un poco de 60 caracteres. Vigilar que lo nuevo no compita con páginas antiguas del
  mismo tema (p. ej. sequillos de 2018).
- 2026-11-12: tres días sin respuesta a las propuestas. Cuando no hay cambios ni respuesta,
  no añadir propuestas nuevas: el resumen recuerda solo las 2 más urgentes.
- 2026-11-11: Marisol publica contenido nuevo por su cuenta (entrada de regalos de Navidad
  para empresas, bien optimizada). Revisar cada día las URLs nuevas y proponer enlaces internos.
- Temporada: en noviembre y diciembre, priorizar las páginas de Navidad y regalos.
- 2026-11-09: las imágenes decorativas (bordes .webp) llevan alt="" a
  propósito; no son un error.
- 2026-11-26: Marisol sigue publicando para Navidad (3 cajas nuevas y 3 entradas) y ha
  retirado los vinos. Sus entradas nuevas a veces quedan «Sin categoría»: revisar
  /category/uncategorized/ en cada auditoría.
- 2026-11-27: de un día a otro desaparecieron 11 metadescripciones y 2 og:image sin que
  hubiera propuestas aplicadas. Comparar siempre página a página con el día anterior
  (no solo los totales) para detectar retrocesos así.
- 2026-11-30: si una auditoría queda sin informe (reinicio), el siguiente día se compara
  con el último JSON que sí tiene informe para no perder cambios.
- 2026-12-01: la auditoría solo mira URLs del sitemap; si una página sale del sitemap
  (hoy la portada) aparece como «quitada» aunque siga funcionando. Comprobarla a mano.
- 2026-12-02: Marisol está uniendo páginas parecidas con redirecciones 301 (bien hecho).
  Antes de proponer cambios en una página, comprobar que no ha sido redirigida.
- 2026-12-11: si la auditoría da muchas menos URLs que el día anterior, primero comprobar
  los sitemaps a mano: suele ser un bloqueo puntual del cortafuegos, no la web.
