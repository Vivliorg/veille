La CVE-2026-124275 touche le serveur d'API de Kubernetes, cœur du plan de contrôle. Selon Red Hat, elle peut mener à l'exécution de code arbitraire dans le processus kube-apiserver, donc à la maîtrise complète du cluster. Elle peut aussi simplement le faire tomber.

## Le mécanisme

Une définition de ressource personnalisée (CRD) peut indiquer des colonnes supplémentaires à afficher, calculées par des expressions JSONPath. Lorsque ces expressions parcourent des listes et que plusieurs requêtes demandent un affichage en tableau en même temps, elles partagent un état qui n'est pas protégé. Cet accès concurrent non maîtrisé ouvre la voie à l'exécution de code ou au plantage.

## Conditions et gravité

L'attaquant doit être authentifié, pouvoir créer ou modifier une CRD et lire les objets associés. Sur OpenShift, ces droits sont réservés par défaut aux administrateurs du cluster ou aux contenus gérés par OLM. L'exploitation est jugée complexe.

Les notes diffèrent : 7,6 chez Red Hat, 8,0 dans la fiche CVE, qui retient une attaque possible depuis le réseau. Aucune exploitation n'est signalée sur la page consultée.

## Correctif

Red Hat ne connaît aucun contournement : il faut mettre à jour. La page lue ne détaillant pas les versions, consultez l'avis de votre distribution ou de votre fournisseur de cluster managé.

## Pour le SOC

Les pistes suivantes sont proposées par cette veille, pas par Red Hat :

- recenser les comptes et les opérateurs autorisés à écrire des CRD, et réduire ce droit ;
- alerter dans le journal d'audit sur toute création ou modification de CRD hors des déploiements habituels, en particulier avec des expressions de colonnes contenant des parcours de listes ;
- surveiller les redémarrages inexpliqués de kube-apiserver, qui peuvent signaler des tentatives ratées ;
- traiter tout opérateur tiers disposant de droits sur les CRD comme un composant à privilèges élevés.
