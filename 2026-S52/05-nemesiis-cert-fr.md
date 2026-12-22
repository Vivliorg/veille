Le CERT-FR a mis à jour le 17 décembre son alerte du 9 décembre sur deux failles touchant les serveurs web Windows. L’élément nouveau : Microsoft confirme qu’un ver exploite la CVE-2026-142748, surnommée NemesIIS. Il recherche d’autres machines vulnérables et installe un mécanisme de persistance.

## Deux failles à ne pas confondre

- **CVE-2026-142748** : exécution de code à distance sans authentification, sur les serveurs Windows utilisant ASP.NET.
- **CVE-2026-105519** : contournement de restrictions dans IIS, avec accès à des données et exécution de code possible. Le correctif est sorti hors cycle le 10 décembre.

Les deux sont signalées comme exploitées. Le CERT-FR dit avoir vu des tentatives, et des codes d’exploitation sont publics. Les conditions exactes sont discutées : Kevin Beaumont juge les configurations par défaut exploitables, tandis que VulnCheck décrit plusieurs prérequis.

## Le piège du correctif

Pour la seconde faille, redémarrer IIS ne suffit pas : il faut redémarrer Windows entièrement. Un serveur « corrigé » mais non redémarré doit donc rester dans votre liste d’actions.

Autre piège : un attaquant qui a volé les clés machine ASP.NET peut revenir après la mise à jour et le nettoyage. En cas de doute, il faut les renouveler puis redémarrer le serveur. Microsoft fournit un script PowerShell à cet effet.

## Où chercher

[L’alerte](https://cert.cyber.gouv.fr/alerte/CERTFR-2026-ALE-020) donne une expression régulière à appliquer aux journaux IIS. Elle vise certains caractères Unicode encodés, propres aux codes d’exploitation publics. Une correspondance indique une tentative, pas une réussite. Une absence ne garantit rien, car une variante peut y échapper. VulnCheck publie aussi des règles Snort et Suricata.

## Ordre de travail conseillé

1. inventorier les serveurs IIS exposés et leur dernier redémarrage ;
2. passer l’expression sur les journaux depuis le 8 décembre au moins ;
3. pour chaque correspondance, examiner les processus lancés par IIS et les fichiers récents ;
4. en cas de suspicion, préserver les traces avant de renouveler les clés.
