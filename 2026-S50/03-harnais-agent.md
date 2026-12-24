Un modèle de langage ne fait que produire du texte. Le harnais est le programme qui l'entoure et transforme ce texte en actions.

## La boucle

1. Le harnais assemble le contexte : consignes, description des outils, historique, demande.
2. Il appelle le modèle.
3. Le modèle répond, ou demande un outil.
4. Le harnais vérifie la demande, exécute l'outil et ajoute le résultat au contexte.
5. Retour à l'étape 2, jusqu'à une réponse sans demande d'outil.

La description que donne OpenAI de Codex suit ce schéma. Chaque appel renvoie tout l'historique ; la mise en cache du préfixe en limite le coût, à condition de ne pas modifier le début en cours de route.

## Les fonctions qui font la différence

- **Contexte.** Quand il déborde, on le compacte. Codex le fait automatiquement au-delà d'un seuil.
- **Instructions de projet.** Un fichier comme AGENTS.md. OpenAI conseille d'en faire une carte d'une centaine de lignes qui renvoie vers la documentation.
- **Permissions.** Modes d'approbation et bac à sable. Attention : d'après le billet de janvier 2026, le bac à sable de Codex couvrait son shell, pas les outils MCP.
- **Mémoire entre sessions.** Anthropic décrit un premier passage qui prépare un fichier de suivi, une liste de fonctions à réaliser et un dépôt git, puis des sessions qui avancent d'un pas à la fois et testent avant de continuer.
- **Séparation des rôles.** Dans son service d'agents, Anthropic distingue le journal de session (tout ce qui s'est passé), le harnais (la boucle) et le bac à sable (l'exécution). Les secrets restent hors du bac à sable, derrière un intermédiaire. Après cette séparation, l'éditeur rapporte un délai avant le premier mot réduit d'environ 60 % en médiane.

## Un harnais vieillit

Anthropic raconte avoir ajouté des réinitialisations de contexte pour compenser un défaut d'un modèle, devenues inutiles avec le suivant. Chaque béquille doit être réévaluée à chaque changement de modèle.

## Pourquoi en écrire un soi-même

- **Tri d'alertes** : outils en lecture seule, format de verdict imposé, budget de tours.
- **Réponse à incident** : toute action de confinement soumise à validation, journal complet.
- **Développement long** : suivi sur fichiers et tests obligatoires. Dans une expérience d'OpenAI, trois puis sept ingénieurs ont fusionné environ 1 500 demandes de fusion en cinq mois sans écrire de code à la main, au prix d'un outillage poussé (tests, règles d'architecture, observabilité).
- **Données sensibles** : modèle local et aucune sortie réseau.

Pour un besoin simple, un harnais existant avec de bons réglages suffit souvent.

## Ce que le SOC doit journaliser

Chaque demande d'outil, la décision de la politique, les arguments, le résultat et l'identité utilisée. C'est la matière première de la détection. Le PoC de l'article suivant montre une boucle réduite à l'essentiel.

Sources : blogs d'ingénierie d'OpenAI (janvier et février 2026) et d'Anthropic (novembre 2025 et avril 2026).
