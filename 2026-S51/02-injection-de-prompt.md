Un modèle de langage reçoit ses consignes et ses données dans le même flux de texte. Il n’a pas de frontière fiable entre les deux. Un attaquant peut donc cacher une instruction dans une page web, un ticket ou un courriel que l’agent va lire.

## Deux formes

**Directe** : l’utilisateur écrit lui-même l’instruction malveillante.

**Indirecte** : l’instruction se trouve dans un contenu tiers. C’est la plus gênante pour une entreprise, car la victime n’a rien fait d’anormal.

## Ce qu’il faut journaliser

- chaque appel d’outil, avec ses paramètres ;
- l’origine du contenu lu juste avant l’appel ;
- l’identité technique utilisée et ses droits ;
- les destinations réseau contactées ensuite.

## Une première idée de détection

Cherchez la séquence suivante dans une même session : lecture d’un contenu externe, accès à une donnée interne, puis envoi vers un domaine jamais vu. Prise seule, chaque étape est banale.

## Réduire l’impact

Le filtrage du texte ne suffit pas. Limitez ce que l’agent peut faire : droits minimaux, lecture seule par défaut, validation humaine pour les actions irréversibles.
