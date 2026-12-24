L'issue parle de « agentic doc solution » sous le titre « Agentic SOC » : j'ai traité le SOC agentique.

## Avertissement de lecture

Impossible de désigner la solution « la plus avancée » : je n'ai trouvé aucune comparaison indépendante. Les chiffres disponibles viennent des éditeurs ou d'une étude de laboratoire.

## Ce que les éditeurs annoncent

**Google Security Operations** (billet de juin 2026). L'agent de tri et d'investigation est annoncé disponible. Google dit qu'il a traité plus de 5 millions d'alertes et ramène une analyse type de 30 minutes à 60 secondes, sans exposer la méthode. Les agents de chasse et d'ingénierie de détection, et l'automatisation agentique, étaient en préversion. Socle cité : Gemini. L'analyste garde la main sur les actions à fort impact.

**Microsoft Defender** (documentation mise à jour en août 2026). Des agents Security Copilot : tri d'alertes (en préversion, sauf pour la messagerie, disponible), veille sur la menace, aide à la chasse en KQL, analyste, détection dynamique. Ils s'appuient sur Defender XDR et, pour l'agent analyste, sur Sentinel. La page ne nomme ni modèle ni MCP et ne donne aucun chiffre. Microsoft propose par ailleurs un serveur MCP pour Sentinel.

**CrowdStrike** (septembre 2026). Plateforme Falcon et Charlotte AI. Les investigations à plusieurs agents coordonnés étaient en pré-bêta, l'espace SOAR agentique en préversion publique. Il est possible d'apporter son propre modèle (OpenAI, Anthropic), et un serveur MCP ouvre les outils Falcon à des agents tiers. Chaque équipe fixe ce qui est automatique ou soumis à approbation. En 2025, l'éditeur annonçait plus de 98 % d'accord avec ses propres experts sur le tri.

**Palo Alto Cortex** (mars et novembre 2026). Un agent d'investigation résume les dossiers, écrit des requêtes XQL et peut isoler un poste ou désactiver un compte à la demande de l'analyste. Plusieurs agents peuvent ensuite travailler sur un dossier, les actions sensibles attendant une validation.

**Elastic** (septembre 2026). Attack Discovery, Agent Builder et Workflows, avec le choix du modèle, y compris local. Les actions comme l'isolement d'un hôte peuvent s'exécuter au-delà d'un seuil de confiance défini.

## Sur quoi tout cela repose

Le schéma est presque toujours le même :

1. Une couche de données (SIEM, XDR, lac de données) qui sert de preuve.
2. Un grand modèle de langage.
3. Des outils, de plus en plus souvent exposés par MCP.
4. Des playbooks déterministes pour les actions.
5. Un contrôle humain sur ce qui engage.

Google publie une architecture de référence qui l'illustre : un agent coordinateur répartit le travail entre un agent « analyste de niveau 1 » et un agent « renseignement sur la menace », avec des serveurs MCP, des runbooks consultés par recherche documentaire et une limite au nombre d'itérations.

## Ce que dit la recherche

Une prépublication d'octobre 2026 (Virginia Tech, Google, NCSU) propose Aida : un agent formule une hypothèse, un second la contredit, un troisième tranche, et seul un composant sans IA interroge le SIEM. Sur 1 247 alertes rejouées, les auteurs rapportent un F1 de 0,958, contre 0,371 à 0,744 pour les approches comparées, qui manquaient au moins 40 % des alertes liées à l'attaque. Ce sont des données de laboratoire, et l'apport de l'agent contradicteur n'y est pas statistiquement établi.

## Avant d'acheter ou de construire

- Mesurez sur vos propres alertes, en particulier les vrais positifs classés bénins.
- Séparez les droits de lecture et d'action.
- Traitez journaux, courriels et tickets comme des entrées contrôlées par l'attaquant.
- Exigez une trace de chaque requête et de chaque preuve.

Sources : blogs Google Cloud, CrowdStrike, Palo Alto Networks et Elastic, documentation Microsoft et Google Cloud, arXiv 2610.10608.
