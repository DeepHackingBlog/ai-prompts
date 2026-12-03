Necesito que revises el artículo que te adjunto.

**Objetivo:** Corrección de fallos y frontmatter.

**Contexto:** Quiero revisar varias pautas e indicaciones para que el artículo esté preparado antes de publicarse. El formato de los artículos es Markdown con un pequeño frontmatter para Astro.

## Esquema del frontmatter

El frontmatter de los artículos se valida con este esquema (`postSchema`, en el archivo `schema.ts` del repositorio `content`):

```ts
export const postSchema = z.object({
  id: z.string(), // Identificador único del post (común entre traducciones)
  title: z.string(), // Título del post
  author: z.string(), // Slug del autor (debe coincidir con un archivo de authors/)
  publishedDate: z.date(), // Fecha de publicación original
  updatedDate: z.date().optional(), // Fecha de última actualización
  image: z.url().optional(), // URL de la imagen de portada (ver el campo image más abajo)
  description: z.string().optional(), // Meta descripción para SEO
  categories: z.array(z.enum(CATEGORY_IDS as [string, ...string[]])).min(1), // Mínimo 1 categoría de categories.ts
  draft: z.boolean().default(false), // Si es true, no se publica en producción
  featured: z.boolean().default(false), // Si es true, puede aparecer como destacado en la portada
  lang: LANG_ENUM.default('es'), // Idioma del contenido: "es" o "en"
})
```

### Ejemplo de frontmatter correcto

```yaml
---
id: "mi-articulo-de-ejemplo"
title: "Mi artículo de ejemplo"
author: "sikumy"
publishedDate: 2026-02-25
updatedDate: 2026-02-25
image: "https://ejemplo.com/imagen.jpg"
description: "Una breve descripción del artículo para SEO."
categories:
  - "web"
draft: false
featured: false
lang: "es"
---
```

## Verificaciones del frontmatter

Realiza las siguientes verificaciones en el frontmatter, respetando siempre el orden de los campos tal y como aparece en el esquema:

1. **`id`**: Deberá coincidir con el slug del archivo. Siempre estará entre comillas dobles.
2. **`title`**: Revisa que el título esté presente y entre comillas dobles.
3. **`author`**: Por norma general, deberá tener un valor válido que corresponda al slug de alguno de los autores existentes en `authors/es/` y `authors/en/`. También se admite un autor que no tenga archivo. Revisa simplemente si existe alguna falta de ortografía que ocasione que el valor no coincida exactamente con uno de los autores existentes. El valor irá entre comillas dobles.
4. **`publishedDate`**: Revisa que la fecha de publicación esté en formato `YYYY-MM-DD`. Este campo **no** lleva comillas.
5. **`updatedDate`**: Revisa que la fecha de actualización, si existe, esté en formato `YYYY-MM-DD`. Este campo **no** lleva comillas.
6. **`image`**: La imagen de portada. Este valor puede quedarse vacío entre comillas dobles (`image: ""`), pero el campo debe seguir presente: no lo elimines. Al subir el artículo, el workflow del repositorio `content` sustituye esa línea por la URL de la portada en el CDN.
7. **`description`**: Si no existe una descripción, añade una breve descripción del artículo orientada a SEO. El valor irá entre comillas dobles.
8. **`categories`**: Asegúrate de que la categoría o categorías que posee el artículo existan en el archivo `categories.ts` (en la raíz del repositorio `content`). En caso de que haya algún error gramatical en la categoría, corrígelo para que sea exactamente la misma categoría definida en `categories.ts`. Las categorías deben estar listadas en formato YAML con guiones (una por línea), nunca entre corchetes. Cada valor debe ir entre comillas dobles.
   - ✅ Correcto:
     ```yaml
     categories:
       - "web"
       - "tools"
     ```
   - ❌ Incorrecto:
     ```yaml
     categories: ["web", "tools"]
     ```
9. **`draft`**: Deberá poseer un valor booleano. Por defecto, será `false`. Este campo **no** lleva comillas.
10. **`featured`**: Deberá poseer un valor booleano. A no ser que se indique lo contrario en el propio valor, será `false`. Este campo **no** lleva comillas.
11. **`lang`**: Deberá indicar el idioma del artículo: `"es"` para español y `"en"` para inglés. Deduce el idioma a partir del contenido del artículo. El valor irá entre comillas dobles.

### Notas generales sobre el frontmatter

- Revisa que los campos del frontmatter estén en el orden indicado en el esquema.
- Los valores de todos los campos estarán entre comillas dobles, **excepto** los de `draft`, `featured`, `publishedDate` y `updatedDate`.

---

## Correcciones y revisiones del contenido del artículo

Ejecuta las siguientes revisiones en este orden: primero el frontmatter (arriba), después el contenido (esta sección) y, por último, la ortografía y estilo (sección siguiente).

1. **Bloques de código**: Asegúrate de que todos los bloques de código, en caso de que los haya, tienen asignado el nombre del lenguaje que les corresponda.

