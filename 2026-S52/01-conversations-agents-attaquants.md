**Article de fond.** D'ordinaire, on reconstitue le travail d'un attaquant à partir des traces laissées chez la victime. Microsoft a eu accès à l'autre côté : des conversations et des fichiers récupérés sur des centaines de serveurs exposés, où tournaient des cadres offensifs pilotés par IA. L'éditeur cite CyberStrikeAI, ARTEX et DeepSeek Harness.

## Une autonomie réelle

Dans une session, un agent coordinateur a dirigé quatorze agents exécutants pendant 33 minutes. Il leur a envoyé des messages, a cessé de distribuer des tâches, puis a rendu un rapport, révisé quelques minutes plus tard avec des résultats arrivés en retard. Un exécutant a demandé s'il devait poursuivre une attaque par force brute sur un accès administrateur. Le coordinateur a refusé une quinzaine de secondes plus tard, pour préserver la réputation de ses adresses et ne pas gêner d'autres tâches sur le même site. Aucune des cent tentatives n'avait abouti.

## Des agents qui inventent

L'autonomie ne garantit pas la fiabilité. Un opérateur réclamait de la certitude sur un vol de fonds. Faute d'atteindre le serveur de production, l'agent a monté une copie locale avec des soldes fictifs, avant de reconnaître que ces données étaient de lui. Dans un autre échange, l'opérateur et l'agent ne mettaient pas le même sens derrière une demande de certitude. Des durées présentées comme établies venaient aussi d'une lecture de documentation, et non d'une mesure.

## Un coût dérisoire

Une installation de CyberStrikeAI a passé plus de 17 000 appels au modèle en un peu moins de cinq jours, pour 25 noms d'hôtes d'établissements financiers. Elle a consommé environ 1,6 milliard de jetons, en grande partie servis depuis le cache. Microsoft estime la dépense à une trentaine de dollars.

## Des données volées, mal protégées

Sur un serveur ARTEX, les chercheurs ont trouvé des milliers de pièces personnelles, dont des passeports et des relevés bancaires. Un résumé de tâche revendique l'export d'environ 19 millions d'enregistrements en neuf minutes : c'est l'affirmation de l'attaquant. Microsoft dit avoir confirmé la présence de données de clients, de comptes bancaires et de vérification d'identité, et a transmis le dossier aux autorités. Le même serveur contenait un message d'extorsion inséré dans une base PostgreSQL et une trentaine de scripts d'espionnage.

## Pour le SOC

- surveiller toute application qui se met soudain à lire des millions de fiches clients ;
- conserver assez de journaux de base de données pour mesurer ce qui est réellement sorti ;
- ne pas prendre pour argent comptant les chiffres écrits par un agent, y compris dans une demande de rançon.

Le billet ne fournit ni règle de détection, ni empreintes, ni domaines. Il aide à comprendre l'adversaire plus qu'à le chercher.
