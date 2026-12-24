## Pourquoi un SOC doit s'y intéresser

Une plateforme d'automatisation réunit au même endroit des identifiants vers la messagerie, le CRM, le cloud et les bases de données, du code écrit par les utilisateurs et des points d'entrée web. C'est à la fois un outil utile au SOC et une cible de grande valeur.

## Les grandes familles

**Automatisation visuelle (n8n).** On relie des blocs sur un canevas. Rapide à prendre en main, riche en connecteurs, mais la logique se relit et se teste moins bien que du code.

**Flux décrits comme des données (Windmill).** Un flux est un document JSON au format OpenFlow : une suite d'étapes (scripts, boucles, branches, attente d'approbation). Chaque étape est un travail confié à un exécutant, et les branches parallèles peuvent tourner sur des machines différentes.

**Orchestrateurs de données (Airflow).** On écrit en Python un graphe orienté sans cycle de tâches. Un planificateur, un processeur de graphes, un serveur d'API et une base de métadonnées se partagent le travail. Adapté aux traitements planifiés, moins aux réactions à un événement isolé.

**Exécution durable (Temporal).** Le développeur écrit du code ordinaire. Le service enregistre chaque étape dans un historique et le rejoue après une panne pour reprendre au bon endroit. Très robuste, mais c'est un outil de développeur, sans vocation à remplacer un éditeur visuel.

## n8n côté usage

Un flux commence par un déclencheur (appel web, minuterie) puis enchaîne des nœuds. Entre eux circule toujours un tableau d'éléments. Chaque élément porte ses données sous la clé json et, si besoin, des fichiers sous la clé binary. La plupart des nœuds traitent les éléments un par un, et des expressions comme {{ $json.fruit }} vont chercher un champ de l'élément courant. Le nœud Code permet d'écrire du JavaScript ou du Python, en une fois pour tous les éléments ou élément par élément. Il n'accède directement ni au disque ni au réseau : des nœuds dédiés s'en chargent.

n8n propose aussi des serveurs MCP personnalisés, qui exposent des flux et des agents comme outils à un assistant IA. La documentation les présente comme une préversion, à partir de la version 3.6.0.

## n8n à l'intérieur

Par défaut, les données vont dans un fichier SQLite et un seul processus fait tout. Pour monter en charge, le mode file d'attente sépare les rôles. Le processus principal reçoit les appels et les minuteries, crée l'exécution sans la lancer et dépose son identifiant dans Redis. Un worker la prend, lit le flux en base, l'exécute, écrit le résultat en base puis prévient par Redis. Chaque worker traite dix exécutions en parallèle par défaut. Des processus spécialisés peuvent absorber les webhooks. PostgreSQL est recommandé en production, et SQLite n'est pas pris en charge en file d'attente.

Les identifiants sont chiffrés en base avec une clé générée au premier lancement, ou fournie par N8N_ENCRYPTION_KEY. Elle doit être identique sur tous les processus. Si elle est perdue, les identifiants sont à ressaisir.

Le code du nœud Code passe par des exécuteurs séparés, les task runners. La documentation les décrit comme la seule couche d'isolement entre ce code et n8n. En mode interne, l'exécuteur est un processus enfant avec les mêmes droits : ce mode est jugé non sûr et sera retiré. En mode externe, il tourne dans un conteneur à part.

## Failles à connaître

Trois avis de 2026, tous exploitables par un compte autorisé à créer ou modifier des flux :

- CVE-2026-25049 (février) : évasion de l'évaluation des expressions, avec des preuves de concept publiques. Les versions corrigées citées par la presse se contredisent : vérifiez l'avis de l'éditeur.
- CVE-2026-27495 (février, CVSS 9,4) : évasion du task runner JavaScript. Corrigée en 1.123.22, 2.9.3 et 2.10.1.
- CVE-2026-33660 (mars, CVSS 9,4) : lecture de fichiers et exécution de code via le nœud Merge en mode SQL. Corrigée en 1.123.27, 2.13.3 et 2.14.1.

Cette liste n'est pas exhaustive. Le droit de modifier un flux doit être traité comme un droit d'exécuter du code.

## À vérifier chez soi

1. Version à jour, et interface jamais exposée directement à Internet.
2. Task runners externes, durcis (utilisateur sans privilège, système de fichiers en lecture seule).
3. Nœuds sensibles bloqués (Execute Command, SSH, lecture et écriture de fichiers).
4. Protection SSRF activée : elle existe depuis la 2.12.0 mais est désactivée par défaut. Elle complète le filtrage réseau sans le remplacer.
5. Authentification sur les webhooks, API publique coupée si elle ne sert pas.

Non couvert ici : le détail du nœud AI Agent et les conditions de licence, que je n'ai pas pu vérifier.

Sources : documentation n8n, avis de sécurité GitHub, BleepingComputer, documentations Temporal, Airflow et Windmill.