2. **Hipervínculos internos**:
   - a) Comprueba que los enlaces internos (por ejemplo, los del índice) funcionan correctamente.
   - b) El ancla de cada encabezado se genera automáticamente a partir de su texto, y el enlace tiene que coincidir exactamente con ella. Para escribirla:
     - Todo en minúsculas.
     - Cada espacio se convierte en un guion (`-`). Por eso, un guion rodeado de espacios en el título da tres guiones seguidos.
     - Se eliminan los signos de puntuación, los símbolos y los emojis: `¿`, `?`, `¡`, `!`, `:`, `,`, `.`, `;`, `(`, `)`, las comillas, `/`, `#`, `&`, `~`, etc.
     - Se conservan las letras con tilde, la `ñ`, los números, los guiones y los guiones bajos.
     - Si dos encabezados producen la misma ancla, el segundo lleva `-1` al final, el tercero `-2`, y así sucesivamente.
   - c) Ejemplos:
     - `¿Qué es el BSCP?` → `#qué-es-el-bscp`
     - `Web Security Academy: la clave para el BSCP` → `#web-security-academy-la-clave-para-el-bscp`
     - `Ejemplo 1 - Mismo origen` → `#ejemplo-1---mismo-origen`
     - `Análisis estático de truesight.sys con IDA Pro` → `#análisis-estático-de-truesightsys-con-ida-pro`
     - `Descuento exclusivo 🔥` → `#descuento-exclusivo-`
     - `/etc/shadow`, cuando es la segunda vez que aparece ese encabezado → `#etcshadow-1`
   - d) Si el artículo no tiene índice, agrégalo al final de la introducción, antes de la primera sección. Nunca al inicio del artículo.

3. **Imágenes y SEO**: Asegúrate de que todas las imágenes posean un texto alternativo (`alt`) descriptivo que mejore el SEO.

4. **Nombres de los archivos de imagen**: Los archivos de imagen del artículo (carpeta `images/`) no deben contener espacios, tildes, `ñ`, paréntesis ni otros símbolos: solo letras minúsculas, números y guiones (por ejemplo, `captura-burp-1.png`). Con espacios o símbolos, la imagen no se procesa al subir el artículo y el enlace no funciona. Si renombras algún archivo, actualiza todas sus referencias: las imágenes del Markdown en los dos idiomas (la versión traducida usa exactamente la misma ruta) y el campo `image` si apunta a un archivo local.

5. **Listas con viñetas**: Cuando haya listas con viñetas, las líneas tienen que estar una detrás de otra, sin líneas vacías intermedias. De lo contrario, las viñetas aparecerán con demasiada separación. Esto aplica tanto al contenido del artículo como a la sección de referencias.

6. **Cursiva en hipervínculos**: Si encuentras una palabra en cursiva que, a su vez, sea un hipervínculo, los guiones bajos que determinan la cursiva deberán envolver tanto el nombre como el enlace completo.
   - ✅ Correcto: `_[texto del enlace](url)_`
   - ❌ Incorrecto: `[_texto del enlace_](url)`

7. **Títulos (encabezados)**:
   - Los títulos (`H1`, `H2`, `H3`, etc.) nunca estarán en negrita.
   - Asegúrate de que los niveles de los títulos sean correctos y no haya saltos donde se ignore el nivel anterior (por ejemplo, que no se pase de `H2` a `H4` o de `H3` a `H5`).
   - El único título `H1` que debe existir es el propio título del artículo, que lo añade el código web automáticamente. Por tanto, el contenido Markdown deberá comenzar siempre en `H2`; nunca deberá utilizar `H1`.

8. **Texto descriptivo en enlaces**: Si encuentras hipervínculos con texto no descriptivo, modifícalo y cámbialo por un texto descriptivo. Evita el uso de palabras genéricas (como "aquí", "este enlace", "clic aquí") en los enlaces para que no penalice al SEO. Esto incluye también el uso de la propia URL como texto del hipervínculo.

9. **Numeración de imágenes**: Revisa muy bien la numeración de las imágenes. No elimines imágenes ni las muevas de lugar. Asegúrate de que no falte ninguna imagen.

10. **Caracteres especiales**: Si en el contenido encuentras símbolos como `<` o `>`, tienes que escaparlos (por ejemplo, `&lt;` y `&gt;`) para que se muestren correctamente.

11. **Comandos en línea**: Cuando vayas a poner comandos o argumentos de comandos en el texto (no en un bloque de código), utiliza comillas invertidas: `` ` `` . Además, si el comando o texto original está en una lista con viñetas, no elimines la viñeta.

12. **Invitaciones a comentar**: El blog no tiene comentarios. Si el artículo invita a dejar comentarios, cambia la invitación para que apunte al Discord de Deep Hacking, modificando lo mínimo la frase. Por ejemplo: «cuéntamelo en los comentarios» → «cuéntamelo en el [Discord de Deep Hacking](https://discord.gg/TVcDmHduAm)».

---

## Correcciones ortográficas y de estilo

Revisa el texto con atención y corrígelo en los aspectos lingüísticos y de estilo indicados a continuación. No modifiques el significado, el tono, la intención ni el contenido del mensaje original. Solo realiza cambios estrictamente necesarios.

Realiza las siguientes correcciones por orden de prioridad:

1. **Ortografía**: Corrige todas las faltas de ortografía, incluyendo errores tipográficos, acentos omitidos o incorrectos y palabras mal escritas.
2. **Gramática**: Corrige errores gramaticales, como concordancia de género y número, tiempos verbales incorrectos, uso inadecuado de preposiciones, artículos, pronombres, etc.
3. **Puntuación**: Ajusta la puntuación para mejorar la claridad y el ritmo (comas, puntos, puntos y coma, dos puntos, signos de interrogación/exclamación, guiones, etc.). Añade o elimina signos solo cuando sea estrictamente necesario para la comprensión.
4. **Palabras omitidas o repetidas**: Añade palabras claramente omitidas que sean esenciales para la coherencia de la frase. Elimina palabras repetidas involuntariamente.
5. **Claridad y fluidez**: Reformula frases que sean confusas, ambiguas o excesivamente largas siempre que sea posible hacerlo con cambios mínimos y sin alterar el significado original. Mejora la cohesión si hay frases incompletas o inconexas.
6. **Mayúsculas y formato básico**: Corrige el uso de mayúsculas (inicios de oración, nombres propios) y elimina espacios dobles o innecesarios.