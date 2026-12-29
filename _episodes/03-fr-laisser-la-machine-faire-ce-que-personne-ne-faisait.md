---
number: 3
ref: ep03
lang: fr
date: 2026-12-29
title: "Laisser la machine faire ce que personne ne faisait"
description: "Les agents IA enchaînent les actions au lieu de répondre à une question. Ce qu'ils apportent, ce qu'ils coûtent, et où placer l'humain dans la boucle."
source: "« Les agents IA », chapitre 2 de la description de la méthode (version 0.4)"
permalink: /episodes/03-laisser-la-machine-faire-ce-que-personne-ne-faisait/
---

<div class="aside" markdown="1">

**Avant de passer à 2027**

J'ai commencé à écrire cette méthode en public le 12 décembre. En trois semaines, sa description a connu quatre versions. Elle a gagné des notes de glossaire dans chaque chapitre, une annexe qui suit un cas de service en service, une version anglaise et un nouveau nom, AI True North.

En 2027, le feuilleton continue chaque mardi, chapitre après chapitre, jusqu'au chapitre 9 sur la mesure et le démarrage. Les prochaines versions ajouteront mes témoignages là où ils manquent encore, puis le glossaire complet.

Bonne année à toutes et à tous.

</div>

*Pour le responsable d'équipe et le développeur.*

Un assistant IA répond à une question. Un agent IA[^agent] enchaîne des actions : il lit le code, le modifie, lance les tests, vérifie le résultat et recommence si nécessaire. C'est ce qui a le plus changé en 2025 et 2026. Les agents IA sont sortis du stade expérimental, et les retours montrent qu'ils produisent de la valeur surtout quand un humain garde la main sur la validation.

## Laisser la machine faire ce que personne ne faisait

