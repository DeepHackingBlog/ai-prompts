# ai-prompts

> **English:** You can read this documentation in [README.md](README.md).

Colección de prompts de IA para revisar y preparar artículos antes de publicarlos en el [Deep Hacking Blog](https://blog.deephacking.tech/es/).

## Propósito

Este repositorio contiene prompts diseñados para usarse con un asistente de IA (por ejemplo, ChatGPT, Claude) con el objetivo de:

1. **Revisar** un artículo — corregir el frontmatter, validar la estructura, subsanar problemas de estilo y asegurarse de que cumple los estándares de publicación del blog.
2. **Traducir** un artículo — generar una traducción de calidad al idioma contrario, actualizando el frontmatter y los enlaces internos.

## Soporte multiidioma del blog

El blog es multiidioma (español e inglés), por lo que existen dos conjuntos de prompts — uno por cada idioma de origen. Usa el par que corresponda al idioma en que se ha escrito el artículo original.

### Si el artículo se ha escrito originalmente en **español**

| Paso | Archivo | Descripción |
|------|---------|-------------|
| 1 | [prompt-revision-articulos.md](prompt-revision-articulos.md) | Revisa y corrige el artículo en español |
| 2 | [prompt-traduccion-articulos.md](prompt-traduccion-articulos.md) | Lo traduce de español a inglés |

### Si el artículo se ha escrito originalmente en **inglés**

| Paso | Archivo | Descripción |
|------|---------|-------------|
| 1 | [prompt-article-review.md](prompt-article-review.md) | Revisa y corrige el artículo en inglés |
| 2 | [prompt-article-translation.md](prompt-article-translation.md) | Lo traduce de inglés a español |

## Importante: ejecutar estos prompts dentro del repositorio de contenido

Algunos prompts contienen referencias a rutas relativas (por ejemplo, `content/categories.ts`, `content/authors/*/`, `posts/es/`, `posts/en/`) que solo existen en el repositorio [DeepHackingBlog/content](https://github.com/DeepHackingBlog/content).

**Se recomienda encarecidamente ejecutar estos prompts únicamente después de haber movido el artículo al repositorio `content` clonado,** para que la IA pueda resolver correctamente esas rutas, verificar las categorías y autores existentes y escribir el archivo traducido en la ubicación correcta.

```
# Flujo recomendado
git clone https://github.com/DeepHackingBlog/content
# Mueve tu artículo a la carpeta posts/ correspondiente
# Después ejecuta los prompts sobre el artículo
```

## Esquema del flujo de trabajo

```
Artículo (idioma original)
        │
        ▼
  Paso 1 – Prompt de revisión
  (corregir frontmatter, estructura y estilo)
        │
        ▼
  Artículo revisado
        │
        ▼
  Paso 2 – Prompt de traducción
  (traducir + actualizar frontmatter y enlaces)
        │
        ▼
  Artículo traducido (otro idioma)
```
