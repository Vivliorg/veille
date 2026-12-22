# Veille

Une veille cyber et IA hebdomadaire, lue par [veille-liseuse](../../../veille-liseuse) pour alimenter une liseuse. Les résumés sont rédigés par une IA : vérifiez la source avant d’agir.

## Format

```
2026-S52/              un dossier par semaine ISO
  feed.json
  01-nom-court.md      un fichier par article
consignes.md           sujets et préférences, relus avant chaque numéro
deja-publies.txt       une adresse par ligne
PROMPT.md              instructions de la tâche planifiée
```

`feed.json` :

```json
{
  "schema": 1,
  "title": "Titre du numéro",
  "date": "2026-12-27",
  "intro": "Une ou deux phrases.",
  "articles": [
    {
      "file": "01-nom-court.md",
      "title": "Titre en français",
      "source": "Nom du site",
      "url": "https://…",
      "published": "2026-12-23",
      "why": "Pourquoi c’est important pour un SOC, en une ou deux phrases."
    }
  ]
}
```

Seuls `file` et `title` sont obligatoires pour chaque article. Noms de fichiers : lettres sans accent, chiffres, points et tirets. Le `.md` ne répète pas le titre. Les images et le HTML sont retirés du livre.
