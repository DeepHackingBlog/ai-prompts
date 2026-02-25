# ai-prompts

> **Español:** Puedes leer esta documentación en [README.es.md](README.es.md).

A collection of AI prompts used to review and prepare blog articles before publishing them to [Deep Hacking Blog](https://blog.deephacking.tech/en/).

## Purpose

This repository contains prompts designed to be used with an AI assistant (e.g., ChatGPT, Claude) to:

1. **Review** an article — fix frontmatter, validate structure, correct style issues, and ensure it meets the blog's publishing standards.
2. **Translate** an article — produce a high-quality translation in the opposite language, updating the frontmatter and internal links accordingly.

## Blog language support

The blog is multilingual (Spanish and English), so there are two sets of prompts — one per source language. Use the pair that matches the language the original article was written in.

### If the article was originally written in **Spanish**

| Step | File | Description |
|------|------|-------------|
| 1 | [prompt-revision-articulos.md](prompt-revision-articulos.md) | Reviews and corrects the Spanish article |
| 2 | [prompt-traduccion-articulos.md](prompt-traduccion-articulos.md) | Translates it from Spanish to English |

### If the article was originally written in **English**

| Step | File | Description |
|------|------|-------------|
| 1 | [prompt-article-review.md](prompt-article-review.md) | Reviews and corrects the English article |
| 2 | [prompt-article-translation.md](prompt-article-translation.md) | Translates it from English to Spanish |

## Important: run these prompts inside the content repository

Some prompts contain references to relative paths (e.g., `content/categories.ts`, `content/authors/*/`, `posts/es/`, `posts/en/`) that only exist in the [DeepHackingBlog/content](https://github.com/DeepHackingBlog/content) repository.

**It is strongly recommended to run these prompts only after the article has been moved into the cloned `content` repository,** so that the AI can correctly resolve those paths, verify existing categories and authors, and write the translated output file to the right location.

```
# Recommended workflow
git clone https://github.com/DeepHackingBlog/content
# Move your article into the appropriate posts/ folder
# Then run the prompts against the article
```

## Prompt workflow overview

```
Article (original language)
        │
        ▼
  Step 1 – Review prompt
  (fix frontmatter, structure, style)
        │
        ▼
  Reviewed article
        │
        ▼
  Step 2 – Translation prompt
  (translate + update frontmatter & links)
        │
        ▼
  Translated article (other language)
```
