Le JPCERT/CC a retrouvé des consignes données à un agent IA et des listes de cibles sur des serveurs liés à l’exploitation de NemesIIS (CVE-2026-142748). Son billet montre à quoi ressemble cette automatisation, avec ses limites.

## Beaucoup de cibles, peu de succès

Les consignes demandaient à l’agent d’utiliser FOFA, un moteur de recherche d’équipements exposés, pour repérer des serveurs IIS au Japon. Un script trouvé sur un autre serveur interrogeait un service comparable, ZoomEye. Une liste comptait 10 000 adresses, pour trois réussites. La seconde recherche donnait 145 cibles, pour deux réussites ; le JPCERT/CC précise que le nombre de cibles a pu être supérieur.

## Une intrusion en moins de cinq heures

Dans le cas détaillé, l’activité du 10 décembre s’étend de 15 h 14 à 19 h 56 UTC. Elle enchaîne accès initial, collecte d’identifiants, cassage d’empreintes, découverte d’un NAS, vol de sauvegardes de bases de données et effacement de traces.

Cette chronologie est reconstruite à partir des dates de fichiers. Le JPCERT/CC cite Mimikatz et Rubeus pour le déplacement latéral, et Strix, un outil de test d’intrusion par IA, sur le serveur de l’attaquant. Il ne sait pas si tous les fichiers de la chronologie ont réellement servi.

## Traces à rechercher

- un fichier `.aspx` au nom composé d’un nombre aléatoire ;
- `up.aspx`, un web shell ;
- `probe.txt`, témoin d’une compromission réussie ;
- `cleanup.bat` et `clean2.bat`, liés à l’effacement de traces.

Ces noms sont faciles à modifier. Le billet fournit aussi deux adresses IP, à utiliser pour une recherche rétrospective.

## Ce que le SOC peut en tirer

Le comportement est plus durable que les noms : un processus IIS qui lance un interpréteur de commandes, un nouveau fichier `.aspx`, puis un accès à des identifiants et à un partage de sauvegarde. Ces étapes sont connues ; c’est leur enchaînement en quelques heures qui réduit votre marge.

Vérifiez donc le délai entre une alerte sur un serveur web et son isolement effectif, nuit et week-end compris. Le JPCERT/CC estime qu’un EDR aurait pu repérer l’activité plus tôt.
