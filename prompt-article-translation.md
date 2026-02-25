I need you to translate the article I'm attaching.

**Translation:** from English to Spanish (Spain).

**Destination folder:** `/posts/es/`

---

## General translation instructions

- Make sure the translation accurately reflects the meaning of the original text.
- The translation must have correct grammar, including proper sentence structure, verb conjugation, punctuation, and the correct use of articles.
- The translation must read naturally and fluently, as if it had been originally written in Spanish. Avoid forced phrases or literal translations that sound unnatural.
- Make sure the translation maintains the tone and style of the original text.
- Do not use long dashes (—) to separate phrases; I prefer the use of commas.
- If you notice any spelling mistakes or typos in the original text, correct them in the translation.

## Proper nouns and specific terms

- Pay special attention to proper nouns and specific terms. Names of people, places, organizations, and other terms that should not be translated must be kept as-is to maintain their original meaning and recognition.

## Frontmatter instructions

- The `id` field in the frontmatter will **not** be translated; it must keep its original value.
- The `title` field will be translated into Spanish.
- The `description` field will be translated into Spanish.
- The `lang` field will be changed from `"en"` to `"es"`.
- The `categories` field will not be translated; it must keep the same values as the original article, since categories are internal identifiers.
- The remaining fields (`author`, `publishedDate`, `updatedDate`, `image`, `draft`, `featured`) will remain unchanged.

## File name

- The name of the new Markdown file will be translated. It will be the Spanish version of the original name.
  - Example:
    - Original file: `/posts/en/my-example-article.md`
    - Translated file: `/posts/es/mi-articulo-de-ejemplo.md`

## Internal blog links

- If you find links to other articles on `blog.deephacking.tech`, check the article's identifier in the frontmatter and look for the same article in the other language. Once you find it, modify the URL: change `/en/` to `/es/` and replace the article ID with the translated article's ID. This applies regardless of whether the source article is in English or Spanish.
  - Example:
    - Original: `https://blog.deephacking.tech/en/my-example-article`
    - Translated: `https://blog.deephacking.tech/es/mi-articulo-de-ejemplo`

## Comments

- If the text contains any reference or call to action inviting readers to leave comments (for example, "leave your thoughts in the comments below"), remove it, as the blog currently does not have commenting functionality.