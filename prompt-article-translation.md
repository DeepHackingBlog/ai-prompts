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

- If you find links to other articles on `blog.deephacking.tech`, look in `posts/es/` for the article with the same `id` in its frontmatter (the `id` is shared by both versions of an article). The Spanish URL uses that file's name, without `.md` and in lowercase, and changes `/en/` to `/es/`. This applies to both full and relative URLs (`/en/posts/...`).
  - Example:
    - Original: `https://blog.deephacking.tech/en/posts/how-the-kerberos-protocol-works/`
    - Translated: `https://blog.deephacking.tech/es/posts/como-funciona-el-protocolo-kerberos/`
- If the link has an anchor (`#...`), replace it with the anchor of the equivalent heading in the Spanish article, following the rules in the "Table of contents and anchors" section.

## Table of contents and anchors

- Table of contents anchors (`#...`) are generated from the text of each heading. When you translate the headings, regenerate the anchors from the translated text; do not copy them from the original or translate them word by word.
- Rules for writing an anchor:
  - Everything in lowercase.
  - Every space becomes a hyphen (`-`). This means a hyphen surrounded by spaces in the heading becomes three consecutive hyphens.
  - Punctuation, symbols, and emojis are removed: `¿`, `?`, `¡`, `!`, `:`, `,`, `.`, `;`, `(`, `)`, quotes, `/`, `#`, `&`, `~`, etc.
  - Accented letters, `ñ`, numbers, hyphens, and underscores are kept.
  - If two headings produce the same anchor, the second one gets `-1` appended, the third one `-2`, and so on.
- Examples:
  - `## What is the BSCP?` → `## ¿Qué es el BSCP?` → `#qué-es-el-bscp`
  - `## Example 1 - Same Origin` → `## Ejemplo 1 - Mismo origen` → `#ejemplo-1---mismo-origen`

## Images

- Do not change image paths or file names: the translated version uses exactly the same paths as the original (for example, `./images/burp-capture-1.png`). Translate only the alternative text (`alt`).

## Comments

- The blog has no comments. If the text invites readers to leave comments (for example, "leave your thoughts in the comments below"), replace the invitation with one to the [Discord de Deep Hacking](https://discord.gg/TVcDmHduAm). If the original already invites readers to the Deep Hacking Discord, translate it and keep the link.