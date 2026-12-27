SerDia est le logiciel de diagnostic des moteurs DEUTZ. Son outil de mise à jour a servi à distribuer un voleur d'identifiants à plus d'un millier de machines, dans des centaines d'entreprises. L'activité a débuté le 2 décembre, puis s'est largement diffusée à partir du 3. Microsoft indique qu'un domaine de mise à jour, deutz-diagnose[.]de, a été compromis, sans pouvoir confirmer quel script exact l'a été.

## Une mise au point en direct

Le 3 décembre, sept versions successives du script de collecte ont été poussées en moins de deux heures. Microsoft y voit la marque probable d'un dérivé du cadre agentique ARTEX. Cette attribution est donnée avec une confiance faible, et les noms de fichiers numérotés ne suffisent pas à prouver qu'un agent dirigeait l'opération.

## Ce qui est visé

Mots de passe et cookies des navigateurs, gestionnaire d'identifiants Windows, clés SSH, configurations AWS, Git, Kubernetes et Docker, outils de prise en main à distance et VPN. L'envoi vers le serveur de collecte est configuré, mais son succès n'est pas confirmé.

## Où chercher

- le dossier C:\ProgramData\zz9911probe\ ;
- des fichiers dont le nom commence par zz9911 dans le dossier de démarrage commun ou dans les scripts de démarrage de stratégie de groupe ;
- wscript lançant un PowerShell masqué à l'ouverture de session ;
- rundll32 chargeant zzd32.dll ou zzd64.dll ;
- des requêtes POST vers le chemin /zz9911b/c.php.

Le domaine héberge aussi un service légitime : une simple connexion ne prouve rien.

## Que faire

Isoler les postes touchés, bloquer l'outil de mise à jour et préserver les traces. Examiner aussi les machines qui ont reçu les fichiers sans les avoir encore exécutés, car le lancement attend la prochaine ouverture de session. Révoquer les secrets et les sessions depuis un poste sain, en commençant par les comptes à privilèges, le cloud, Git et SSH.
