# wsl

Prépare un poste **Windows + WSL2 Debian** prêt pour le travail d'infrastructure :

- **Outils CLI :** git, glab, OpenTofu (`terraform`), KeePassXC, et un venv `tools` avec
  les CLI OpenStack, OVHcloud (`ovh`) et OpenBao (`vault`).
- **Clés SSH** partagées entre Windows et WSL, dans tous les formats utiles (OpenSSH,
  PuTTY, PEM, SSH2).
- **Secrets dans KeePass**, déverrouillés en une commande pour toute la session.
- **Commits et tags signés** par SSH, marqués « Verified » sur GitHub, depuis Windows
  comme depuis WSL.

La procédure détaillée, étape par étape, est dans **[AGENTS.md](AGENTS.md)**.

## Démarrage rapide

```bash
git clone git@github.com:<github_login>/wsl.git /mnt/c/DEV/wsl
cd /mnt/c/DEV/wsl
cp .env.example .env && chmod 600 .env   # puis renseigner les <valeurs>
bin/install-links                        # installe les commandes dans ~/.local/bin
```

Suivre ensuite [AGENTS.md](AGENTS.md), sections 1 à 14, en chargeant d'abord les
variables : `set -a; . ./.env; set +a`.

## Au quotidien

```bash
kp-unlock                  # une fois par démarrage de WSL : base KeePass + clés SSH + GPG
kp get GIT/github          # lire un secret sans ressaisir le mot de passe
kp ls -R                   # n'importe quelle commande keepassxc-cli
openssl rand -base64 36 | kp-put APP/token   # ranger un secret lu sur l'entrée standard
kp-lock                    # verrouiller la base
```

| Commande | Rôle |
|---|---|
| `kp-unlock` | Garde le mot de passe KeePass en mémoire (trousseau noyau, 8 h par défaut), charge les clés SSH et pré-charge les passphrases GPG. |
| `kp`, `kp get` | Interrogent la base sans redemander le mot de passe. |
| `kp-env` | `eval "$(kp-env VAR='Groupe/Entrée[:Attribut]' …)"` exporte des valeurs KeePass dans le shell, en une seule ouverture de la base. Si une référence manque, il n'exporte rien. |
| `kp-put` | Range la valeur lue sur l'entrée standard dans le mot de passe d'une entrée, créée si besoin, sans l'afficher. Fermer KeePassXC avant. |
| `kp-lock` | Oublie le mot de passe et les passphrases GPG. |
| `ssh-unlock` | Charge les clés SSH dans l'agent. Il passe par KeePass si la base est déverrouillée, sinon il demande la passphrase. |
| `gpg-unlock` | Pré-charge dans gpg-agent la passphrase des clés GPG rangées dans KeePass (groupe `GPG/`). |

## Structure

```
.
├── AGENTS.md            # procédure complète (source unique)
├── CLAUDE.md, GEMINI.md, DESIGN.md, SKILL.md,
│   .cursorrules, .windsurfrules,
│   .github/copilot-instructions.md   # liens symboliques → AGENTS.md
├── .env.example         # modèle des variables locales
├── .env                 # valeurs du poste (non versionné)
└── bin/                 # kp, kp-env, kp-put, kp-unlock, kp-lock, kp-askpass, ssh-unlock, gpg-unlock, install-links
```

## Sécurité

- **Aucun secret dans le dépôt ni dans `.env`.** Passphrases et tokens sont
  uniquement dans la base KeePass.
- Les valeurs propres au poste (comptes, e-mail, chemins) sont dans `.env`, qui est
  exclu par `.gitignore`.
- Le mot de passe KeePass n'est jamais écrit sur disque : `kp-unlock` le garde dans le
  trousseau du noyau, lisible par le seul compte utilisateur, et il expire
  automatiquement.

## Prérequis

- Windows 10/11 avec WSL2 et une distribution Debian 13.
- Pour que Windows lise les liens symboliques des fichiers IA : activer le mode
  développeur (Paramètres > Système > Pour les développeurs).