Chez Anthropic, une [enquête interne auprès de 132 ingénieurs](https://www.anthropic.com/research/how-ai-is-transforming-work-at-anthropic) indique que l'IA intervient dans environ 60 % de leur travail, contre 28 % un an plus tôt. Ce qui m'a frappé, c'est que 27 % du travail assisté n'aurait tout simplement pas été fait sans elle. Il s'agit d'outils internes, de nettoyage, d'exploration. Du travail rébarbatif, en somme, que l'on peut enfin confier à une machine.

Les mises à jour de dépendances, les migrations de version, le nettoyage du code mort[^mort] entrent dans cette catégorie. Ce sont des dettes[^dette] qu'on ne traitait jamais, faute de temps et d'envie. Un agent IA peut les traiter en continu, en tâche de fond.

Ces agents IA ne sont pas infaillibles. Une [étude de 11 048 pull requests ouvertes par des agents IA sur GitHub](https://arxiv.org/pdf/2605.22534)[^pr] montre qu'environ 61 à 63 % sont acceptées. Parmi les rejets, un tiers seulement vient d'un vrai échec de l'agent IA. Le reste relève du processus : doublons, demandes devenues obsolètes. L'organisation autour de l'agent IA compte donc autant que l'agent IA lui-même, et surtout sa mise à jour : chaque erreur d'un agent IA doit enrichir ses consignes et la documentation, pour qu'il apprenne de ses erreurs au lieu de les répéter.

## Un protocole qualité obligatoire, donc technique

Un protocole qualité qui repose sur une consigne n'est pas obligatoire. Il le devient quand il est inscrit dans les outils : des hooks[^hook] qui s'exécutent à chaque modification, une intégration continue[^ic] qui bloque l'acceptation d'une pull request, une revue automatique systématique.

Le modèle est celui de Meta vu au chapitre 1 (et dans l'[épisode 2](/episodes/02-le-travail-rebarbatif-va-a-la-machine/)). L'agent IA propose, des contrôles automatiques filtrent, l'humain tranche. Une [étude industrielle de la revue de code automatisée](https://arxiv.org/abs/2412.18531)[^revue] sur 4 335 pull requests montre que 73,8 % des commentaires de l'agent IA sont traités par les développeurs. Elle montre aussi le prix : le délai de fermeture des pull requests passe de 5 h 52 à 8 h 20 en moyenne, et des commentaires inutiles ou faux apparaissent. La qualité y gagne, la vitesse un peu moins, et le compromis me paraît bon.

## L'humain dans la boucle, à géométrie variable

À mon sens, les points de validation humaine ne doivent pas être fixés une fois pour toutes. Un assistant IA peut évaluer, pour chaque modification, s'il faut une validation humaine et à quel niveau, selon la qualité, le risque et l'impact sur les autres services.

Ce modèle existe déjà dans les outils. Fin novembre 2026, Anthropic a lancé en bêta [Claude Ship](https://thenewstack.io/anthropic-claude-ship-approvals/). Un agent IA revoit les pull requests, un autre corrige les tests en échec et les conflits[^conflit] sans pouvoir accepter de pull request, et un troisième décide si une pull request a encore besoin d'un relecteur humain. Cette décision suit une politique écrite par l'équipe dans le dépôt[^depot]. Une modification de documentation seule peut être approuvée par l'agent IA, alors qu'une modification de la facturation exige deux humains, dont un de l'équipe paiement. Pour aider l'humain à décider, l'agent IA peut lui fournir les anciens tests et les nouveaux, écrits à la suite de la modification, afin qu'il voie ce qui a changé dans ce qui est vérifié.

L'éditeur conseille de commencer en mode observation, avant de rendre la politique bloquante. Il prévient aussi que l'outil [« peut manquer des bugs ou des failles »](https://itpro.com/software-engineering/anthropics-new-claude-ship-service-hands-the-reins-to-agents-to-fix-and-review-code-changes-but-the-company-warns-it-may-miss-bugs-security-vulnerabilities-or-other-issues). Chez Anthropic, le nombre de pull requests acceptées a plus que doublé entre juin et septembre, et la part de pull requests annulées a baissé de plus de 40 %. Ce sont des chiffres de l'éditeur, à lire comme tels. Le doublement des pull requests acceptées peut aussi venir du plus grand nombre de commits[^commit] générés par l'IA, et ne mesure donc pas forcément plus de travail utile.

## Partir de la spécification, sans s'y enfermer

Le « spec-driven development »[^sdd] consiste à écrire ce qu'on veut avant de le faire générer. C'est le prolongement naturel des tests fabriqués depuis la documentation. Mais une spécification[^spec] n'est jamais immuable. Elle doit pouvoir être critiquée, évaluée, et d'autres solutions doivent pouvoir être étudiées.

L'humain ne doit pas rester bloqué sur ce qu'il pense être le mieux. Il discute avec l'IA pour définir son véritable objectif, et non l'interprétation de cet objectif qu'il a mise dans la spécification. L'IA est souvent la plus utile dans l'écart entre ce qu'on a écrit et ce qu'on voulait vraiment.

Dans le cas suivi en annexe A de la [description complète](/versions/), la spécification reprend les questions des commerciaux et les interdits du juridique, et l'agent IA signale ce qu'il n'a pas pu trancher.

## Une documentation qui se tient à jour toute seule

Un agent IA peut régénérer la documentation à chaque modification et la décliner selon le lecteur. Le cadre de référence est [Diátaxis](https://www.diataxis.fr/start-here/)[^diataxis], adopté notamment par Canonical. Il distingue quatre types de documentation pour quatre besoins : le tutoriel pour apprendre, le guide pratique pour accomplir, la référence pour vérifier, l'explication pour comprendre.

L'apport de l'IA est de décliner une même source, le code, les spécifications et l'historique, vers ces quatre types et vers plusieurs publics : développeur, support, client, direction. Il n'existe pas encore d'étude chiffrée solide sur ce point.

---

*L'idée n'est pas neuve. Bien avant l'IA générative, j'ai conçu chez LPA Consultants, pour l'Unédic, un générateur automatique de documentation. Grâce à des règles, il assemblait des blocs de texte rédigés par des humains pour fabriquer et maintenir automatiquement des documents destinés à des publics très différents : les demandeurs d'emploi, les liquidateurs, et enfin les rédacteurs et les directeurs.*

---

*Chez Lefebvre Dalloz, j'ai développé la génération de livres imprimés à la demande, à partir des écrits que les rédacteurs mettaient à jour en continu. J'y ai aussi travaillé sur des sites HTML qui assemblaient à la volée, et à la demande, des écrits découpés en sujets.*

---

Une même source pour plusieurs lecteurs : l'IA permet aujourd'hui de le faire sans que chaque bloc soit écrit à la main.

## Mettre l'IA dans les outils

Il reste un levier important : créer et mutualiser des serveurs MCP[^mcp] internes. Ce protocole donne aux agents IA un accès direct et partagé aux outils et aux données de l'entreprise. Les agents IA vont plus vite et consomment moins, parce qu'ils n'ont plus à reconstruire ce contexte à chaque fois.

Plus largement, l'IA doit être dans les outils, les tickets[^ticket], le CRM[^crm], l'ERP[^erp], et non à côté. Un résultat copié-collé d'un outil à l'autre accélère une tâche sans rationaliser le circuit. Chaque copier-coller fait par un humain signale un maillon qui n'est pas encore outillé.

---

*La description complète de la méthode est téléchargeable sur la page [Versions de la description de la méthode](/versions/). Ses idées principales tiennent en [deux pages](/resume/).*

[^agent]: Agent IA : programme d'IA qui enchaîne seul plusieurs actions (lire, modifier, vérifier, recommencer) pour atteindre un objectif, au lieu de répondre à une seule question.
[^mort]: Code mort : partie de code, de documentation ou de consignes d'un agent IA devenue inutile, mais restée en place, où elle gêne la compréhension.
[^dette]: Dette technique : ensemble des simplifications décidées pour livrer plus vite (moins de tests, conception provisoire, code dupliqué). Il faudra les reprendre plus tard, et le coût de cette reprise augmente avec le temps.
[^pr]: Pull request : proposition de modification soumise à une relecture, humaine ou automatique, avant d'être intégrée au logiciel.
[^hook]: Hook : petit programme déclenché automatiquement à chaque modification, par exemple pour lancer des contrôles.
[^ic]: Intégration continue : chaîne automatique qui, à chaque modification, assemble le logiciel et lance les tests. Elle peut refuser la modification si un test échoue.
[^revue]: Revue (de code) : relecture du code par un collègue, ou par un outil, avant de l'accepter.
[^conflit]: Conflit : deux modifications faites en parallèle qui touchent le même endroit et se contredisent. Il faut choisir l'une ou les combiner.
[^depot]: Dépôt : espace partagé où une équipe range son code, ses documents et les consignes de ses agents IA, avec l'historique de toutes leurs modifications.
[^commit]: Commit : enregistrement, comme un tout, d'un ensemble de modifications qui vont ensemble, accompagné d'un message qui les décrit.
[^sdd]: Spec-driven development : développement guidé par la spécification. On écrit d'abord ce qu'on veut, puis on le fait produire.
[^spec]: Spécification : description écrite de ce que le logiciel doit faire, établie avant de le réaliser.
[^diataxis]: Diátaxis : méthode d'organisation de la documentation technique. Canonical est l'éditeur du système d'exploitation Ubuntu.
[^mcp]: MCP (Model Context Protocol) : norme ouverte qui permet aux assistants IA de se brancher sur les outils et les données de l'entreprise. Un serveur MCP est un de ces branchements.
[^ticket]: Ticket : demande enregistrée dans un outil de suivi (support, incident, évolution), avec son historique et son état.
[^crm]: CRM : logiciel de gestion de la relation client (contacts, ventes, historique des échanges).
[^erp]: ERP : progiciel de gestion intégré, qui gère dans un même outil les commandes, les stocks, la facturation, la comptabilité, etc.
