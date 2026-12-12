# livre-ia

Site du livre *L'IA travaille pour l'IA : outiller toute l'entreprise, de la production à la direction* (Marc Messéant), publié avec GitHub Pages sur https://ia.mmconsultants.fr.

## Ajouter un épisode

Créer deux fichiers dans `_episodes/`, un par langue, sur le modèle de `01-fr-...md` et `01-en-...md` :

- `number` : numéro de l'épisode, identique dans les deux langues
- `ref` : identifiant commun aux deux langues (`ep02`, `ep03`...), qui relie les versions FR et EN
- `linkedin` : adresse du post LinkedIn de l'épisode (affiche le bouton « Réagir sur LinkedIn »)
- `date`, `title`, `description`, `source`, `permalink` (`/episodes/...` en français, `/en/episodes/...` en anglais)

## Ajouter une version du PDF

1. Déposer le PDF dans `pdf/` (par exemple `IA-developpement-logiciel-v0.2.pdf`).
2. Ajouter une entrée en tête de `_data/versions.yml`, avec la date et la liste des changements en français et en anglais.

Les anciennes versions restent en ligne.

## Aperçu local

```
gem install jekyll kramdown-parser-gfm
jekyll serve
```

## Commentaires

Les épisodes affichent un fil Giscus (GitHub Discussions) dès que `giscus.category_id` est rempli dans `_config.yml`. Les nouveaux commentaires arrivent par e-mail GitHub à condition de suivre (« Watch ») le dépôt, au moins pour les discussions.
