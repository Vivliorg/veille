ServiceNow signale une faille critique dans son AI Platform, référencée CVE-2026-138442. Selon BleepingComputer, c'est une évasion du bac à sable de scripts qui permet à un attaquant non authentifié d'exécuter du code sur une instance non corrigée.

L'éditeur dit avoir constaté une exploitation limitée avant la correction. D'après le même article, la CISA a ajouté la faille à son catalogue des vulnérabilités exploitées le 22 décembre et imposé aux agences fédérales américaines de la traiter d'ici vendredi. Je n'ai pas pu lire la page de la CISA pour le confirmer.

L'article ne donne pas les versions touchées ni corrigées : reportez-vous au bulletin KB3241765 de ServiceNow.

## À faire

- Identifier vos instances, en particulier celles que vous hébergez vous-même, et appliquer les correctifs.
- Vérifier auprès de l'éditeur que vos instances hébergées sont bien traitées.
- Comme l'exploitation a précédé le correctif, chercher des traces antérieures : scripts inhabituels, nouveaux comptes, connexions sortantes. Cette recherche est ma recommandation, pas une consigne de l'éditeur.

Une faille comparable, CVE-2026-6875, avait déjà été exploitée en juillet sur la même plateforme. Pour un SOC, ces instances méritent la même surveillance qu'un serveur exposé : elles détiennent souvent l'inventaire, les tickets et des accès vers d'autres systèmes.

Source : BleepingComputer, 23 décembre 2026.
