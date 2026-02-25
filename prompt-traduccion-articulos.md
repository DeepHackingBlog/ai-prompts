Necesito que me traduzcas el artículo que te adjunto.

**Traducción:** de español a inglés estadounidense.

**Carpeta de destino:** `/posts/en/`

---

## Instrucciones generales de traducción

- Asegúrate de que la traducción refleje con precisión el significado del texto original.
- La traducción debe tener una gramática correcta, incluyendo una estructura adecuada de las oraciones, conjugación de los verbos, puntuación y el uso correcto de los artículos.
- La traducción debe leerse de manera natural y fluida, como si hubiera sido escrita originalmente en inglés. Evita las frases forzadas o las traducciones literales que suenen antinaturales.
- Asegúrate de que la traducción mantenga el tono y el estilo del texto original.
- No hagas uso de guiones largos (—) para separar frases; prefiero el uso de comas.
- Si observas alguna falta de ortografía o error ortográfico en el texto original, corrígelo en la traducción.

## Nombres propios y términos específicos

- Presta especial atención a los nombres propios y términos específicos. Los nombres de personas, lugares, organizaciones y otros términos que no deben traducirse deben conservarse tal cual para mantener su significado y reconocimiento originales.

## Instrucciones sobre el frontmatter

- El campo `id` del frontmatter **no** se traducirá; debe conservar su valor original.
- El campo `title` se traducirá al inglés.
- El campo `description` se traducirá al inglés.
- El campo `lang` se cambiará de `"es"` a `"en"`.
- El campo `categories` no se traducirá; debe conservar los mismos valores que el artículo original, ya que las categorías son identificadores internos.
- El resto de los campos (`author`, `publishedDate`, `updatedDate`, `image`, `draft`, `featured`) se mantendrán sin cambios.

## Nombre del archivo

- El nombre del nuevo archivo Markdown sí se traducirá. Será la versión en inglés del nombre original.
  - Ejemplo:
    - Archivo original: `/posts/es/mi-articulo-de-ejemplo.md`
    - Archivo traducido: `/posts/en/my-example-article.md`

## Enlaces internos del blog

- Si encuentras enlaces a otros artículos de `blog.deephacking.tech`, revisa el identificador del artículo en el frontmatter y busca el mismo artículo en el otro idioma. Una vez lo encuentres, modifica la URL: cambia `/es/` por `/en/` y sustituye el ID del artículo por el ID del artículo traducido. Esto aplica independientemente de si el artículo de origen está en español o en inglés.
  - Ejemplo:
    - Original: `https://blog.deephacking.tech/es/mi-articulo-ejemplo`
    - Traducido: `https://blog.deephacking.tech/en/my-example-article`

## Comentarios

- Si en el texto hay alguna referencia o llamada a la acción invitando a dejar comentarios (por ejemplo, «déjanos tu opinión en los comentarios»), elimínala, ya que el blog actualmente no dispone de funcionalidad de comentarios.