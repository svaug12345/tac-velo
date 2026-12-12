# TAC Vélo

Site vitrine de **TAC Vélo** : Julien, mécanicien vélo à Gif-sur-Yvette (atelier et domicile).
Tarifs, déroulé d'une intervention, diagnostic en ligne, astuces d'entretien, questions fréquentes et contact.

**En ligne** : https://tac-velo.fr/ (GitHub Pages, branche `main`, domaine réglé par le fichier `CNAME`).

## Technologies

- Une seule page `index.html` (HTML, CSS et JavaScript dans le même fichier), sans étape de compilation.
- Page installable (PWA) : `manifest.webmanifest`, `sw.js`, `icones/`.
- Polices Archivo et Figtree hébergées dans `polices/` (pas d'appel à Google Fonts, pour le RGPD).
- Référencement : `robots.txt`, `sitemap.xml`, données structurées dans `index.html`.

## Installer et lancer

Rien à installer pour consulter le site. Pour essayer une modification sur son ordinateur,
il faut seulement Python. À la racine du dépôt :

```
python -m http.server 8000
```

puis ouvrir http://localhost:8000/.

## Mettre en ligne

Tout ce qui est poussé sur `main` est en ligne une minute ou deux plus tard.
Ne pas supprimer ni modifier `CNAME` : sans lui, tac-velo.fr ne répond plus.

Les règles de rédaction du site (ton, endroits où un prix est répété, numéro de version à augmenter)
sont dans [`CLAUDE.md`](CLAUDE.md) : à lire avant toute modification du contenu.

## Fichiers

| Fichier | Rôle |
|---|---|
| `index.html` | toute la page |
| `404.html` | page « introuvable » |
| `manifest.webmanifest`, `sw.js`, `icones/` | installation sur le téléphone, icônes, image de partage |
| `polices/` | polices du site |
| `robots.txt`, `sitemap.xml` | consignes et plan du site pour les moteurs de recherche |
| `CNAME` | nom de domaine (réglage GitHub Pages) |
| `CLAUDE.md` | notes détaillées pour modifier le site |
