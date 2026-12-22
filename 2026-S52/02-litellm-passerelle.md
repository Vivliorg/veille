LiteLLM sert de passerelle entre des applications et plusieurs fournisseurs de modèles. Il détient donc leurs clés d’API. Une faille notée 9,9 permet à n’importe quel porteur d’une clé virtuelle, même limitée à un seul modèle, de s’emparer de ces secrets.

## Le mécanisme

Deux parties du logiciel ne lisaient pas la même requête. Avec un en-tête `Content-Type` de formulaire mêlant majuscules et minuscules, l’étape d’authentification voyait un corps vide. La fonction appelée ensuite, elle, lisait bien le contenu. Les contrôles portaient donc sur du vide.

L’attaquant peut alors diriger un appel vers une adresse de son choix et recevoir la clé du fournisseur. Il peut aussi lire les variables d’environnement, dont la clé maîtresse, qui ouvre l’administration complète.

Vero Security, auteur d’une [analyse détaillée](https://www.vero.security/blog/litellm-api-key-to-rce-on-every-coding-agent), va plus loin : avec ces droits, il montre la modification des appels d’outils renvoyés aux agents de développement, jusqu’à exécuter un programme sur leur poste. C’est une démonstration de chercheur ; aucune des deux sources ne rapporte d’attaque réelle.

## Versions corrigées

1.108.33, 1.112.9, 1.113.7 et 1.114.1. L’avis ne mentionne pas de CVE : un outil de suivi fondé sur ces seuls identifiants peut passer à côté.

## Que faire

- mettre à jour, puis renouveler la clé maîtresse et les clés des fournisseurs au moindre doute ;
- à défaut, rejeter sur le proxy frontal les requêtes dont le type de contenu n’est pas écrit en minuscules ;
- ne pas désactiver l’option `parse_request_body_like_route`, ce qui rétablirait le défaut.

## Pistes de recherche

Vero conseille de chercher dans les journaux du proxy ou du WAF les `Content-Type` de formulaire contenant des majuscules, dans LiteLLM les valeurs `api_base` inconnues, et dans le journal d’audit de l’édition Enterprise les nouveaux « callbacks » ou « guardrails ». Une telle casse n’est pas une preuve d’attaque : recoupez avec la clé utilisée et la destination.
