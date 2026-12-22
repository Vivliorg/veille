ARTEX est un cadre offensif qui confie à des agents IA une partie d’une intrusion. L’équipe de réponse à incident d’AWS décrit ce qu’elle observe chez ses clients depuis août 2026, et surtout où chercher.

## Les portes d’entrée

Rien d’exotique. Dans près de la moitié des incidents, l’attaquant disposait de clés IAM durables qui avaient fuité. Dans environ un tiers, il avait obtenu les identifiants d’une instance par son service de métadonnées, avec IMDSv1 comme point commun. Le reste passait par des applications exposées.

## Le déroulé

Les identifiants sont utilisés depuis un lieu nouveau. Viennent ensuite une rafale d’appels de découverte, la collecte de secrets, la création d’identités ou de droits, l’exécution de code, puis l’exfiltration ou l’abus de services d’IA. Des tentatives d’effacement de traces complètent le tableau.

## Alertes GuardDuty à relier

- `UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration.OutsideAWS`
- `Discovery:IAMUser/AnomalousBehavior`
- `Persistence:IAMUser/AnomalousBehavior`
- `Stealth:IAMUser/CloudTrailLoggingDisabled`
- `Impact:IAMUser/AnomalousModelInvocation`

Une seule de ces alertes ne démontre pas la présence d’un agent. C’est leur succession rapide sur une même identité qui compte.

## Chasse dans CloudTrail

AWS propose des requêtes Athena qui cherchent les préfixes `artex` et `artx` dans les noms de ressources, les noms de session de rôle et les User-Agent. C’est utile pour un premier tri, mais ces noms par défaut se changent facilement. AWS précise que leur absence ne blanchit pas un compte. Les adresses IP variaient d’un incident à l’autre et ne suffisent pas non plus.

## Priorités

AWS suggère des règles personnalisées, notamment sur la création de clés d’accès et l’association d’une politique administrateur à un utilisateur. Au vu des portes d’entrée, réduire les clés IAM durables et abandonner IMDSv1 paraît prioritaire. Pour le tri, regroupez les événements par identité sur une courte fenêtre : l’agent change d’outil et d’adresse, mais il doit continuer à utiliser les droits qu’il a volés.
