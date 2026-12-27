MongoDB Ops Manager administre des parcs de bases de données : qui le contrôle tient les clés de l'ensemble. La CVE-2026-155101, jugée critique, permet à un attaquant non authentifié de remplacer le mot de passe d'un compte existant, y compris celui du propriétaire global.

## Le mécanisme

La réinitialisation de mot de passe traite mal la casse des caractères Unicode. L'attaquant crée un compte jumeau, dont l'identifiant ne diffère de celui de la cible que par une variante de casse. Le jeton de réinitialisation obtenu pour ce jumeau sert ensuite à modifier le mot de passe de la victime.

Il faut que l'inscription libre soit activée, ce qui est le réglage par défaut.

## Versions

Sont vulnérables les versions 9.0.0 à 9.0.2 et 8.0.0 à 8.0.28. Les correctifs sont les versions 9.0.3 et 8.0.29. L'article consulté ne donne pas de score CVSS et indique qu'aucune exploitation réelle n'était connue au 24 décembre.

## En attendant la mise à jour

- fermer l'inscription libre en réglant mms.user.invitationOnly sur true dans la configuration ;
- limiter l'accès à la console au VPN ou au réseau interne.

## Détection

- des comptes récemment créés dont l'orthographe ressemble à celle d'un administrateur, avec des caractères Unicode inhabituels ;
- des réinitialisations de mot de passe que personne n'a demandées.

Une idée de cette veille : extraire la liste des utilisateurs, normaliser la casse de tous les identifiants selon les règles Unicode, puis repérer les doublons. Cette recherche trouve les jumeaux même anciens, à condition qu'ils n'aient pas été supprimés.

## À retenir

La période des fêtes ralentit les mises à jour. La désactivation de l'inscription libre est un changement rapide, qui ferme la condition nécessaire à l'attaque. Profitez-en pour vérifier qu'aucune console d'administration de base de données n'est exposée à Internet.
