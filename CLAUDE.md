# Site « Portefeuille de technologies » d'Alexis (SATT Nord)

Site statique qui présente les technologies SATT Nord proposées en licence, en codéveloppement ou en création de startup.
Alexis partage un lien par prospect et suit ce qui est lu : pages vues, temps de lecture, téléchargement de la fiche PDF, clics de contact.

## Dépôts et publication
- Site en ligne : https://sattnord.github.io/ — dépôt `sattnord/sattnord.github.io` (organisation GitHub « sattnord », propriétaire APASAT59).
- L'application Claude pour GitHub n'est pas installée sur l'organisation : Claude ne peut pas y pousser directement.
- Claude travaille dans la copie `APASAT59/sattnord-site` (fork), pousse sur `main` de la copie, puis ouvre une pull request
  vers `sattnord/sattnord.github.io` et la fusionne dans le navigateur intégré (compte APASAT59).
- Chaque fusion sur `main` de `sattnord/sattnord.github.io` redéploie le site (.github/workflows/deploy.yml, source Pages « GitHub Actions »).
- Avant de modifier, resynchroniser la copie : `git fetch upstream main` (remote `upstream` = sattnord/sattnord.github.io).

## Pile technique
- Astro 7, sortie 100 % statique. Police Archivo auto-hébergée (@fontsource-variable/archivo, axe de largeur utilisé pour les noms).
- Toujours construire les liens internes avec `import.meta.env.BASE_URL`.
- Logo SATT Nord officiel (ruban « S » vert, bleu, violet), fourni par Alexis le 21 déc. 2026 (200×200, fond blanc) :
  `public/logo-satt-nord.png` = même logo, fond blanc rendu transparent et marges rognées (200×144), pour l'en-tête ;
  `public/logo-satt-nord-partage.png` = fichier d'origine, image d'aperçu des liens (og:image) ;
  `public/logo-satt-nord-blanc.png` = version blanche reprise de sattnord.fr (140×126), pour le pied de page sombre.
  Ne pas utiliser le logo bleu de la fiche COMMANDO ni l'ancien logo à ronds.
- Design « fiche technique » : règles fines, tableaux de caractéristiques, un dessin au trait par technologie
  (src/components/Figure.astro, style figure de brevet). Couleurs dans src/styles/global.css. Pas de cartes ombrées.

## Langues
- Français à la racine (`/`, `/projets/<id>/`, `/confidentialite/`), anglais sous `/en/` (`/en/`, `/en/technologies/<id>/`, `/en/privacy/`).
- Textes d'interface et adresses : `src/i18n.ts`. Les pages sont des composants communs (`src/components/Page*.astro`)
  appelés par de petits fichiers dans `src/pages/` et `src/pages/en/`. Sélecteur FR | EN dans l'en-tête (langue courante en noir), balises hreflang.
- GitHub Pages met les pages en cache 10 min (max-age=600) : après un déploiement, recharger (Cmd+Maj+R) pour voir la nouvelle version.
- Contenu anglais : `src/content/projets-en/<id>.md` (textes seulement : accroche, domaine, stade, priorité, corps).
  Caractéristiques (TRL, brevet, modalités, figure, fiche) reprises de la version française. Sans traduction, la techno
  n'apparaît pas en anglais. Fiches PDF anglaises : `fiche_pdf` dans le fichier anglais ; sinon la fiche française est
  proposée avec la mention « PDF in French ».
- Anglais britannique (optimised, fibre, defence).

## Contenu
- Une technologie = un fichier Markdown dans `src/content/projets/` (schéma dans `src/content.config.ts`, modèle `_exemple.md`).
- Le nom du fichier donne l'adresse : `commando.md` → `/projets/commando/` et `/en/technologies/commando/`. `publie: false` = brouillon non généré.
- Fiches PDF dans `public/fiches/`, référencées par `fiche_pdf` ; sans fiche, la page propose « Demander la fiche technique ».
- Réglages généraux (contact, adresse, clé PostHog, indexation) dans `src/site.config.ts` ; textes d'interface dans `src/i18n.ts`.
- Dépôt public : uniquement des informations non confidentielles. Ne publier que des technologies dont le brevet est publié
  ou dont la diffusion a été validée par Alexis (risque de divulgation avant dépôt).
- Technologies publiées (déc. 2026) : COMMANDO, WAKE UP RADIO, CROSS, RESTO. Textes tirés de la base Notion Technologies
  et des fiches officielles, réécrits pour des prospects, traduits en anglais. Toutes ont une fiche PDF ; en anglais, il manque celle de WAKE UP RADIO.

## Suivi des prospects
- Lien par prospect : `?p=<identifiant>` (ex. `?p=ford-motor`), recopié sur les liens internes.
- `src/scripts/tracking.ts` : PostHog (projet UE, eu.i.posthog.com), actif depuis le 21 déc. 2026 (clé dans `SITE.posthog.cle`). Persistance en mémoire :
  aucun cookie ni stockage sur l'appareil. Le prospect est l'identifiant PostHog (bootstrap) et une propriété de chaque événement,
  comme `langue` (fr | en).
- Événements : `$pageview`, `temps_lecture` (secondes, envoyées à chaque sortie d'onglet : additionner),
  `fiche_pdf_telechargee` (`data-track="pdf"`), `contact_clic` (`data-track="contact"`, `data-intention` contact | fiche).
- La page /confidentialite/ adapte son texte selon que le suivi est actif ou non. À faire valider par la juriste / DPO SATT Nord.

## Commandes
- `npm install`, `npm run dev`, `npm run build`, `npm run preview`.
