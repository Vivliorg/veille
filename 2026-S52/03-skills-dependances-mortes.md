Une « skill » est un fichier d’instructions qu’un agent IA suit pour accomplir une tâche. Elle cite souvent des paquets à installer. Que se passe-t-il si l’un de ces noms n’existe plus ? N’importe qui peut l’enregistrer et y placer son code. Bloom Security appelle cela le « rotsquatting ».

## Pourquoi ces noms sont libres

L’éditeur distingue quatre cas : un projet supprimé ou renommé, un paquet qui n’existe que dans un registre privé, un nom inventé par une IA, ou un paquet local que l’agent va chercher par erreur dans un registre public.

La différence avec une faute de frappe est importante : la skill peut être légitime et relue. C’est la ressource citée qui change de propriétaire.

## Les chiffres annoncés

Bloom dit avoir analysé plus d’un million de skills. Environ 10 000 contiennent une référence morte, et 2 692 noms pouvaient être enregistrés par un tiers. L’entreprise en a réservé environ 870 avec des paquets de remplacement, et revendique plus de 200 000 téléchargements en 48 heures.

Prudence : ces mesures viennent d’un éditeur qui vend une protection. Un téléchargement ne prouve pas une installation par un agent, car des robots et des miroirs parcourent aussi les registres. Bloom affirme que l’attaque existe déjà dans la nature, mais ne présente pas de cas malveillant observé.

## Que faire

- tester sur une machine vierge les commandes d’une skill avant de la diffuser ;
- figer les versions et retirer les noms internes des skills partagées ;
- configurer le registre privé sur tous les postes, y compris ceux des agents.

## Piste de détection

Surveillez les demandes adressées à un registre public pour un nom de paquet interne : c’est l’un des conseils de Bloom. On peut y ajouter, comme idée à tester, les installations qui échouent parce que le paquet est introuvable, puis réussissent plus tard sous le même nom. Ce passage de l’échec au succès mérite une vérification du propriétaire du paquet.
