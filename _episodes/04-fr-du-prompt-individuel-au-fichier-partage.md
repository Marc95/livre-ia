---
number: 4
ref: ep04
lang: fr
date: 2027-01-05
title: "Du prompt individuel au fichier partagé"
description: "L'IA devient un outil d'entreprise quand les consignes, les règles et la mémoire du projet sont partagées et entretenues comme le code. À condition de ne pas casser la transmission entre personnes."
source: "« Mutualiser les connaissances », chapitre 3 de la description de la méthode (version 0.5)"
question: "Chez vous, qui tient à jour les consignes de vos assistants IA ?"
permalink: /episodes/04-du-prompt-individuel-au-fichier-partage/
---

*Pour le responsable d'équipe et le directeur.*

Tant que chaque développeur garde pour lui ses consignes, ses astuces et ses prompts[^prompt], l'IA reste un outil personnel. Elle devient un outil d'entreprise quand ce savoir-faire est partagé, versionné[^versionne] et entretenu comme le code. C'est le consensus qui s'est formé en 2025 et 2026.

## Du prompt individuel au fichier partagé

Le cabinet Thoughtworks classe au plus haut niveau de son Radar, « Adopt »[^radar], les [instructions partagées et curées pour les équipes](https://www.thoughtworks.com/radar/techniques/curated-shared-instructions-for-software-teams)[^curees]. Le prompt individuel y est qualifié d'anti-pattern[^antipattern] pour les équipes matures. Les exemples cités sont des fichiers AGENTS.md ou CLAUDE.md[^agentsmd] placés dans le dépôt[^depot], des commandes partagées, des bibliothèques[^biblio] de prompts pour les tâches non techniques.

Le format AGENTS.md est devenu un standard ouvert. Il a été confié en décembre 2025 à l'[Agentic AI Foundation de la Linux Foundation](https://linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-agentic-ai-foundation), avec le protocole MCP[^mcp], et il est utilisé par plus de 60 000 projets open source.

Ces fichiers sont la forme la plus simple de documentation écrite pour l'IA. Ils disent à l'assistant IA comment l'équipe travaille, ce qu'elle s'interdit et pourquoi. Chaque nouvel assistant IA, comme chaque nouvel arrivant, démarre ainsi avec le savoir de l'équipe et non de zéro.

## Une mémoire de projet commune aux humains et aux machines

Au-delà des règles, un projet accumule des décisions, du contexte et des pièges connus. Pourquoi tel choix d'architecture[^archi], quelle tentative a échoué, quel module ne faut-il pas toucher sans prévenir l'équipe d'exploitation. Cette mémoire doit être accessible à l'humain comme à l'IA. Si elle ne vit que dans la tête des anciens, l'assistant IA proposera tôt ou tard ce qui a déjà été essayé et abandonné. Surtout, il ne saura pas remettre en cause une décision passée que les faits sont venus contredire.

## Des règles qui ont un propriétaire

Les règles de développement, les conventions, l'architecture de référence, les documentations diverses et le journal des modifications (change log) forment un corpus vivant. Les notes de version peuvent être générées à partir des commits[^commit] et des pull requests[^pr]. Cela suppose des messages de commit et des pull requests propres, ce qui fait de la génération automatique un levier de discipline autant qu'un gain de temps.

Mais un corpus partagé sans propriétaire se dégrade vite. Les règles se contredisent, les consignes obsolètes restent en place, et l'IA applique scrupuleusement des règles que plus personne ne défend. Il faut donc nommer un propriétaire et prévoir une revue régulière, comme pour n'importe quel actif de l'entreprise.

Cette revue peut être confiée en partie à un agent IA dont c'est le seul travail. L'IA s'accommode des contradictions entre documents sans les signaler : cet agent IA les repère, comme les relecteurs d'une maison d'édition, et c'est le propriétaire de la règle qui tranche.

## Ne pas casser la transmission entre personnes

La mutualisation a un revers. L'[enquête d'Anthropic](https://www.anthropic.com/research/how-ai-is-transforming-work-at-anthropic) rapporte que des ingénieurs seniors voient moins les juniors venir leur poser des questions, parce que l'IA répond à leur place. Le savoir circule alors entre les personnes et la machine, mais plus entre les personnes.

La mutualisation doit donc aussi protéger ces échanges. Elle organise ce que l'IA sait de l'entreprise, et elle préserve les moments où un senior explique à un junior pourquoi les choses sont comme elles sont. Le chapitre 7 revient sur ce point, qui touche directement à la formation.

---

*La description complète de la méthode est téléchargeable sur la page [Versions de la description de la méthode](/versions/). Ses idées principales tiennent en [deux pages](/resume/).*

[^prompt]: Prompt : consigne, question ou instruction donnée à une IA.
[^versionne]: Versionné : conservé avec l'historique de toutes ses modifications, pour pouvoir revenir à un état antérieur.
[^radar]: Radar Thoughtworks : publication régulière du cabinet Thoughtworks qui classe les techniques et les outils, de « Adopt » (à adopter) à « Hold » (à éviter).
[^curees]: Curées : choisies, triées et entretenues avec soin.
[^antipattern]: Anti-pattern : pratique répandue mais reconnue comme mauvaise.
[^agentsmd]: AGENTS.md, CLAUDE.md : fichiers texte placés avec le code, où l'équipe écrit les consignes que les assistants IA doivent suivre.
[^depot]: Dépôt : espace partagé où une équipe range son code, ses documents et les consignes de ses agents IA, avec l'historique de toutes leurs modifications.
[^biblio]: Bibliothèque, paquet : composant logiciel tout fait, publié en ligne, que les développeurs intègrent à leur code au lieu de le réécrire.
[^mcp]: MCP (Model Context Protocol) : norme ouverte qui permet aux assistants IA de se brancher sur les outils et les données de l'entreprise. Un serveur MCP est un de ces branchements.
[^archi]: Architecture : organisation d'ensemble d'un logiciel, ses grandes parties et la façon dont elles communiquent.
[^commit]: Commit : enregistrement, comme un tout, d'un ensemble de modifications qui vont ensemble, accompagné d'un message qui les décrit.
[^pr]: Pull request : proposition de modification soumise à une relecture, humaine ou automatique, avant d'être intégrée au logiciel.
