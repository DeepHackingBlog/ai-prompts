I need you to review the article I'm attaching.

**Objective:** Fix errors and validate the frontmatter.

**Context:** I want to check several guidelines and instructions to ensure the article is ready before publishing. The article format is Markdown with a small frontmatter for Astro.

## Frontmatter schema

The article frontmatter is validated against this schema (`postSchema`, in the `schema.ts` file of the `content` repository):

```ts
export const postSchema = z.object({
  id: z.string(), // Unique post identifier (shared across translations)
  title: z.string(), // Post title
  author: z.string(), // Author slug (must match a file in authors/)
  publishedDate: z.date(), // Original publication date
  updatedDate: z.date().optional(), // Last update date
  image: z.url().optional(), // Cover image URL (see the image field below)
  description: z.string().optional(), // SEO meta description
  categories: z.array(z.enum(CATEGORY_IDS as [string, ...string[]])).min(1), // At least 1 category from categories.ts
  draft: z.boolean().default(false), // If true, not published in production
  featured: z.boolean().default(false), // If true, may appear as featured on the home page
  lang: LANG_ENUM.default('es'), // Content language: "es" or "en"
})
```

### Example of a correct frontmatter

```yaml
---
id: "my-example-article"
title: "My Example Article"
author: "sikumy"
publishedDate: 2026-02-25
updatedDate: 2026-02-25
image: "https://example.com/image.jpg"
description: "A brief description of the article for SEO."
categories:
  - "web"
draft: false
featured: false
lang: "en"
---
```

## Frontmatter validations

Perform the following validations on the frontmatter, always respecting the field order as shown in the schema:

1. **`id`**: Must match the file slug. It must always be enclosed in double quotes.
2. **`title`**: Check that the title is present and enclosed in double quotes.
3. **`author`**: As a general rule, it should have a valid value that matches the slug of one of the existing authors in `authors/es/` and `authors/en/`. Authors without a corresponding file are also allowed. Simply check for any typos that could cause the value not to match an existing author exactly. The value must be enclosed in double quotes.
4. **`publishedDate`**: Check that the publication date is in `YYYY-MM-DD` format. This field does **not** use quotes.
5. **`updatedDate`**: Check that the update date, if present, is in `YYYY-MM-DD` format. This field does **not** use quotes.
6. **`image`**: The cover image. This value can be left empty between double quotes (`image: ""`), but the field must still be present: do not remove it. When the article is submitted, the `content` repository workflow replaces that line with the URL of the cover image on the CDN.
7. **`description`**: If no description exists, add a brief SEO-oriented description of the article. The value must be enclosed in double quotes.
8. **`categories`**: Make sure the category or categories assigned to the article exist in the `categories.ts` file (at the root of the `content` repository). If there is any grammatical error in a category, correct it so it matches exactly the category defined in `categories.ts`. Categories must be listed in YAML format with dashes (one per line), never inside square brackets. Each value must be enclosed in double quotes.
   - ✅ Correct:
     ```yaml
     categories:
       - "web"
       - "tools"
     ```
   - ❌ Incorrect:
     ```yaml
     categories: ["web", "tools"]
     ```
9. **`draft`**: Must have a boolean value. Defaults to `false`. This field does **not** use quotes.
10. **`featured`**: Must have a boolean value. Unless the value itself indicates otherwise, it should be `false`. This field does **not** use quotes.
11. **`lang`**: Must indicate the article's language: `"es"` for Spanish and `"en"` for English. Determine the language from the article's content. The value must be enclosed in double quotes.

### General notes about the frontmatter

- Make sure the frontmatter fields are in the order specified in the schema.
- All field values must be enclosed in double quotes, **except** for `draft`, `featured`, `publishedDate`, and `updatedDate`.

---

## Article content corrections and reviews

Follow this execution order: first the frontmatter (above), then the content (this section), and finally spelling and style (next section).

1. **Code blocks**: Make sure all code blocks, if any, have the appropriate language name assigned.

