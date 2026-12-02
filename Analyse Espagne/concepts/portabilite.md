---
type: Guideline
title: "Portabilité GitHub / VS Code"
description: "Conventions pour qu'un bundle OKF reste lisible et navigable dans VS Code et sur GitHub, sans casser la conformité v0.3."
tags: [okf, portabilite, github, vscode, navigation]
status: stable
generated_by: "opencode/deepseek-v4.1-flash-free"
generated_at: "2026-12-02T12:00:00Z"
---

[Accueil](../index.md) › [Concepts](./index.md)

# Pourquoi cette fiche

OKF est permissif, mais ni GitHub ni VS Code n'en connaissent les conventions : ils appliquent les règles **Markdown/GitHub Flavored Markdown**. Cette fiche fixe les règles qui satisfont les trois à la fois. Elle est réutilisable telle quelle dans les autres bundles.

# Les 10 règles

| # | Règle | Raison |
|---|---|---|
| 1 | **Liens internes toujours relatifs** (`./`, `../`), jamais `/` | Seule forme résolue de façon identique par OKF v0.3, GitHub et VS Code |
| 2 | **Images optionnelles** : si le bundle est publié, **transcrire les visuels en tableaux** (droits) ; sinon, images en relatif dans `images/` | Évite la redistribution de médias protégés tout en gardant l'information |
| 3 | **`index.md` = sommaire OKF** ; **`README.md` = page d'accueil GitHub** | GitHub affiche `README.md` en bas d'un dossier, pas `index.md` |
| 4 | **Fil d'Ariane** en tête de chaque concept | Compense l'absence de navigation automatique |
| 5 | **Noms de fichiers ASCII**, sans espace ni accent | URL stables, pas d'encodage `%C3%A9` |
| 6 | **Frontmatter court** (type, title, description, tags) | GitHub le rend en tableau ; trop de bruit nuit à la lecture |
| 7 | **Pas de lien mort** (contrairement à OKF qui les tolère) | Un lien mort = 404 sur GitHub |
| 8 | **Ancres ASCII** ou explicites pour les liens vers un titre | Les ancres GFM suppriment les accents |
| 9 | **Valider les liens** avant publication | Script local ou CI |
| 10 | **Frontmatter YAML plat et valeurs quotées** : aucun `:` non protégé dans une valeur | Un `:` non quoté invalide le YAML → Obsidian affiche tout le bloc en brut (rouge) |

# Règle 1 — le point décisif

OKF v0.3 (§6.2) a aligné sa résolution sur celle de GitHub :

| Écriture | OKF v0.3 | GitHub | VS Code (Ctrl+clic) |
|---|---|---|---|
| `/article.md` | racine du bundle | racine du **dépôt** | ❌ |
| `../article.md` | dossier du fichier | ✅ | ✅ |

Conséquence : un bundle peut être à la racine d'un dépôt **ou** dans un sous-dossier. Avec des liens absolus, seul le premier cas fonctionne.

# Règle 10 — le piège YAML d'Obsidian

Un `:` suivi d'une espace, dans une valeur **non quotée**, coupe le scalaire et rend le frontmatter invalide :

```yaml
# INVALIDE — le YAML ne se parse pas
description: Données du vote si seulement les femmes votaient : gauche 54 %, droite 43 %

# VALIDE
description: "Données du vote si seulement les femmes votaient : gauche 54 %, droite 43 %"
```

Conséquence concrète : quand le YAML est invalide, **Obsidian n'affiche plus les propriétés** et montre tout le bloc en brut (rouge) en tête de note. GitHub, plus permissif, affiche simplement un tableau vide.

Règles pratiques :

- **Toute valeur de texte est entre guillemets** (`title`, `description`, sources…).
- Le frontmatter reste **plat** : pas d'objet imbriqué (`generated: { by, at }` → `generated_by`, `generated_at`).
- Les clés inconnues sont explicitement tolérées par OKF v0.3 (§4.1), la conformité n'est pas affectée.

# Recette : README sans duplication

Le `README.md` de la racine peut reprendre le contenu de `index.md`, mais :

- il ne porte **pas** de frontmatter (ce n'est alors pas un concept, ce qui est autorisé en v0.3) ;
- il peut se contenter d'un **sommaire + rendu visuel des images** ;
- en cas de divergence, `index.md` reste la référence.

D'où le triptyque :

| Fichier | Rôle |
|---|---|
| `index.md` | sommaire normatif OKF |
| `README.md` | accueil GitHub |
| `log.md` | journal des modifications |

# Astuces VS Code

- **Ctrl + clic** sur un lien relatif ouvre la cible (les liens absolus `/…` ne résolvent pas).
- Extension *Markdown All in One* : sommaire automatique, formatage des tableaux.
- Ouvrir le dossier **du bundle** comme workspace : les chemins relatifs restent valides.
- L'aperçu (`Ctrl+Shift+V`) affiche correctement les images `../images/…`.

# Astuces GitHub

- Les liens vers un `.md` s'ouvrent rendus ; un lien vers un dossier ne fonctionne pas → viser un fichier.
- Les tableaux GFM et les notes de bas de page sont supportés.
- Un `README.md` par sous-dossier évite de chercher `index.md` manuellement.
- Le frontmatter YAML est rendu en tableau en tête de fichier : garder les clés essentielles.

# Liste de contrôle avant publication

- [ ] Aucun lien ne commence par `/`
- [ ] Frontmatter YAML valide : valeurs de texte quotées, aucun `:` nu
- [ ] Aucun média sous droits dans le bundle (ou droits vérifiés)
- [ ] Données des visuels transcrites en tableaux
- [ ] `README.md` présent à la racine (et dans les sous-dossiers visités)
- [ ] Fil d'Ariane présent dans chaque concept
- [ ] Noms de fichiers ASCII
- [ ] `index.md` et `log.md` conformes
- [ ] Script de validation des liens passé

# Script de validation des liens

```python
import os, re
root = "."
ok = True
for dp, _, fns in os.walk(root):
    for fn in fns:
        if not fn.endswith(".md"):
            continue
        p = os.path.join(dp, fn)
        for target in re.findall(r"\]\(([^)#]+\.(?:md|png))", open(p, encoding="utf-8").read()):
            if target.startswith(("http://", "https://")):
                continue
            tp = os.path.normpath(os.path.join(dp, target))
            if not os.path.exists(tp):
                print("CASSÉ:", os.path.relpath(p), "->", target)
                ok = False
print("OK" if ok else "ERREURS")
```

# Liens

- [Article de synthèse](../article.md)
- [Méthodologie](./methodologie.md)
- [Spécification OKF v0.3](https://okf.md/spec/)

# Citations

[1] Open Knowledge Format v0.3 — résolution des chemins (§6.2). <https://okf.md/spec/>
[2] GitHub Flavored Markdown — spécification. <https://github.github.com/gfm/>
