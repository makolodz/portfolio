# Portfolio : maxiko.fr

Mon site personnel, en ligne sur **[maxiko.fr](https://maxiko.fr)** : qui je suis, mes projets, mon parcours, mes services en freelance et un blog.

> **Étape du parcours :** première version en BUT MMI 2e année (janvier 2026), puis refonte complète en 3e année (novembre 2026), au début de mon alternance.

## Le site

- **Accueil** : présentation, projets, stack, parcours, FAQ et contact sur une seule page.
- **Projets** : chaque projet est raconté en étude de cas (contexte, rôle, démarche, résultat).
- **Services** (`/services`) : ce que je propose en freelance, avec des tarifs indicatifs.
- **Blog** : retours d'expérience sur mes projets et ce que j'apprends.

La refonte suit une direction visuelle « Eau vive », tirée du kayak : le haut de l'accueil est une scène Three.js avec une cascade et un kayakiste.

## Choix techniques

- **Astro**, avec des collections de contenu en Markdown pour les projets et les articles : ajouter un projet revient à ajouter un fichier.
- **Three.js** pour la scène de l'accueil.
- Les informations du site (rôle, disponibilité, liens) sont réunies dans [`src/data/site.ts`](src/data/site.ts), et les sections dans [`src/data/profil.ts`](src/data/profil.ts). Un champ pas encore rempli s'affiche surligné « à compléter » et apparaît dans la console au build, pour ne rien publier d'inventé.
- SEO : balises meta par page et `sitemap.xml` généré.

## Lancer en local

```bash
npm install
npm run dev       # http://localhost:4321
npm run build     # site statique dans dist/
```

| Chemin | Contenu |
|---|---|
| `src/pages/` | Accueil, services, blog, 404, sitemap |
| `src/components/sections/` | Les sections de l'accueil |
| `src/content/projets/`, `src/content/blog/` | Projets et articles en Markdown |
| `src/scripts/scene/` | La scène Three.js de l'accueil |
| `src/data/` | Contenus et réglages du site |
