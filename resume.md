---
layout: page
title: "La méthode en deux pages"
lang: fr
ref: resume
permalink: /resume/
---

# AI True North : outiller toute l'entreprise, de la production aux dirigeants

*La méthode en deux pages · Marc Messéant · décembre 2026*

Ce résumé reprend les idées principales de la méthode. La version complète, avec les études citées, les exemples et les témoignages, se télécharge en PDF sur la page [Versions de la description de la méthode](/versions/). Elle paraît aussi chapitre par chapitre dans les [épisodes de la semaine](/episodes/).

## Le point de départ

En 2025, d'après le rapport DORA de Google, neuf professionnels du logiciel sur dix se servaient de l'IA, deux heures par jour en moyenne. La question porte désormais sur ce qu'on lui confie, et sur ce que cela change du développeur jusqu'à la direction.

Le gain réel reste difficile à mesurer. En 2025, METR a observé des développeurs expérimentés qui allaient 19 % moins vite avec l'IA tout en se croyant 20 % plus rapides ; la mise à jour de 2026 trouve un gain de 4 à 18 %. Et seul un quart des utilisateurs fait vraiment confiance à ce que l'IA lui rend.

## Ma thèse : l'IA travaille pour l'IA

Dans une organisation qui a vraiment intégré l'IA, les équipes apportent les idées et la direction fixe le cap, pendant que le travail de production et de vérification passe de machine en machine. J'écris la documentation d'abord pour les assistants IA que les autres salariés interrogeront, et les tests partent d'une spécification lisible par une IA.

Dans une telle chaîne, un seul maillon resté sans IA suffit à tout engorger. Placé en aval, il reçoit plus de code, de versions et de documents qu'il ne peut en relire. Placé en amont, il produit une matière qu'aucune IA ne sait reprendre. La personne n'y est pour rien : c'est son outillage qui manque. L'IA doit donc arriver à tous les maillons, et pas seulement chez les développeurs.

Le titre, AI True North, vient de la voile. Le Nord vrai, le nord géographique, n'est pas le nord magnétique qu'indique le compas : le navigateur corrige l'écart pour savoir où il se trouve vraiment. En mer, la route la plus courte n'est pas toujours la meilleure ; selon le vent et les courants, on tire des bords. Ici, l'IA joue le rôle du Nord vrai : chacun se situe par rapport à elle, sans que tout le monde aille vers elle. Le dirigeant tient le rôle du skipper : c'est lui qui choisit la route, et la plus directe, tout confier à l'IA au plus vite, n'est pas forcément celle qui mène le mieux au but. La production, elle, est le barreur : elle tient la barre au quotidien et garde le cap que le skipper a fixé.

Le sous-titre, « de la production aux dirigeants », indique aussi une progression. La production est aujourd'hui la plus facile à outiller : elle travaille sur du concret, qu'on mesure, et l'IA s'y branche sur des outils déjà nombreux. Les dirigeants manipulent des informations dispersées, des arbitrages et des décisions rarement écrites ; avant de les outiller, il faut rendre explicite ce qui ne l'est pas. Je commence donc là où l'IA a déjà prise, et je remonte vers ceux qui fixent le cap.

J'y ajoute un garde-fou. Aller plus vite n'est pas un but en soi : je juge le gain sur tout le cycle, de la demande jusqu'à l'exploitation.

## Ce que dit chaque chapitre

**1. Améliorer le travail de chacun.** L'IA excelle sur le code standard et progresse sur le code expert. Sa vraie limite est le code disparate, aux liaisons tentaculaires, dont on ne sait pas donner le contour. Les tests sont l'usage le plus rentable : chez un client, des tests d'API générés entité par entité ont révélé des failles de contrôle de rôle que personne n'aurait trouvées à la main. Encore faut-il les fabriquer à partir de la documentation, car un test tiré du code fige ses bugs. Cette documentation s'écrit pour l'IA et contient aussi les améliorations prévues, les risques et les interdits.

**2. Les agents IA.** Ils prennent en charge le travail que personne ne faisait : mises à jour de dépendances, migrations, nettoyage. Un protocole qualité ne devient obligatoire qu'une fois inscrit dans les outils. Le niveau de validation humaine peut varier selon le risque de chaque modification, et un assistant IA peut proposer ce niveau. La documentation se régénère à chaque modification et se décline selon le lecteur. Chaque copier-coller fait par un humain signale un maillon pas encore outillé.

