Un attaquant sans aucun compte peut écrire dans vos journaux : il lui suffit de rater une connexion. Si un agent IA lit ensuite ces journaux avec des droits d’administration, ce texte devient une voie d’attaque. C’est le scénario de la CVE-2026-135413, qui touche le serveur MCP open source d’Okta.

## Le mécanisme

Le serveur transmettait au modèle le contenu du System Log sans délimiter ce qui venait de l’extérieur. Un champ comme le User-Agent, choisi par celui qui se connecte, pouvait donc contenir une consigne. Lorsqu’un administrateur demandait à son assistant d’examiner les journaux, le modèle risquait de la prendre pour un ordre.

Second problème : quand le client MCP ne gérait pas la confirmation prévue par le protocole (« elicitation »), des outils modifiant l’environnement pouvaient s’exécuter sans validation humaine explicite.

L’impact reste borné par les autorisations OAuth accordées au serveur. Le score CVSS est de 5,9 : l’attaque est complexe et exige qu’un utilisateur interroge les journaux. Aucune exploitation n’était signalée dans les sources consultées.

## Que faire

- passer le serveur en version 1.1.9 ou ultérieure ;
- réserver la lecture seule aux assistants chargés d’analyser des journaux ;
- utiliser un client qui affiche une vraie demande de confirmation.

## Piste de détection

Dans une même session d’agent, cherchez une lecture du System Log suivie d’une désactivation d’utilisateur, d’une suppression de politique ou d’une modification d’application. Examinez aussi les User-Agent anormalement longs ou rédigés en langage naturel. Cette seconde idée est une suggestion de cette veille, pas une règle fournie par Okta.

## À retenir

Délimiter le texte non fiable aide le modèle, mais n’empêche pas toute injection. La leçon dépasse Okta : tout assistant de SOC qui lit des journaux, des courriels ou des tickets consomme des données écrites en partie par l’adversaire.
