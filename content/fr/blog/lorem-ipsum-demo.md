---
title: "Lorem ipsum dolor sit amet"
date: 2026-12-18
description: "Article de démonstration : titres, texte, listes, citation, tableau et code."
tags: ["Démo", "Markdown"]
toc: true
---

Lorem ipsum dolor sit amet, **consectetur adipiscing elit**. Sed do eiusmod tempor
incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud
exercitation ullamco laboris *nisi ut aliquip* ex ea commodo consequat.

Duis aute irure dolor in reprehenderit in voluptate velit esse `cillum dolore` eu
fugiat nulla pariatur — [un lien d'exemple](https://example.com) pour voir le rendu.

## Titre de niveau 2

Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt
mollit anim id est laborum.

### Titre de niveau 3

- Premier point d'une liste à puces
- Deuxième point, avec un peu plus de texte pour voir comment il passe à la ligne
- Troisième point
  - Sous-point imbriqué
  - Un autre sous-point

#### Titre de niveau 4

1. Premier élément numéroté
2. Deuxième élément numéroté
3. Troisième élément numéroté

##### Titre de niveau 5

> Sed ut perspiciatis unde omnis iste natus error sit voluptatem accusantium
> doloremque laudantium, totam rem aperiam, eaque ipsa quae ab illo inventore.

###### Titre de niveau 6

At vero eos et accusamus et iusto odio dignissimos ducimus qui blanditiis
praesentium voluptatum deleniti atque corrupti quos dolores et quas molestias.

### Bloc de code

```python
def hello(name: str) -> str:
    """Une petite fonction d'exemple."""
    return f"Hello, {name}!"

print(hello("Steven"))
```

```bash
# Exemple de commande shell
hugo server -D --bind 127.0.0.1 --port 1313
```

### Tableau

| Niveau | Balise | Exemple          |
|--------|--------|------------------|
| 2      | `h2`   | Section          |
| 3      | `h3`   | Sous-section     |
| 4      | `h4`   | Sous-sous-section |

---

Nemo enim ipsam voluptatem quia voluptas sit aspernatur aut odit aut fugit, sed
quia consequuntur magni dolores eos qui ratione voluptatem sequi nesciunt.
