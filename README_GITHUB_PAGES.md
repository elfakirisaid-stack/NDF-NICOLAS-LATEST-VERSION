# Déploiement sur GitHub Pages

## Fichiers à publier

Publier le contenu de ce dossier, pas le dossier parent :

- `.nojekyll`
- `index.html`
- `vendor/`
- `web.config` est utile pour IIS mais peut rester dans GitHub Pages
- `README_DEPLOIEMENT.md`

L'application doit être accessible avec `index.html` à la racine du dépôt ou du dossier de publication.

Vérifier que le dossier PDF.js contient bien ces deux fichiers :

```text
vendor/pdfjs/pdf.min.mjs
vendor/pdfjs/pdf.worker.min.mjs
```

## URL finale attendue

Si le dépôt s'appelle `note-de-frais`, l'URL GitHub Pages ressemblera à :

```text
https://VOTRE_COMPTE.github.io/note-de-frais/
```

## Point d'attention

Sur GitHub Free, le plus simple est un dépôt public. Pour un site GitHub Pages privé réservé aux collègues, il faut généralement une organisation GitHub Enterprise Cloud avec contrôle d'accès Pages.