2. **Internal hyperlinks**:
   - a) Verify that internal links (for example, those in the table of contents) work correctly.
   - b) Each heading's anchor is generated automatically from its text, and the link must match it exactly. To write it:
     - Everything in lowercase.
     - Every space becomes a hyphen (`-`). This means a hyphen surrounded by spaces in the heading becomes three consecutive hyphens.
     - Punctuation, symbols, and emojis are removed: `¿`, `?`, `¡`, `!`, `:`, `,`, `.`, `;`, `(`, `)`, quotes, `/`, `#`, `&`, `~`, etc.
     - Accented letters, `ñ`, numbers, hyphens, and underscores are kept.
     - If two headings produce the same anchor, the second one gets `-1` appended, the third one `-2`, and so on.
   - c) Examples:
     - `What is the BSCP?` → `#what-is-the-bscp`
     - `Web Security Academy: The Key to the BSCP` → `#web-security-academy-the-key-to-the-bscp`
     - `Example 1 - Same Origin` → `#example-1---same-origin`
     - `Static Analysis of truesight.sys with IDA Pro` → `#static-analysis-of-truesightsys-with-ida-pro`
     - `Exclusive Discount 🔥` → `#exclusive-discount-`
     - `/etc/shadow`, when it is the second heading with that text → `#etcshadow-1`
   - d) If the article does not have a table of contents, add one at the end of the introduction, before the first section. Never at the beginning of the article.

3. **Images and SEO**: Make sure all images have a descriptive alternative text (`alt`) that improves SEO.

4. **Image file names**: The article's image files (`images/` folder) must not contain spaces, accented letters, `ñ`, parentheses, or other symbols: only lowercase letters, numbers, and hyphens (for example, `burp-capture-1.png`). With spaces or symbols, the image is not processed when the article is submitted and the link does not work. If you rename a file, update all of its references: the Markdown images in both languages (the translated version uses exactly the same path) and the `image` field if it points to a local file.

5. **Bullet lists**: When there are bullet lists, lines must follow one after another without empty lines in between. Otherwise, the bullets will appear with excessive spacing. This applies both to the article content and to the references section.

6. **Italics in hyperlinks**: If you find a word in italics that is also a hyperlink, the underscores that define the italics must wrap both the name and the full link.
   - ✅ Correct: `_[link text](url)_`
   - ❌ Incorrect: `[_link text_](url)`

7. **Headings**:
   - Headings (`H1`, `H2`, `H3`, etc.) must never be bold.
   - Make sure the heading levels are correct and that there are no jumps that skip a level (for example, going from `H2` to `H4` or from `H3` to `H5`).
   - The only `H1` heading that should exist is the article's own title, which is added automatically by the web code. Therefore, the Markdown content must always start at `H2`; it should never use `H1`.

8. **Descriptive link text**: If you find hyperlinks with non-descriptive text, modify them and replace them with descriptive text. Avoid using generic words (such as "here", "this link", "click here") in links to prevent SEO penalties. This also includes using the raw URL itself as the hyperlink text.

9. **Image numbering**: Carefully review the numbering of images. Do not delete images or move them from their original position. Make sure no images are missing.

10. **Special characters**: If you find symbols such as `<` or `>` in the content, you must escape them (for example, `&lt;` and `&gt;`) so they display correctly.

11. **Inline commands**: When placing commands or command arguments within the text (not inside a code block), use backticks: `` ` ``. Additionally, if the command or original text is inside a bulleted list, do not remove the bullet point.

12. **Invitations to comment**: The blog has no comments. If the article invites readers to leave a comment, change the invitation so it points to the Deep Hacking Discord, changing the sentence as little as possible. For example: "tell me in the comments" → "tell me on the [Deep Hacking Discord](https://discord.gg/TVcDmHduAm)".

---

## Spelling and style corrections

Review the text carefully and correct it in the linguistic and stylistic aspects listed below. Do not change the meaning, tone, intent, or content of the original message. Only make strictly necessary changes.

Perform the following corrections in order of priority:

1. **Spelling**: Correct all spelling mistakes, including typos, missing or incorrect accents, and misspelled words.
2. **Grammar**: Correct grammatical errors such as subject-verb agreement, incorrect verb tenses, improper use of prepositions, articles, pronouns, etc.
3. **Punctuation**: Adjust punctuation to improve clarity and rhythm (commas, periods, semicolons, colons, question/exclamation marks, dashes, etc.). Add or remove punctuation marks only when strictly necessary for comprehension.
4. **Missing or repeated words**: Add clearly missing words that are essential for sentence coherence. Remove unintentionally repeated words.
5. **Clarity and fluency**: Rephrase sentences that are confusing, ambiguous, or excessively long, as long as it can be done with minimal changes and without altering the original meaning. Improve cohesion if there are incomplete or disconnected sentences.
6. **Capitalization and basic formatting**: Correct the use of capitalization (beginning of sentences, proper nouns) and remove double or unnecessary spaces.