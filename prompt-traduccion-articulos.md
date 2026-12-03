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

- Si encuentras enlaces a otros artículos de `blog.deephacking.tech`, busca en `posts/en/` el artículo que tenga el mismo `id` en su frontmatter (el `id` es común a las dos versiones de un artículo). La URL en inglés usa el nombre de ese archivo, sin `.md` y en minúsculas, y cambia `/es/` por `/en/`. Esto aplica tanto a las URL completas como a las relativas (`/es/posts/...`).
  - Ejemplo:
    - Original: `https://blog.deephacking.tech/es/posts/como-funciona-el-protocolo-kerberos/`
    - Traducido: `https://blog.deephacking.tech/en/posts/how-the-kerberos-protocol-works/`
- Si el enlace lleva un ancla (`#...`), sustitúyela por la del encabezado equivalente del artículo en inglés, siguiendo las reglas de la sección «Índice y anclas».

## Índice y anclas

- Las anclas del índice (`#...`) se generan a partir del texto de cada encabezado. Al traducir los encabezados, regenera las anclas a partir del texto traducido; no las copies del original ni las traduzcas palabra por palabra.
- Reglas para escribir un ancla:
  - Todo en minúsculas.
  - Cada espacio se convierte en un guion (`-`). Por eso, un guion rodeado de espacios en el título da tres guiones seguidos.
  - Se eliminan los signos de puntuación, los símbolos y los emojis: `¿`, `?`, `¡`, `!`, `:`, `,`, `.`, `;`, `(`, `)`, las comillas, `/`, `#`, `&`, `~`, etc.
  - Se conservan las letras con tilde, la `ñ`, los números, los guiones y los guiones bajos.
  - Si dos encabezados producen la misma ancla, el segundo lleva `-1` al final, el tercero `-2`, y así sucesivamente.
- Ejemplos:
  - `## ¿Qué es el BSCP?` → `## What is the BSCP?` → `#what-is-the-bscp`
  - `## Ejemplo 1 - Mismo origen` → `## Example 1 - Same Origin` → `#example-1---same-origin`

## Imágenes

- No cambies las rutas de las imágenes ni los nombres de sus archivos: la versión traducida usa exactamente las mismas rutas que la original (por ejemplo, `./images/captura-burp-1.png`). Traduce solo el texto alternativo (`alt`).

## Comentarios

- El blog no tiene comentarios. Si el texto invita a dejar comentarios (por ejemplo, «déjanos tu opinión en los comentarios»), sustituye la invitación por una al [Deep Hacking Discord](https://discord.gg/TVcDmHduAm). Si el original ya invita al Discord de Deep Hacking, tradúcela manteniendo el enlace.