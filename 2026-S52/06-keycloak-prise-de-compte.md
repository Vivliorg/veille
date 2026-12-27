Keycloak gère l'authentification de nombreuses applications. La CVE-2026-127227, notée 9,6, permettrait de s'y connecter sous l'identité d'un autre utilisateur, administrateur compris, sans son mot de passe ni son second facteur.

## Le mécanisme

Après une connexion réussie auprès d'un fournisseur d'identité externe, Keycloak retient qu'une authentification a eu lieu, mais pas pour qui. L'attaquant se connecte avec son propre compte externe et obtient la session d'un autre. Il lui faut donc un compte chez un fournisseur configuré dans votre instance, ce qui est facile si celui-ci est public ou ouvert à l'inscription.

## Qui est concerné

Sont cités les déploiements avec courtage d'identité externe : Red Hat build of Keycloak 26.4 et 26.6, et Red Hat Single Sign-On 7.6. L'ensemble des versions communautaires touchées n'était pas établi. La version communautaire corrigée est la 26.8.3. Les correctifs ont été publiés le 15 décembre.

## Exploitation : à confirmer

Au 20 décembre, le statut reste incertain. Une annonce sur un forum affirmait une exploitation sans preuve. Selon BleepingComputer, des équipes de réponse à incident examinent des attaques où la faille est soupçonnée d'avoir servi d'accès initial, mais les journaux de Keycloak ne permettent pas de trancher. Une démonstration publique existe. Son automatisation sur des configurations variées serait plus difficile.

## Que faire

- mettre à jour ;
- lister les fournisseurs externes configurés et fermer ceux qui sont inutiles ;
- revoir depuis mi-décembre les connexions de comptes à privilèges passées par un fournisseur externe.

## Piste de détection

Aucun indicateur n'est publié. À tester : une même identité externe associée à plusieurs comptes internes, ou une connexion administrateur venant d'un fournisseur que cet administrateur n'utilise jamais. Vérifiez aussi que les événements de connexion sont bien enregistrés et exportés vers votre SIEM.
