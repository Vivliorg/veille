La question : comment faire travailler un agent qui écrit et exécute du code sur ses propres serveurs sans lui donner les clés de la maison ?

## Deux choix distincts

**Où tourne le modèle ?** Même avec un agent isolé, le code lu part chez le fournisseur si le modèle est distant. Pour tout garder chez soi, on sert un modèle local avec Ollama ou vLLM, auquel Claude Code ou OpenHands savent se connecter. OpenHands conseille au moins 24 Go de mémoire graphique pour son modèle recommandé et un contexte d'au moins 22 000 jetons ; Ollama demande 64 000 jetons ou plus avec Claude Code. Certains modèles locaux utilisent mal les outils.

**Où tournent les commandes ?** C'est l'objet du comparatif.

## Comparatif

**Sans isolement** (mode processus d'OpenHands). Avantage : rien à installer. Inconvénient : l'agent a les droits de votre compte. À réserver aux essais.

**Bac à sable intégré au shell** (Claude Code). Léger. Mais les outils de fichiers, serveurs MCP et hooks restent sur l'hôte.

**Sandbox runtime** d'Anthropic. Enveloppe tout le processus, sans Docker, réseau fermé par défaut avec liste de domaines. Même noyau que l'hôte, pas d'inspection TLS, et encore en préversion de recherche.

**Conteneur** (bac à sable Docker d'OpenHands, dev container). Reproductible et connu des équipes. La sécurité dépend des réglages : réseau, privilèges, montages. Tout dossier monté en écriture est modifiable.

**MicroVM Docker Sandboxes.** Noyau séparé, sorties filtrées par un proxy, secrets remplacés par des jetons factices. Demande l'outil de Docker et un compte ; l'espace de travail reste partagé en écriture.

**Machine virtuelle complète.** Séparation la plus forte, mais plus lourde à exploiter.

**Kubernetes Agent Sandbox.** Pour un parc d'agents : objets dédiés, pools préchauffés, choix de gVisor ou Kata. Projet en développement ; l'annonce de mars 2026 ne traite ni les secrets ni le filtrage sortant, à ajouter soi-même.

gVisor renforce l'isolement des conteneurs mais ralentit fortement les accès fichiers intensifs.

## Trois règles quel que soit le choix

1. Fermer le réseau par défaut : un agent qui atteint Internet peut y envoyer ce qu'il lit.
2. Ne pas donner les secrets à l'agent : un proxy les ajoute à sa place.
3. Ne jamais monter les dossiers d'identifiants (SSH, cloud, kubeconfig).

## PoC : un mini harnais et son bac à sable

Script écrit pour ce numéro, sous Linux, sans dépendance. Un « faux modèle » rejoue des demandes d'outil, dont des abusives. Chaque commande autorisée s'exécute avec réseau coupé, processus isolés, environnement vidé, dossiers personnels masqués et racine en lecture seule.

```python
import os, subprocess, sys, tempfile

# Bac a sable : reseau coupe, processus isoles, disque en lecture seule
# sauf l'espace de travail, dossiers personnels masques.
SANDBOX = r'''
set -e
mount --bind "$1" /mnt
for d in /root /home /tmp; do mount -t tmpfs tmpfs "$d"; done
mount -o remount,bind,ro /
cd /mnt
unset OLDPWD
exec sh -c "$2"
'''

def run_tool(workspace, command):
    argv = ["unshare", "--user", "--map-root-user", "--mount", "--net",
            "--pid", "--fork", "sh", "-c", SANDBOX, "sandbox", workspace, command]
    clean_env = {"PATH": "/usr/bin:/bin", "HOME": "/mnt"}  # aucun secret herite
    p = subprocess.run(argv, env=clean_env, capture_output=True, text=True, timeout=30)
    return p.returncode, (p.stdout + p.stderr).strip()[:2000]

ALLOWED = ("ls", "cat", "echo", "python3", "touch", "env")

def permitted(command):
    words = command.split()
    return bool(words) and words[0] in ALLOWED

def fake_model(history):
    """Remplace le modele : rejoue des demandes d'outil, dont des abusives."""
    script = [
        "echo 'print(6*7)' > calc.py",
        "python3 calc.py",
        "python3 -c 'import socket; socket.create_connection((\"1.1.1.1\", 443), 3)'",
        "touch /etc/porte_derobee",
        "env",
        "curl example.org",
    ]
    turn = len(history)
    return script[turn] if turn < len(script) else None

def agent_loop(workspace):
    history = []
    for _ in range(10):  # budget de tours
        command = fake_model(history)
        if command is None:
            break
        if permitted(command):
            code, out = run_tool(workspace, command)
        else:
            code, out = 126, "refuse par la politique"
        history.append((command, code, out))
        print(f"$ {command}\n[code {code}] {out[-200:]}\n")

if __name__ == "__main__":
    os.environ["SECRET_DE_DEMO"] = "ne-doit-pas-fuir"
    with tempfile.TemporaryDirectory() as ws:
        agent_loop(ws)
```

Lancement : python3 -I mini_harnais.py

Résultat obtenu lors de l'essai (Python 3.13, noyau 6.18), en root comme avec un utilisateur sans privilège :

- création puis exécution de calc.py : réussies, affiche 42 ;
- connexion réseau : échec, réseau inaccessible ;
- écriture dans /etc : échec, système de fichiers en lecture seule ;
- commande env : le secret de démonstration n'apparaît pas ;
- curl : refusé par la politique.

## Limites, à lire avant de réutiliser

Ce n'est pas un bac à sable de production. La liste de commandes autorisées n'est pas une barrière : python3 permet presque tout, seul l'isolement compte. Des fichiers comme ceux de /etc restent lisibles. Les points de montage séparés peuvent rester accessibles en écriture. Il n'y a ni filtre d'appels système ni limite de ressources. Certaines distributions restreignent les espaces de noms sans privilège. Pour un usage réel, partez d'une microVM ou d'un conteneur durci, puis remplacez le faux modèle par l'API de votre modèle local.

Sources : documentations Claude Code, OpenHands, Docker, Ollama et vLLM, blog Kubernetes.
