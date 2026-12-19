---
number: 2
ref: ep02
lang: fr
date: 2026-12-22
title: "Le travail rébarbatif va à la machine"
description: "Écrire du code, le tester, le documenter : où le gain de l'IA est réel, où il ne l'est pas, et pourquoi la documentation doit s'écrire d'abord pour l'IA."
source: "« Améliorer le travail de chacun », chapitre 1 de la description de la méthode (version 0.3)"
permalink: /episodes/02-le-travail-rebarbatif-va-a-la-machine/
---

*Pour le développeur et le responsable d'équipe.*

Le premier usage de l'IA, et de loin le plus répandu, consiste à aider chacun dans ce qu'il fait déjà : écrire du code, le tester, le documenter. C'est aussi là que l'écart entre gain ressenti et gain réel est le plus grand. Je voudrais montrer ici où le gain est réel et où il ne l'est pas.

## Produire du code

L'IA excelle sur le code standard : conversions de formats, code « de plomberie » entre deux systèmes, écrans de saisie, prototypes (premières versions d'essai). Une [expérience de terrain menée par Microsoft et Accenture](https://www.microsoft.com/en-us/research/?p=1148213) auprès de 4 867 développeurs mesure 26 % de tâches terminées en plus avec un assistant IA, avec des gains plus forts chez les profils juniors.

On entend souvent que la limite de l'IA serait le code difficile, le code « expert ». Ce n'est pas mon constat. Le code expert est de mieux en mieux traité, modèle après modèle. La vraie limite est ailleurs : le code disparate, aux liaisons nombreuses et tentaculaires, dont il est impossible de donner le contour à l'IA. Quand on ne sait pas dire à l'assistant IA où commence et où finit ce qu'il doit comprendre, il travaille sur une vision partielle, et ses propositions sont justes localement mais fausses globalement.

C'est sans doute ce qui explique le résultat de METR cité dans le [premier épisode](/episodes/01-l-ia-travaille-pour-l-ia/). Des développeurs expérimentés, sur un code qu'ils connaissent intimement, tiennent en tête un contexte que l'IA n'a pas. Ils passent alors plus de temps à corriger l'assistant IA qu'il ne leur en fait gagner.

---

*Chez un client, un éditeur qui produit des documents de référence et des analyses, la chaîne de production s'est construite par couches au fil des années. Elle mêle plusieurs langages, dont certains ont été créés pour l'occasion et ne sont connus que de la maison. Les traitements s'enchaînent par des batchs[^batch] lancés à la main, après des phases de validation et de relecture plus ou moins longues. Un même texte peut servir à plusieurs analyses, publiées à des rythmes différents. L'ensemble fonctionne, mais sa documentation se résume à une suite de fiches techniques plus ou moins à jour, qui se répètent par endroits et laissent ailleurs des trous fonctionnels.*

*Une première tentative a voulu créer une documentation unique, puis remplacer ce code par une architecture de développement moderne. Elle a échoué pour deux raisons : l'équipe maîtrisait mal les outils d'IA, et elle a voulu tout confier à l'IA. Or la connaissance de cette chaîne est répartie entre plusieurs personnes, dont certaines ont quitté l'entreprise. Celles qui restent suffisent pour la maintenir au jour le jour, mais plus personne n'a la vision de la chaîne dans son ensemble, et c'est justement ce contour qu'il aurait fallu donner à l'assistant IA. Le projet a été abandonné, et une autre stratégie de reconstruction a été mise en place.*

---

Inversement, l'IA est précieuse pour comprendre un code qu'on ne connaît pas. Reprendre un module ancien, intégrer un nouvel arrivant, explorer une partie de l'application que personne n'a ouverte depuis des années : l'assistant IA lit, résume, trace les appels[^appels], et rend abordable ce qui ne l'était pas. Il sert aussi de premier relecteur, avant la revue humaine[^revue], en signalant les oublis évidents pour que le relecteur humain se concentre sur le fond.

Enfin, l'IA rend accessibles des travaux de modernisation que l'on repoussait indéfiniment : mutualiser du code dupliqué, mettre à jour des versions et des dépendances, adapter un code à un autre environnement. Nous verrons au chapitre 5 que les reporter devient d'ailleurs une décision risquée.

## Tester : le travail rébarbatif va à la machine

Les tests sont, à mon avis, l'usage le plus rentable : un travail systématique que personne n'aime faire, où l'IA ne prend la place de personne et où le jugement reste humain.

---

*Chez un client, nous avons généré des jeux de tests d'API[^api] entité par entité[^entite]. Ce travail a fait apparaître des failles de contrôle de rôle[^role]. Personne ne les aurait trouvées à la main, tout simplement parce que personne n'aurait écrit à la main ces centaines de tests répétitifs. Environ 700 tests ont été ainsi générés. Une cinquantaine ont montré que le code ne couvrait pas l'ensemble des cas possibles, ce qui entraînait soit des risques de bugs, soit des failles de sécurité.*

---

La condition est de filtrer. Meta a industrialisé la génération de tests unitaires[^unitaire] avec [TestGen-LLM](https://arxiv.org/abs/2402.09171) : 75 % des tests générés compilent[^compiler], 57 % passent de façon stable, 25 % augmentent la couverture[^couverture]. Seuls ceux qui franchissent ces trois étapes sont proposés à un ingénieur, et 73 % de ces propositions ont été acceptées en production. Le filtre automatique fait la valeur du dispositif, bien plus que le générateur lui-même.

Une fois ce filtre en place, le nombre de tests cesse d'être une limite. Chaque modification peut en générer de nouveaux, qui assurent la non-régression et font parfois découvrir d'autres erreurs. Le rapport DORA note justement que garantir le bon fonctionnement avant la mise en production[^production] reste le point faible des équipes. Raison de plus pour mettre l'IA au service des tests, et pas seulement de la production de code.

---

*Un autre exemple concerne des traitements déclenchés par des triggers[^trigger] dans une base de données. Aidé par l'IA, le développeur écrit ces triggers en s'appuyant sur les index[^index], pour ne pas bloquer la lecture des données. Il pense ainsi éviter tout effet de bord[^effet] sur le reste du code. Les tests unitaires sont créés, tout se passe bien, et la mise en production ne provoque aucun retour négatif.*

*Quelques mois plus tard, un travail d'ensemble sur les performances accélère nettement le code. On lance alors des tests à grande échelle, avec beaucoup de données, pour vérifier les résultats. Les traitements des triggers, eux, ne vont pas plus vite, ils ralentissent même. En cherchant, on découvre que, le système tournant sur plusieurs processeurs, les triggers s'exécutent en parallèle sur des modifications qu'ils n'ont pas encore eu le temps de traiter, et l'ensemble finit par se désynchroniser.*

*Ces tests n'avaient pas été faits à la création des triggers, pour deux raisons. L'IA ne les avait pas proposés, parce que la chaîne de production ne fait pas tourner des tests de plusieurs heures sur de gros volumes de données. Et le développeur n'imaginait pas un tel volume dans le périmètre : simuler les modifications de plusieurs centaines d'utilisateurs, ce qui n'arrive pas dans la vraie vie, ne lui semblait pas réaliste et aurait demandé un long travail répétitif. Sans l'IA et sans ce travail d'optimisation, cette dette technique[^dette] serait passée inaperçue. On a donc revu la synchronisation des triggers pour s'en débarrasser.*

---

## Tester à partir de ce qui est attendu

Un piège guette pourtant ces tests générés. Un test fabriqué à partir du code vérifie ce que le code fait déjà, y compris ses bugs. Il fige le comportement actuel au lieu de vérifier le comportement attendu.

La réponse consiste à tester à partir de la documentation plutôt que du code. Un assistant IA rédige une documentation fonctionnelle, puis technique, qu'un humain spécialiste de la documentation technique peut relire, et on fait fabriquer les tests à partir d'elle. C'est une forme particulière de cycle en V[^cycle] ou en W, avec des courts-circuits : la machine relie directement la spécification[^spec] au test. Mark Ridley décrivait déjà en 2023 ce « test driven solution design »[^tdsd], où les tests écrits à la conception documentent aussi l'application.

---

*L'idée n'est pas neuve pour moi. En 2000, je travaillais sur un mécanisme de génération de tests à partir d'une maquette[^maquette] de programme exprimée sous forme de règles d'IA. Cette maquette pouvait être jouée, exécutée, testée. Elle était ensuite transformée en spécifications techniques pour les développeurs et en tests, avec génération de données dans une base. Chaque test indiquait de manière unique quelle partie il testait, et les dépendances entre tests étaient exprimées. Le fonctionnement n'avait rien à voir avec l'IA actuelle, mais l'intention était la même : partir de ce qui est voulu, pas de ce qui existe.*

---

## Documenter : écrire d'abord pour l'IA

Documenter l'existant, résumer des modules, décrire des API : c'est l'usage le moins contesté de l'IA. Sa limite est connue, c'est la fraîcheur. Une documentation générée une fois se périme comme une documentation écrite à la main, ce qui conduit naturellement aux agents IA[^agent] rédacteurs du chapitre 2.

Pour qui écrit-on ? Je pense qu'il faut écrire d'abord pour l'IA. Ses vrais lecteurs seront les assistants IA qu'utiliseront les autres salariés, au support, au commerce, au marketing, à la direction. Ce ne seront pas des humains qui la liront de la première à la dernière page. Elle doit donc être complète, structurée, explicite sur les règles métier[^metier] et les cas limites[^limites], plutôt qu'agréable à lire.

Cette documentation ne doit pas décrire seulement le fonctionnement. Elle doit aussi contenir les améliorations envisagées, les risques connus, qu'il s'agisse de dette technique ou d'exploitation, et les interdits. Un assistant IA qui lit une telle documentation peut mesurer l'ensemble. Il peut alors expliquer à un humain pourquoi il s'oppose à une demande, ou pourquoi il propose une idée à laquelle personne n'avait pensé.

C'est le premier cas concret du principe annoncé dans le premier épisode : l'IA travaille pour l'IA. Une documentation qu'un assistant IA ne peut pas exploiter est un maillon laissé sans IA, et ce maillon deviendra le goulot du support, du commerce ou de la direction.

L'annexe A de la [description complète de la méthode](/versions/) montre à quoi ressemblent ces documents écrits pour l'IA, de la note d'opportunité jusqu'à la spécification, avec leurs sources, leurs interdits et leurs numéros.

---

*La description complète de la méthode est téléchargeable sur la page [Versions de la description de la méthode](/versions/). Ses idées principales tiennent en [deux pages](/resume/).*

[^batch]: Batch : traitement automatique qui s'exécute d'un bloc sur un ensemble de données, lancé à heure fixe ou à la main.
[^appels]: Tracer les appels : suivre quelle partie du programme en appelle une autre, pour comprendre comment il s'enchaîne.
[^revue]: Revue (de code) : relecture du code par un collègue, ou par un outil, avant de l'accepter.
[^api]: Tests d'API : tests qui interrogent directement les points d'entrée d'un logiciel (son API, la porte par laquelle d'autres programmes l'utilisent), sans passer par les écrans.
[^entite]: Entité : type de donnée que gère le logiciel, par exemple un client, une commande ou une facture.
[^role]: Contrôle de rôle : vérification que chaque utilisateur n'accède qu'à ce que son rôle autorise.
[^unitaire]: Test unitaire : test qui vérifie une petite partie du code, isolée du reste.
[^compiler]: Compiler : traduire le code écrit par le développeur en programme exécutable. Un code qui compile n'a pas d'erreur de forme, ce qui ne veut pas dire qu'il fait ce qu'on attend.
[^couverture]: Couverture (de tests) : part du code vérifiée par au moins un test.
[^production]: Mise en production : moment où une nouvelle version est mise en service pour les utilisateurs réels.
[^trigger]: Trigger (déclencheur) : petit programme qu'une base de données lance d'elle-même quand une donnée est ajoutée, modifiée ou supprimée.
[^index]: Index : structure qui permet à une base de données de retrouver vite une information, comme l'index d'un livre.
[^effet]: Effet de bord : conséquence imprévue d'une modification sur une autre partie du système.
[^dette]: Dette technique : ensemble des simplifications décidées pour livrer plus vite (moins de tests, conception provisoire, code dupliqué). Il faudra les reprendre plus tard, et le coût de cette reprise augmente avec le temps.
[^cycle]: Cycle en V : méthode classique de projet où chaque étape de conception (besoin, spécification, conception détaillée) a, en face, sa propre étape de vérification. Le cycle en W ajoute à chaque étape de conception la préparation de ses tests.
[^spec]: Spécification : description écrite de ce que le logiciel doit faire, établie avant de le réaliser.
[^tdsd]: Test driven solution design : conception de la solution guidée par les tests, écrits dès la conception.
[^maquette]: Maquette : première version simplifiée d'un système, qui ne fait pas tout mais qu'on peut déjà faire fonctionner, pour vérifier qu'on va dans la bonne direction et en discuter avec les futurs utilisateurs.
[^agent]: Agent IA : programme d'IA qui enchaîne seul plusieurs actions (lire, modifier, vérifier, recommencer) pour atteindre un objectif, au lieu de répondre à une seule question.
[^metier]: Règles métier : règles propres à l'activité de l'entreprise (calcul d'un tarif, conditions d'un droit, etc.).
[^limites]: Cas limites : situations rares ou extrêmes, que l'on oublie facilement et où les erreurs se cachent.
