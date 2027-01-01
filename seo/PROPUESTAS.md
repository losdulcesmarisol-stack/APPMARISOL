# Propuestas SEO para dulcesmarisol.es

**Cómo responder:** pulsa el lápiz ✏️ de arriba a la derecha. Cambia `- [ ]` por
`- [x]` para **aprobar** o por `- [-]` para **rechazar**. Para comentar, escribe
debajo una línea que empiece por `> Marisol:`. Después pulsa **"Commit changes"**.

## Pendientes

- [ ] **[P-20261109-1]** Metadescripción de la categoría "Dulces Marisol" del blog
  (https://dulcesmarisol.es/category/dulces-marisol/). Ahora no tiene ninguna, y
  Google se inventa una.
  - Nueva: «Noticias, recetas y novedades de Dulces Marisol, obrador familiar de
    dulces manchegos artesanos en Cuenca. Descubre nuestros rolletes, mantecados y más.»
  - *(Se aplicará cuando funcione el acceso a la API de WordPress.)*

- [ ] **[P-20261110-2] Página «Conócenos».** https://dulcesmarisol.es/conocenos/
  Ahora la descripción solo dice «Obrador de repostería MariSol» y el título es muy corto.
  - Título nuevo: «Nuestro obrador familiar en Cuenca | Dulces Marisol»
  - Descripción nueva: «Conoce Dulces Marisol, obrador familiar de cuarta generación en Cuenca
    que elabora a mano rolletes, mantecados, pastas y magdalenas manchegas.»
- [ ] **[P-20261110-3] Página «Dulces online».** https://dulcesmarisol.es/dulces-online/
  Ahora la descripción es muy corta («Dulces y repostería tradicional de Cuenca»).
  - Descripción nueva: «Compra dulces artesanos de Cuenca online: rolletes, mantecados, pastas,
    magdalenas y surtidos hechos a mano. Envío gratis en península desde 60 €.»
  - Además tiene poco texto (180 palabras). Si te parece bien, propondré un texto de unas
    250 palabras más en otra propuesta.
- [ ] **[P-20261110-4] Título del blog.** https://dulcesmarisol.es/blog-dulces-marisol/
  Ahora tiene 65 caracteres y Google lo corta.
  - Título nuevo: «Blog de dulces manchegos y recetas | Dulces Marisol»

- [ ] **[P-20261111-1] Enlazar la entrada nueva de regalos para empresas.** La entrada
  https://dulcesmarisol.es/regalos-navidad-empresas-dulces-artesanos/ está muy bien, pero
  ninguna página importante enlaza a ella, y así a Google le cuesta encontrarla y darle valor.
  - Añadir al final de la página https://dulcesmarisol.es/regalos-navidad/ esta frase con enlace:
    «¿Buscas regalos para tus clientes o tu equipo? Mira nuestras
    [ideas de regalos de Navidad para empresas](https://dulcesmarisol.es/regalos-navidad-empresas-dulces-artesanos/).»
  - Si prefieres hacerlo tú a mano en WordPress, márcalo igual con [x] cuando esté.

- [ ] **[P-20261114-1] Acortar el título de dos entradas nuevas.** Las entradas de esta
  semana están muy bien (mucho texto útil, bien enlazadas desde el blog). Solo dos títulos
  pasan un poco de 60 caracteres y Google los corta:
  - https://dulcesmarisol.es/cesta-navidad-dulces-tipicos-cuenca/ (62) →
    «Cesta de Navidad con dulces de Cuenca | Dulces Marisol»
  - https://dulcesmarisol.es/sequillos-tortas-canamon/ (67) →
    «Sequillos: tortas de cañamón de Cuenca | Dulces Marisol»
- [ ] **[P-20261114-2] Dos páginas compiten por «sequillos».** La entrada antigua
  https://dulcesmarisol.es/sequillos-tortas-artesanas/ (de 2018) y la nueva
  https://dulcesmarisol.es/sequillos-tortas-canamon/ hablan de lo mismo, y Google no sabe
  cuál enseñar. Propuesta, de menos a más:
  - (a) Añadir al principio de la antigua: «Hemos preparado una guía más completa:
    [qué son los sequillos y cómo se toman](https://dulcesmarisol.es/sequillos-tortas-canamon/).»
  - (b) O redirigir la antigua a la nueva (Rank Math → Redirecciones, 301). Es lo mejor
    para Google, pero la antigua deja de verse. Escribe debajo `> Marisol: a` o `> Marisol: b`.

- [ ] **[P-20261118-1] Acortar el título de la entrada de galletas.**
  https://dulcesmarisol.es/galletas-caseras-artesanas/ tiene 64 caracteres y además se
  parece mucho al de la categoría /galletas/ («Galletas caseras artesanas»).
  - Título nuevo: «Galletas caseras: tipos y cuál elegir | Dulces Marisol» (54)

- [ ] **[P-20261126-1] Nuevas cajas de Navidad: acortar una descripción y enlazarlas.**
  Han aparecido 3 cajas nuevas (Caja Gran Navidad, Caja Navidad, Caja Detalle Navidad).
  La descripción de Google de «Caja Gran Navidad» tiene 173 letras y se corta: dejarla
  en unas 150, por ejemplo: «Caja Gran Navidad de Dulces Marisol: surtido artesano de
  Cuenca para regalar. Envío gratis en península desde 60 €.» Y enlazar las 3 cajas desde
  la entrada «Amigo invisible: dulces artesanos» y desde la de regalos para empresas.

- [ ] **[P-20261212-1] Acortar el título de la entrada de coquitos.** La entrada nueva
  https://dulcesmarisol.es/coquitos-de-coco-artesanos/ tiene un título de 70 letras y
  Google lo corta. Ahora: «Coquitos de coco artesanos, naturales y con chocolate | Dulces
  Marisol». Propuesta (55): «Coquitos de coco artesanos y con chocolate | Dulces Marisol».
  Se cambia en Rank Math → «Título SEO» de esa entrada.

## Tareas para Marisol (se hacen a mano en el panel; aquí solo se marca cuando estén)

- [ ] **[T-20261109-1] Arreglar el acceso del sistema a WordPress.** Tu servidor
  (LiteSpeed) no deja pasar la credencial a WordPress, y sin eso el sistema no puede
  aplicar nada. Pide a tu hosting que añada esta línea al archivo `.htaccess`,
  justo después de `RewriteEngine On`:
  `RewriteRule .* - [E=HTTP_AUTHORIZATION:%{HTTP:Authorization}]`
- [ ] **[T-20261109-2] Redirigir 3 páginas que dan error 404** a la tienda. Google
  las encuentra en el sitemap, pero ya no existen (eran vinos):
  `/sin-categoria/teatinos-blanco/`, `/sin-categoria/teatinos-rosado/`,
  `/sin-categoria/teatinos-tempranillo/`.
  Ve a **Rank Math → Redirecciones → Añadir nueva**, pon cada URL de origen y como
  destino `https://dulcesmarisol.es/tienda/`, con tipo **301**. Si esas entradas
  siguen existiendo como borrador o en la papelera, bórralas para que salgan del sitemap.
- [ ] **[T-20261109-3] Redirigir `/comprar-vinos/` a `/tienda/` (301).** Es una
  página antigua con el mismo título y la misma descripción que la tienda, y eso
  confunde a Google. Usa el mismo sitio que en la tarea anterior (Rank Math → Redirecciones).
- [ ] **[T-20261109-4] Sacar del sitemap el carrito, finalizar compra y mi cuenta.**
  Google no debe indexarlas (ya están en "noindex"), pero el sitemap se las sigue
  mostrando. Ve a **Rank Math → Ajustes del sitemap → Páginas → Excluir entradas**
  y añade esas tres páginas.
- [ ] **[T-20261109-5] Marcar la web como pastelería local en Google.** Ve a
  **Rank Math → Títulos y Meta → Local SEO**: tipo de negocio
  **"Bakery" (Panadería/Pastelería)**, dirección del obrador, teléfono y horario.
  Así Google entiende que eres un negocio de Cuenca y no un blog.

- [ ] **[T-20261110-1] Poner una imagen por defecto para cuando se comparte la web.**
  14 páginas (aviso legal, envíos, blog, etc.) no tienen imagen al compartirlas en WhatsApp o
  Facebook. Ve a **Rank Math → Títulos y Meta → Global → Imagen OpenGraph por defecto** y
  elige una foto bonita de vuestros dulces (mejor de 1200 × 630 píxeles).

- [ ] **[T-20261117-1] Comprobar que Google ve bien la tienda (2 minutos).** El 17 de
  noviembre, el cortafuegos de vuestro hosting me enseñó en /tienda/ una pantalla de
  «One moment, please...» en lugar de la tienda. Pasa con robots que visitan muchas páginas
  seguidas, y Google es uno. En **Search Console → Inspección de URLs** pega
  `https://dulcesmarisol.es/tienda/` y pulsa **«Probar URL publicada»**. Si la captura sale
  con la tienda, todo bien. Si sale «One moment, please...», hay que pedir al hosting que
  no bloquee a Googlebot.

- [ ] **[T-20261126-1] Una entrada del blog está «Sin categoría».** Ha aparecido en Google
  la página https://dulcesmarisol.es/category/uncategorized/ (vacía de texto). En
  WordPress → Entradas, busca la que tenga la categoría «Sin categoría» y cámbiala a
  «Dulces Marisol». Así esa página deja de aparecer.

- [ ] **[T-20261127-1] URGENTE: 11 páginas han perdido su descripción para Google.** Entre
  ayer y hoy han desaparecido las descripciones (el texto que sale debajo del título en
  Google) de: Conócenos, Dulces online, Rollete casero, Condiciones de compra, Envíos y
  devoluciones, Aviso legal, Política de privacidad, Política de cookies, Mi cuenta,
  Carrito y Finalizar compra. Y 2 páginas han perdido la foto al compartir (Mantecados
  manchegos y Postres artesanos manchegos). La portada está bien. ¿Has cambiado algo en
  Rank Math o actualizado algún plugin? Mira en WordPress → Rank Math → la página
  «Conócenos» → pestaña «General» si la descripción sigue escrita. Si no está, dímelo y
  te paso el texto para cada una. También 3 bizcochos tienen ahora menos texto que ayer.

- [ ] **[T-20261201-1] La portada ya no está en el mapa del sitio.** La portada funciona
  bien, pero desde hoy no aparece en el mapa que Rank Math da a Google
  (https://dulcesmarisol.es/page-sitemap.xml). Junto con las descripciones perdidas el 27,
  parece que algo cambió en Rank Math. Revisa en Rank Math → Mapa del sitio → Páginas que
  la portada no esté excluida. No es grave (Google ya conoce la portada), pero conviene.

## Aplicadas

- **[P-20261110-1] Página de regalos de Navidad** — resuelta por Marisol el 2026-11-20 con
  sus propios textos: título «Cestas y lotes de Navidad de Cuenca | Dulces Marisol» (52) y
  descripción de 150 caracteres. Correcto.

## Rechazadas

## Caducadas

- [-] **[P-20261130-1] Dos páginas nuevas sin descripción ni foto para Google.** Han
  aparecido «Navidad» (https://dulcesmarisol.es/navidad/) y «Mantecados de obrador»
  (https://dulcesmarisol.es/mantecados-de-obrador/). Las dos tienen el título muy corto,
  no tienen descripción y no tienen foto al compartir. Propuesta:
  - Navidad: título «Dulces de Navidad artesanos de Cuenca | Dulces Marisol»; descripción
    «Mantecados, rolletes y cajas de Navidad hechos a mano en nuestro obrador de Cuenca.
    Envío gratis en península desde 60 €.»
  - Mantecados de obrador: título «Mantecados de obrador artesanos | Dulces Marisol»;
    descripción «Mantecados manchegos hechos a mano como siempre, con manteca y
    almendra. Del obrador familiar de Cuenca a tu casa.»
  En Rank Math pon también una foto (la de la caja o los mantecados) en «Social».
  → Caducada el 02/12: «Mantecados de obrador» ahora redirige a /mantecados/ y «Navidad» ya tiene descripción.

