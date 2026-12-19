# livre-ia

Site de la méthode *L'IA travaille pour l'IA : outiller toute l'entreprise, de la production à la direction* (Marc Messéant), publié avec GitHub Pages sur https://ia.mmconsultants.fr.

## Ajouter un épisode

Créer deux fichiers dans `_episodes/`, un par langue, sur le modèle de `01-fr-...md` et `01-en-...md` :

- `number` : numéro de l'épisode, identique dans les deux langues
- `ref` : identifiant commun aux deux langues (`ep02`, `ep03`...), qui relie les versions FR et EN
- `date`, `title`, `description`, `source`, `permalink` (`/episodes/...` en français, `/en/episodes/...` en anglais)

## Ajouter une version du PDF

1. Déposer le PDF dans `pdf/` (par exemple `IA-developpement-logiciel-v0.2.pdf`).
2. Ajouter une entrée en tête de `_data/versions.yml`, avec la date et la liste des changements en français et en anglais. Déposer aussi le PDF anglais (`pdf/AI-works-for-AI-v<version>-en.pdf`) et le décrire avec `file_en` et `pages_en` : chaque version de la description de la méthode a sa traduction anglaise.

Les anciennes versions restent en ligne.

## Aperçu local

```
gem install jekyll kramdown-parser-gfm
jekyll serve
```

## Fiche d'abonnement

La fiche (`_includes/subscribe.html`, pages `/abonnement/` et `/en/subscribe/`) passe par [FormSubmit](https://formsubmit.co), qui envoie chaque inscription par email à l'adresse `subscribe_email` de `_config.yml`.

- La toute première inscription déclenche un email d'activation de FormSubmit vers cette adresse : il faut cliquer sur le lien pour que les inscriptions suivantes arrivent.
- Après l'activation, FormSubmit fournit un alias aléatoire : le mettre à la place de l'adresse dans `subscribe_email`, pour qu'elle n'apparaisse plus dans le code des pages.
- À chaque nouvelle version de la description de la méthode, prévenir les abonnés par email (en copie cachée), avec le journal des changements et le lien vers `/versions/`.
