Bloquer des commandes une par une arrête-t-il un attaquant automatisé ? Elastic a étudié plus de 15 000 alertes comportementales issues de quatre sessions d'intrusion, probablement menées par des agents, sur huit hôtes et sur une période de trente jours.

## Les blocages ne suffisent pas

Sur plusieurs machines, l'EDR a refusé des actions, mais la session a continué. Un serveur web Windows a cumulé plus de 5 000 alertes bloquées, sur plus de onze heures de visites. Les enregistrements examinés ne montrent aucun isolement d'hôte. L'activité cumulée atteint près de 37 heures, surtout concentrées sur deux machines. Ce chiffre ne mesure pas la durée totale de la compromission.

## Les signes répétés

- des numéros de tâche de quatre à sept chiffres dans les chemins, les noms de scripts et de tâches planifiées ;
- des charges encodées en Base64, puis décodées sur place ;
- des boucles de commandes répétées ;
- des bannières affichées entre les résultats, qui facilitent leur lecture par une machine.

Aucun de ces signes n'est universel ni propre aux agents. Les règles les plus bavardes concernaient les processus enfants des serveurs web et le décodage de charges.

## La proposition

Elastic regroupe les alertes comportementales par hôte, heure par heure, et ne retient que les combinaisons qui réunissent ces indices avec un volume ou une diversité de règles suffisants. Un flux automatique isole alors la machine et ouvre un dossier.

Les faux positifs rencontrés sont instructifs : matricules d'employés utilisés comme noms de compte, suffixes temporaires de gestionnaires de paquets, assistants de code légitimes faisant de la reconnaissance.

## Pour le SOC

L'idée se transpose à un autre outil : corréler plusieurs alertes faibles sur un même hôte, puis prévoir une réponse. Avant d'automatiser l'isolement, classez les serveurs par criticité et définissez le retour en service. L'isolement coupe le réseau, mais n'arrête pas les processus locaux et n'annule rien. Les seuils publiés sont un point de départ à éprouver sur vos données.
