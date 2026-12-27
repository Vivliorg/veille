Le CERT-FR a mis à jour le 17 décembre son alerte sur deux failles des serveurs web Windows. Nouveauté : un ver exploite la CVE-2026-142748, surnommée NemesIIS. Il cherche d'autres machines vulnérables et installe une persistance sur celles qu'il infecte.

## Deux failles à distinguer

- CVE-2026-142748 : exécution de code à distance sans authentification sur les serveurs Windows utilisant ASP.NET.
- CVE-2026-105519 : contournement de restrictions dans IIS, avec accès à des données sensibles et exécution de code possible.

Les deux sont signalées comme exploitées. Les conditions d'exploitation de la première sont débattues : le chercheur Kevin Beaumont juge les configurations par défaut vulnérables, tandis que VulnCheck décrit plusieurs obstacles à franchir.

## Les pièges de la remédiation

Pour la CVE-2026-105519, relancer le service IIS ne suffit pas : Windows doit redémarrer entièrement pour que le correctif prenne effet. Et un attaquant qui a volé les clés machine ASP.NET peut revenir après correction et nettoyage. En cas de doute, renouvelez ces clés puis redémarrez. Microsoft fournit un script PowerShell pour cela.

## Détection

L'alerte propose cette expression à appliquer aux journaux IIS :

(%E2%80%9[CD]|%EF%BC%82).*%E2%80%A[89]

Le CERT-FR n'avait pas relevé de faux positif. Elle ne repère toutefois que les codes d'exploitation publics connus au moment de l'alerte, et une correspondance ne dit pas si l'attaque a réussi. Une absence de résultat ne garantit rien. VulnCheck publie par ailleurs des règles Snort et Suricata.

## Ordre de travail

1. inventorier les serveurs exposés et vérifier qu'ils ont redémarré depuis le correctif ;
2. rechercher l'expression dans les journaux depuis le 8 décembre au moins ;
3. pour chaque correspondance, examiner les processus lancés par IIS et les fichiers récents ;
4. en cas de suspicion, préserver les traces avant de renouveler les clés.
