Broadcom a publié le 17 décembre un avis sur la CVE-2026-126533, une faille de Kubernetes qui touche aussi des produits VMware. Un compte peu privilégié peut récupérer le jeton du ramasse-miettes du cluster, un compte de service capable de lire et modifier presque tout, secrets compris.

## Le mécanisme

Un objet Kubernetes peut déclarer un « propriétaire ». Le ramasse-miettes vérifie que celui-ci existe. Avec un nom piégé, cette vérification est détournée vers un pod, un service ou un nœud contrôlé par l’attaquant, qui reçoit alors le jeton. Il faut déjà pouvoir créer des objets et contrôler une de ces destinations.

## Qui est concerné

L’[avis Kubernetes](https://discuss.kubernetes.io/t/security-advisory-cve-2026-126533-crafted-owner-references-can-disclose-the-garbage-collectors-service-account-token/35805) du 8 décembre attribue un score de 8,8 et corrige `kube-controller-manager` en 1.37.4, 1.36.8 et 1.35.12. Les branches plus anciennes sont touchées aussi.

Côté VMware, Cyber Security News cite vSphere Supervisor, Data Services Manager et vSphere Kubernetes, avec un score maximal de 9,9. Des contournements existent. Passer Supervisor en 1.34 prépare le correctif, mais ne corrige pas la faille. Aucune exploitation active n’est rapportée.

## Détection dans l’audit

Le compte à surveiller est `system:serviceaccount:kube-system:generic-garbage-collector`. Deux signaux :

- ses requêtes dont `objectRef.subresource` vaut `proxy` ;
- son utilisation depuis une adresse autre que celles du `kube-controller-manager`.

Un nom de propriétaire contenant `/` ou `%` est aussi très suspect. Mais il n’apparaît que si l’écriture est journalisée au niveau `Request` ou plus. Beaucoup de politiques se limitent à `Metadata` pour les ressources personnalisées : vérifiez la vôtre avant de conclure.

## En attendant la mise à jour

Kubernetes propose deux règles `ValidatingAdmissionPolicy` : l’une refuse les noms piégés, l’autre interdit l’accès `proxy` à ces comptes système. En cas de suspicion, examinez l’activité du compte pendant l’heure qui suit chaque requête `proxy`, durée de vie par défaut du jeton.
