# Portefeuille de technologies SATT Nord

Site statique (Astro) publié sur GitHub Pages : https://sattnord.github.io/

- Ajouter une technologie : copier `src/content/projets/_exemple.md`, renommer, remplir, passer `publie: true`.
- Déposer la fiche PDF dans `public/fiches/` et la référencer dans `fiche_pdf`.
- Version anglaise (/en/) : ajouter la traduction dans `src/content/projets-en/` avec le même nom de fichier.
- Lien de suivi pour un prospect : ajouter `?p=nom-du-prospect` à l'adresse d'une page.
- Statistiques : renseigner `PUBLIC_POSTHOG_PROJECT_TOKEN` et `PUBLIC_POSTHOG_HOST` (`.env` en local, variables Actions sur GitHub ; voir `.env.example`).
- Chaque modification fusionnée sur `main` redéploie le site.

Voir `CLAUDE.md` pour le détail.