**3. Mutualiser les connaissances.** Les consignes partagées dans le dépôt (AGENTS.md, CLAUDE.md) et une mémoire de projet commune aux humains et aux machines font de l'IA un outil d'entreprise. Ce corpus a besoin d'un propriétaire, faute de quoi il se contredit. L'IA s'accommode des contradictions entre documents sans les signaler : un agent IA dédié contrôle donc la documentation, et le propriétaire de la règle tranche. Il faut aussi protéger la transmission entre seniors et juniors, que l'IA tend à court-circuiter.

**4. Sortir du développement.** Le commerce, le marketing, le support et la direction travaillent à partir de ce que fait le produit. Une documentation juste devient leur matière première : pour mesurer l'impact d'une demande métier, chiffrer avec un second avis, répondre aux appels d'offres ou répondre aux clients sans déranger un développeur. Les documents que les commerciaux et le marketing écrivent pour des humains en sont tirés : seule la documentation pour l'IA est tenue à jour.

**5. Les risques nés des décisions.** Pour chaque risque, je cherche la décision qui l'aggrave et celle qui le réduit. Juger un correctif à la vitesse de la tâche peut déclencher une cascade de versions mineures. Mesurer le volume de code fait grossir la dette (+81 % de blocs dupliqués selon GitClear). Le code généré n'est pas sûr par défaut, et mesurer les personnes au volume produit érode leur savoir-faire. Les standards ouverts limitent la dépendance à un fournisseur.

**6. Gouvernance et cadre légal.** La direction décide une fois pour toutes ce qui peut partir chez un fournisseur. Une politique d'usage d'une page suffit, et les assistants IA peuvent la lire eux aussi. Tout agent IA laisse une trace, dit comment revenir en arrière, reste dans un périmètre et un budget, et peut être arrêté à tout moment.

**7. Les équipes et les métiers.** Le développeur se déplace vers la spécification et la revue. Les juniors qui demandent des explications à l'IA, plutôt que des réponses, gardent leur niveau : c'est ce qu'il faut leur apprendre. L'adoption suppose un droit à l'erreur explicite.

**8. Introduire l'IA dans une structure existante.** Une entreprise installée avance moins vite qu'une start-up parce qu'il faut convaincre. Je commence par les corvées, je m'appuie sur des volontaires et je confie aux experts maison l'écriture des règles pour l'IA. Comme les tableurs autrefois, l'IA fait de chacun un développeur, sans versions ni tests. Interdire serait une erreur ; mieux vaut fournir le cadre qui manque.

**9. Mesurer et démarrer.** Je mesure de bout en bout, de la demande à la mise en production, incidents compris. La feuille de route va de l'usage individuel encadré aux agents IA de qualité, puis à l'ouverture aux métiers. Un business case honnête parle de capacité et de délai, jamais de postes économisés.

**10. Le problème des sources.** Une IA cite ses sources avec assurance, mais n'en a souvent lu que des extraits. Dans un rapport sur l'élevage du saumon, elle citait 36 sources pour une seule page ouverte, et trois erreurs sont apparues à l'ouverture des originaux. Plusieurs articles peuvent n'avoir qu'une seule origine, et ce qui est gratuit est souvent publié pour convaincre. Au SAV, dix tickets qui recopient la même réponse ne font qu'une source. L'assistant IA doit donc peser ses sources, remonter à leur origine et dire ce qu'il a lu.

**Annexe A. De l'idée au code.** Un cas imaginaire suit une idée de service en service, chez un éditeur de logiciel pour poseurs de vérandas : direction produits, comité, juridique, marketing, commercial, développement, support. Chaque service reçoit les documents écrits par l'IA des autres et écrit à son tour pour l'IA du suivant. Les humains apportent l'idée, décident et valident ; règles et interdits numérotés suivent le projet jusqu'aux tests et aux réponses du support.

**Annexe B. Le choix des sources.** Le bilan qu'une IA a fait des sources de son propre [rapport sur l'élevage du saumon](/rapports/elevage-saumon/).

## Pour aller plus loin

La description complète de la méthode développe chacun de ces points avec les chiffres des études publiques et mes expériences, des systèmes experts des années 1990 aux agents IA d'aujourd'hui. Elle existe en français et en anglais. [Télécharger la dernière version de la description de la méthode](/versions/) · [À propos de l'auteur](/cv/)
