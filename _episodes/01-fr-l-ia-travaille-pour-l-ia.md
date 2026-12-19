---
number: 1
ref: ep01
lang: fr
date: 2026-12-12
title: "L'IA travaille pour l'IA"
description: "Neuf professionnels du logiciel sur dix se servent de l'IA. Ce qu'ils lui confient, et pourquoi un seul maillon sans IA suffit à engorger toute la chaîne."
source: "l'introduction de la description de la méthode (version 0.1)"
permalink: /episodes/01-l-ia-travaille-pour-l-ia/
---

En 2025, d'après le rapport DORA 2025 de Google, neuf professionnels du logiciel sur dix se servaient déjà de l'IA, deux heures par jour en moyenne. Plus personne ne se demande s'il faut y aller. On se demande plutôt ce qu'on lui confie et ce que cela change, du développeur jusqu'à la direction.

Ceux qui s'en servent restent pourtant partagés. Plus de 80 % des utilisateurs interrogés par DORA se disent plus productifs, et 24 % seulement font vraiment confiance à ce que l'IA leur rend. L'enquête Stack Overflow 2025 va dans le même sens : 29 % des développeurs croient à l'exactitude des réponses, alors qu'ils étaient 40 % un an plus tôt. Ce qui les agace le plus est le code « presque juste », celui qu'on croit bon jusqu'au jour où il pose problème.

Mesurer le gain réel est plus difficile qu'on ne le croit. En 2025, l'organisme de recherche METR a observé des développeurs expérimentés sur leur propre code : avec l'IA, ils allaient 19 % moins vite, tout en étant persuadés d'avoir gagné 20 %. La mise à jour de 2026, faite avec des outils plus récents, trouve cette fois un gain de 4 à 18 %. Mais une partie des développeurs refusent maintenant de faire certaines tâches sans IA, si bien que la comparaison devient bancale.

## La thèse de la méthode

DORA résume la situation par une formule que je reprends volontiers : l'IA est « un miroir et un multiplicateur ». Une équipe qui teste sérieusement et relit son code va plus vite avec elle. Là où ces habitudes manquent, elle fait grossir la dette et les risques, et plus vite qu'avant.

Mon propre fil rouge va plus loin.

> Dans une organisation qui a vraiment intégré l'IA, l'IA travaille pour l'IA.

Les équipes apportent les idées et la direction fixe le cap, tandis que le travail de production et de vérification passe de machine en machine. J'écris donc la documentation d'abord pour les assistants IA que les autres salariés interrogeront. Et je préfère la faire rédiger elle-même par un assistant IA, qui sait mieux que moi ce qu'une autre IA comprendra.

Les tests suivent la même logique : ils partent d'une spécification lisible par une IA, spécification que l'IA a souvent écrite elle-même.

Dans cet enchaînement de tâches, il suffit alors d'un maillon resté à l'écart pour que tout s'engorge à cet endroit. Celui qui travaille sans IA ne peut tout simplement pas suivre. Quand ses voisins produisent avec l'IA, le volume change d'échelle : plus de code, plus de versions, plus de documentation et plus de tests arrivent sur son bureau.

Placé en aval, il devient le goulot, et on finit par lui demander d'aller plus vite, c'est-à-dire de relire moins bien ou de valider ce qu'il n'a pas eu le temps de comprendre.

Placé en amont, le problème s'inverse. Il ne produit ni assez, ni sous une forme qu'une IA sait reprendre : une spécification rédigée à l'ancienne, avec ses implicites, oblige l'IA suivante à deviner, et ceux qui attendent son travail restent sans matière.

Dans les deux cas, la personne n'y est pour rien. C'est son outillage qui manque, et c'est pourquoi l'IA doit arriver à tous les maillons de la chaîne, pas seulement chez les développeurs.

Je tiens aussi à un garde-fou : aller plus vite n'est pas un but en soi. Confier une tâche à l'IA seulement pour gagner du temps coûte souvent plus cher ensuite, en corrections et en reprises. Je juge le gain sur tout le cycle, depuis la demande jusqu'à l'exploitation, pas sur une tâche prise à part.

J'ai déjà vu ce film avec les premières applications HTML. Il fallait sortir vite, alors on sortait, sans analyse sérieuse, avec peu de tests et presque pas d'accompagnement des utilisateurs. Ensuite, on passait notre temps à courir derrière des demandes de modification qui touchaient tous les niveaux.

## Comment lire cette description de la méthode

J'écris pour trois sortes de lecteurs, et chaque chapitre dit en tête à qui il s'adresse d'abord.

- **Le développeur** trouvera dans les chapitres 1 et 2 ce qui change concrètement dans son travail : produire du code, tester, documenter, déléguer à des agents.
- **Le responsable d'équipe ou de produit** lira en priorité les chapitres 2, 3, 4, 7 et 8, sur les agents, la mutualisation des connaissances, l'ouverture aux autres métiers, l'évolution des équipes et l'introduction de l'IA dans une structure existante.
- **Le directeur** ira directement aux chapitres 5, 6, 8 et 9 : les risques qui naissent de ses décisions, la gouvernance, la conduite du changement dans une entreprise installée, et la manière de mesurer et de démarrer.

Si ces trois lecteurs trouvent pourtant tout dans une même description de la méthode, c'est volontaire. Chacun doit se sentir dans une même structure, savoir où il s'y situe et connaître la façon de travailler des autres. Le développeur gagne à comprendre les décisions de la direction, et le directeur à savoir ce que ces décisions changent dans le travail de ses équipes.

---

*La description complète de la méthode est téléchargeable sur la page [Versions de la description de la méthode](/versions/). Ses idées principales tiennent en [deux pages](/resume/).*
