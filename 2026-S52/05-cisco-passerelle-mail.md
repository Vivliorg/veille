La passerelle de messagerie censée filtrer les courriels malveillants peut elle-même être prise par leur intermédiaire. L'alerte CERTFR-2026-ALE-022, publiée le 10 décembre, porte sur la CVE-2026-131530 dans Cisco Secure Email Gateway. Cisco indique qu'elle est activement exploitée.

## Ce que permet la faille

Un attaquant sans compte peut exécuter du code avec les droits root. Le défaut se situe dans le moteur antispam. Un bulletin d'Eclypsium relayé par BleepingComputer précise qu'un courriel forgé suffit.

## Qui est concerné

D'après le CERT-FR, les passerelles dont le filtre antispam est actif, avec une version de ce composant antérieure à 3.13.3-118. L'alerte renvoie à l'avis de Cisco du 9 décembre pour le correctif. Vérifiez-y la version à installer pour votre modèle.

Les scores publiés divergent : le bulletin hebdomadaire du CERT-FR affiche 6,5 pour cette faille, une note basse au regard d'une exécution de code en root sans authentification. Ne laissez pas ce chiffre fixer votre priorité.

## Détection

Cisco recommande de chercher la chaîne « System Security » dans les journaux système de la passerelle, avec la commande suivante :

grep "System Security" system_logs

L'alerte ne détaille pas comment interpréter les lignes trouvées, et ne propose pas de contournement.

## Que faire

- identifier les passerelles avec l'antispam actif et appliquer le correctif sans attendre ;
- collecter les journaux avant toute réinstallation ;
- en cas de résultat suspect, traiter l'équipement comme compromis : il voit passer tous les courriels et détient souvent des identifiants d'annuaire, à renouveler ;
- envoyer les journaux de la passerelle vers un serveur distant, qu'un attaquant root ne pourra pas effacer.

Les deux derniers conseils sont des recommandations de cette veille, et non de l'alerte.
