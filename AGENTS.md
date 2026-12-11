# Préparation d'un poste WSL (Debian)

Procédure pour préparer un poste Windows + WSL2 Debian :

- outils CLI : git, glab, OpenTofu, KeePassXC, plus un venv `tools` avec les CLI
  OpenStack, OVHcloud et OpenBao ;
- clés SSH partagées entre Windows et WSL ;
- base KeePass pour les secrets, avec déverrouillage en une commande ;
- commits et tags Git signés par SSH et reconnus par GitHub, sous Windows comme sous WSL.

Ce fichier sert de référence aux humains et aux agents IA. `CLAUDE.md`, `GEMINI.md`,
`DESIGN.md`, `SKILL.md`, `.cursorrules`, `.windsurfrules` et
`.github/copilot-instructions.md` sont des liens symboliques vers lui : on ne modifie que
`AGENTS.md` (voir section 13).

## Contenu du dépôt

| Chemin | Rôle |
|---|---|
| `AGENTS.md` | cette procédure (source unique des fichiers d'instructions IA) |
| `.env.example` | modèle des variables locales : versionné |
| `.env` | valeurs réelles de ce poste : **non versionné** (`.gitignore`) |
| `bin/` | commandes `kp`, `kp-unlock`, `kp-lock`, `ssh-unlock`… (section 9) |

## Variables locales (`.env`)

Aucune valeur propre au poste (nom d'utilisateur, e-mail, chemins) n'est écrite dans ce
fichier : elles viennent du `.env`, que l'on crée à partir du modèle.

```bash
cd /mnt/c/DEV/wsl            # emplacement du dépôt côté WSL
cp .env.example .env && chmod 600 .env
"${EDITOR:-nano}" .env       # remplacer chaque <valeur>
set -a; . ./.env; set +a     # à refaire dans chaque shell avant de suivre la procédure
```

| Variable | Exemple | Sens |
|---|---|---|
| `WSL_DISTRO` | `Debian` | nom de la distribution (`wsl.exe -l`) |
| `WSL_USER` | `<wsl_user>` | compte Linux |
| `WIN_USER` | `<windows_user>` | compte Windows |
| `WIN_HOME` | `/mnt/c/Users/${WIN_USER}` | profil Windows vu depuis WSL |
| `DEV_DIR` | `/mnt/c/DEV` | dossier des outils et dépôts côté Windows |
| `WIN_GIT` | `${DEV_DIR}/Git/cmd/git.exe` | Git for Windows |
| `GIT_NAME`, `GIT_EMAIL` | `<Prénom NOM>`, `<id>+<login>@users.noreply.github.com` | identité Git. L'adresse noreply de GitHub (Settings > Emails) évite d'exposer l'e-mail personnel dans les commits publics, et GitHub la considère comme vérifiée. |
| `GITHUB_LOGIN` | `<github_login>` | compte GitHub |
| `SSH_DIR` | `${WIN_HOME}/.ssh` | clés SSH partagées Windows / WSL |
| `SSH_KEY` | `${SSH_DIR}/<login>_p384` | clé d'authentification GitHub et de signature Git |
| `KP_DB`, `KP_KEYFILE` | `${WIN_HOME}/OneDrive/.security/<base>.kdbx` / `.key` | base KeePass et fichier clé |
| `KP_TIMEOUT` | `28800` | durée de déverrouillage de `kp-unlock`, en secondes |
| `GPG_BIN_DIR` | `${DEV_DIR}/GnuPG/bin` | GnuPG qui détient les clés GPG (`gpg-unlock`) ; vide = GnuPG de WSL |

Le `.env` ne contient **aucun secret**. Passphrases et tokens sont uniquement dans la base
KeePass.

Pour un chemin vu depuis Windows, remplacer `/mnt/c/` par `C:/`, par exemple
`C:/Users/<windows_user>/.ssh`.

## Consignes pour les agents

- Charger le `.env` avant toute commande (`set -a; . ./.env; set +a`). S'il est absent,
  le créer depuis `.env.example` en demandant les valeurs à l'utilisateur.
- Les étapes sont idempotentes : on peut les relancer sans risque. Après chacune, lancer
  sa commande de contrôle.
- N'écrire aucun secret (mot de passe, passphrase, token) dans un fichier du dépôt ni
  dans le `.env`. Un secret ne va que dans KeePass. Pour le lire, utiliser
  `kp get <entrée>` une fois la base déverrouillée.
- Vérifier le SHA256 de chaque binaire téléchargé avant de l'installer.
- Si un fichier temporaire contient un secret (par exemple un export XML KeePass), le
  créer en `umask 077` dans un dossier privé et l'effacer avec `shred -u`.
- Une modification du compte GitHub (ajout de clé, création de dépôt) doit d'abord être
  validée par l'utilisateur.

## 1. Sudo sans mot de passe

Le but est que `sudo` ne demande jamais de mot de passe à `${WSL_USER}`, pour que les
scripts et agents ne restent pas bloqués sur une invite.

Sur WSL, root n'a souvent pas de mot de passe utilisable : `su` répond alors
`Authentication failure`. On passe donc par Windows, qui ouvre un shell root dans la
distribution sans mot de passe :

```bash
wsl.exe -d "$WSL_DISTRO" -u root -e sh -c "echo '$WSL_USER ALL=(ALL:ALL) NOPASSWD: ALL' > /etc/sudoers.d/90-$WSL_USER && chmod 0440 /etc/sudoers.d/90-$WSL_USER && visudo -cf /etc/sudoers.d/90-$WSL_USER"
```

Contrôle : `sudo -n true && echo SUDO_OK`

Lancé depuis WSL, `wsl.exe` peut afficher des messages `Failed to translate 'X:\...'`.
Ils concernent les chemins Windows du PATH et peuvent être ignorés.

## 2. Droits Unix sur les disques Windows (`/etc/wsl.conf`)

Sans l'option `metadata`, tous les fichiers de `C:` apparaissent en 0777 dans WSL. `ssh`
refuse alors les clés privées (« UNPROTECTED PRIVATE KEY FILE »).

```bash
sudo cp /etc/wsl.conf /etc/wsl.conf.bak 2>/dev/null || true
grep -q '^\[automount\]' /etc/wsl.conf 2>/dev/null || \
  printf '\n[automount]\nenabled=true\noptions="metadata,umask=22,fmask=11"\n' | sudo tee -a /etc/wsl.conf >/dev/null
```

L'option ne s'applique qu'après un redémarrage : lancer `wsl --shutdown` dans PowerShell,
puis rouvrir le terminal.

Pour changer des droits avant ce redémarrage, sans couper la session, on peut monter une
seconde vue de `C:` avec metadata. Les droits sont écrits sur NTFS et restent valables
après le redémarrage :

```bash
sudo mkdir -p /mnt/cmeta && sudo mount -t drvfs 'C:' /mnt/cmeta -o metadata,uid=$(id -u),gid=$(id -g),umask=22,fmask=11
# ... chmod sur /mnt/cmeta/... ...
sudo umount /mnt/cmeta && sudo rmdir /mnt/cmeta
```

Contrôle : `mount | grep ' /mnt/c ' | grep -o metadata`

## 3. Paquets système

```bash
sudo apt-get update
sudo DEBIAN_FRONTEND=noninteractive apt-get install -y \
  git glab keepassxc python3-venv python3-pip curl wget gnupg ca-certificates unzip jq \
  keychain keyutils putty-tools
```

| Paquet | Usage |
|---|---|
| `glab` | CLI GitLab, directement dans les dépôts Debian 13 |
| `keepassxc` | interface graphique (via WSLg) et `keepassxc-cli` |
| `keychain` | un seul agent SSH partagé par tous les shells |
| `keyutils` | `keyctl`, trousseau noyau utilisé par `kp-unlock` |
| `putty-tools` | `puttygen`, pour contrôler et convertir les clés `.ppk` |

Contrôle : `git --version; glab --version; keepassxc-cli --version; keychain --version`

## 4. OpenTofu (+ commande `terraform`)

OpenTofu n'est pas dans les dépôts Debian. On ajoute son dépôt APT officiel, ce qui
permet de le mettre à jour avec `apt upgrade` :

```bash
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://get.opentofu.org/opentofu.gpg | sudo tee /etc/apt/keyrings/opentofu.gpg >/dev/null
curl -fsSL https://packages.opentofu.org/opentofu/tofu/gpgkey \
  | sudo gpg --no-tty --batch --yes --dearmor -o /etc/apt/keyrings/opentofu-repo.gpg
sudo chmod a+r /etc/apt/keyrings/opentofu.gpg /etc/apt/keyrings/opentofu-repo.gpg
echo "deb [signed-by=/etc/apt/keyrings/opentofu.gpg,/etc/apt/keyrings/opentofu-repo.gpg] https://packages.opentofu.org/opentofu/tofu/any/ any main
deb-src [signed-by=/etc/apt/keyrings/opentofu.gpg,/etc/apt/keyrings/opentofu-repo.gpg] https://packages.opentofu.org/opentofu/tofu/any/ any main" \
  | sudo tee /etc/apt/sources.list.d/opentofu.list >/dev/null
sudo apt-get update && sudo apt-get install -y tofu

# Compatibilité : la commande standard `terraform` lance `tofu`
sudo ln -sfn /usr/bin/tofu /usr/local/bin/terraform
```

On utilise un lien symbolique plutôt qu'un alias bash pour que `terraform` fonctionne
aussi dans les scripts, les Makefiles et la CI.

Contrôle : `tofu version; terraform version` (les deux affichent `OpenTofu v…`)

## 5. Venv `tools` : CLI OpenStack et SDK OVH

```bash
python3 -m venv ~/.venvs/tools
~/.venvs/tools/bin/pip install --upgrade pip
~/.venvs/tools/bin/pip install \
  python-openstackclient python-octaviaclient python-designateclient \
  python-heatclient python-swiftclient python-barbicanclient ovh
```

`python-openstackclient` fournit la commande `openstack`. Les autres clients ajoutent les
sous-commandes load balancer, DNS, stacks, object storage et secrets. `ovh` est le SDK
Python de l'API OVHcloud, pour les scripts.

Contrôle : `~/.venvs/tools/bin/openstack --version`

## 6. Binaires `ovhcloud` et `bao` (+ `ovh`, `vault`)

La CLI OVHcloud et OpenBao sont des binaires Go. On les télécharge depuis leurs releases
GitHub, on vérifie leur SHA256 par rapport au digest publié par GitHub, puis on les place
dans le venv :

```bash
set -e
BIN=~/.venvs/tools/bin; WORK=$(mktemp -d)

# get <dépôt> <regex de l'asset> <fichier local> : télécharge la dernière release et vérifie son SHA256
get() {
  local repo=$1 pattern=$2 out=$3 json name url digest
  json=$(curl -fsSL "https://api.github.com/repos/$repo/releases/latest")
  name=$(echo "$json" | jq -r --arg p "$pattern" '.assets[].name | select(test($p))' | head -1)
  url=$(echo "$json"  | jq -r --arg n "$name" '.assets[] | select(.name==$n) | .browser_download_url')
  digest=$(echo "$json" | jq -r --arg n "$name" '.assets[] | select(.name==$n) | .digest')
  curl -fsSL -o "$WORK/$out" "$url"
  [ "$digest" = "sha256:$(sha256sum "$WORK/$out" | cut -d' ' -f1)" ] || { echo "SHA256 INVALIDE pour $name"; exit 1; }
  echo "$name : OK"
}
get ovh/ovhcloud-cli '^ovhcloud-cli_Linux_x86_64\.tar\.gz$' ovh.tgz
get openbao/openbao  '^openbao_.*_linux_amd64\.tar\.gz$'    bao.tgz

mkdir -p "$WORK/ovh" "$WORK/bao"
tar -xzf "$WORK/ovh.tgz" -C "$WORK/ovh"; tar -xzf "$WORK/bao.tgz" -C "$WORK/bao"
install -m 0755 "$WORK/ovh/ovhcloud" "$BIN/ovhcloud"; ln -sf ovhcloud "$BIN/ovh"
install -m 0755 "$WORK/bao/bao" "$BIN/bao";           ln -sf bao "$BIN/vault"
rm -rf "$WORK"
```

`vault` est un lien vers `bao`, par compatibilité, comme `terraform` (section 4).
`bao` reconnaît aussi les variables `VAULT_ADDR` et `VAULT_TOKEN`. Ces binaires ne se
mettent pas à jour automatiquement : pour passer à une nouvelle version, relancer ce bloc.

Contrôle : `ovh version; bao version; vault version`

## 7. `~/.bashrc`

Ajouter ceci à la fin, une seule fois :

```bash
# Venv "tools" : openstack, ovhcloud/ovh, bao/vault
alias tools='source ~/.venvs/tools/bin/activate'
[ -z "$VIRTUAL_ENV" ] && [ -f ~/.venvs/tools/bin/activate ] && source ~/.venvs/tools/bin/activate

case ":$PATH:" in *":$HOME/.local/bin:"*) ;; *) PATH="$HOME/.local/bin:$PATH" ;; esac

# Agent SSH partagé entre les shells : lancer kp-unlock une fois par démarrage de WSL
# (déverrouille KeePass puis charge les clés SSH via ssh-unlock)
eval "$(keychain --eval --quiet --noask)"
```

## 8. Clés SSH

Les clés sont rangées dans `${SSH_DIR}`, côté Windows, pour être partagées avec WSL. Une
paire nommée `<login>_<courbe>` (ici ECDSA P-256 et P-384) existe dans tous ces formats :

| Fichier | Contenu | Droits |
|---|---|---|
| `<nom>` | clé privée OpenSSH chiffrée | 600 |
| `<nom>.ppk` | clé privée PuTTY v3 (AES-256, Argon2id) | 600 |
| `<nom>.key` | clé privée PEM OpenSSL, PKCS#8 chiffrée (`BEGIN ENCRYPTED PRIVATE KEY`) | 600 |
| `<nom>.pem` | clé publique PEM OpenSSL (`BEGIN PUBLIC KEY`) | 644 |
| `<nom>.pub` | clé publique OpenSSH (une ligne, terminée par un retour à la ligne) | 644 |
| `<nom>.ssh2` | clé publique SSH2 / RFC 4716 (`BEGIN SSH2 PUBLIC KEY`) | 644 |

La clé privée et la clé publique ne sont volontairement **pas** dans le même `.pem`. Le
jour où on enverrait ce fichier pour transmettre la clé publique, la clé privée partirait
avec. La clé publique se recalcule toujours depuis la privée
(`openssl pkey -in <nom>.key -pubout`).

Générer les formats dérivés et corriger les fichiers. Ces commandes demandent la
passphrase, sauf si la variable `PP` est définie :

```bash
cd "$SSH_DIR"
for k in <nom1> <nom2>; do
  [ -n "$(tail -c1 $k.pub)" ] && echo >> $k.pub                 # retour à la ligne final
  install -m 600 $k $k.key && ssh-keygen -q -p -m PKCS8 -P "$PP" -N "$PP" -f $k.key   # privée PEM
  ssh-keygen -e -m PKCS8 -f $k.pub > $k.pem                       # publique PEM
  ssh-keygen -e -m RFC4716 -f $k.pub > $k.ssh2                    # publique SSH2
done
chmod 700 .; chmod 600 <nom1> <nom2> *.key *.ppk; chmod 644 *.pub *.pem *.ssh2
```

Contrôles :
- passphrase OpenSSH : `ssh-keygen -y -f <nom>` ;
- PPK : `puttygen <nom>.ppk -O public-openssh` ;
- PEM : `openssl pkey -in <nom>.key -pubout | diff - <nom>.pem` ;
- empreinte : `ssh-keygen -lf <nom>.pub`.

## 9. Base KeePass et commandes `kp`

### Structure de la base

La base `${KP_DB}` s'ouvre avec un mot de passe **et** le fichier clé `${KP_KEYFILE}`.

| Entrée | UserName | Password | Attributs |
|---|---|---|---|
| `SSH/<courbe>` | `<login>` | passphrase de la clé | `path` (clé privée), `path_pub`, `path_ppk`, `path_key`, `path_pem`, `path_ssh2`, `fingerprint` |
| `GIT/github` | `${GITHUB_LOGIN}` | token GitHub | `mail`, `name`, `login`, `id`, `profile`, `signing_key` |
| `GPG/<nom>` | empreinte de la clé GPG | passphrase de la clé | aucun |

`ssh-unlock` charge toutes les entrées du groupe `SSH/` qui ont un attribut `path`.

Pour une nouvelle clé SSH, il suffit donc d'ajouter une entrée de ce type.

`gpg-unlock` charge toutes les entrées du groupe `GPG/` : il retrouve les sous-clés
secrètes de l'empreinte (UserName) et donne la passphrase à `gpg-preset-passphrase`
pour chacune, sur l'entrée standard. Pour une nouvelle clé GPG :

```bash
kp mkdir GPG                                   # une seule fois
kp-put GPG/<nom>                               # passphrase sur l'entrée standard
kp edit -u <empreinte> GPG/<nom>               # gpg --list-secret-keys --with-colons
```

Le gpg-agent concerné (celui de `${GPG_BIN_DIR}`, ou de WSL) doit accepter les
passphrases pré-chargées : ajouter `allow-preset-passphrase` à son `gpg-agent.conf`
(Windows : `%APPDATA%\gnupg\gpg-agent.conf`), puis `gpgconf --reload gpg-agent`.
Une passphrase pré-chargée reste dans l'agent jusqu'à `kp-lock` (ou au redémarrage de
l'agent) : elle n'expire pas avec `KP_TIMEOUT`.

### Création

```bash
keepassxc-cli db-create -p --set-key-file "$KP_KEYFILE" "$KP_DB"   # demande le mot de passe deux fois
chmod 600 "$KP_DB" "$KP_KEYFILE"
```

`keepassxc-cli add` sait renseigner UserName et Password, mais pas les attributs
personnalisés. Deux façons de les ajouter :

- **À la main :** dans KeePassXC, onglet *Avancé* de l'entrée.
- **En script :** exporter la base en XML
  (`keepassxc-cli export -f xml -k "$KP_KEYFILE" "$KP_DB"`), ajouter les éléments
  `<String><Key>…</Key><Value>…</Value></String>`, puis réimporter avec
  `keepassxc-cli import -p --set-key-file "$KP_KEYFILE" export.xml nouvelle.kdbx`. Le
  fichier clé existant est réutilisé. Remplacer ensuite l'ancienne base. L'export XML
  contient les secrets en clair : le faire en `umask 077` dans un dossier privé, puis
  `shred -u`.

**Ne pas utiliser** `pykeepass` 4.2.0 pour écrire dans une base créée par
KeePassXC 2.7 : la base devient illisible (« Header doesn't match hash »).

Recommandations :
- passer la dérivation de clé en Argon2id (KDBX 4) : dans KeePassXC, menu Base de
  données > Sécurité ;
- ne pas laisser durablement le fichier clé dans le même dossier synchronisé que la base.

### Commandes du dépôt

Installer les commandes de `bin/` dans `~/.local/bin` (liens symboliques). Elles
retrouvent le `.env` du dépôt en suivant ces liens :

```bash
bin/install-links
```

| Commande | Effet |
|---|---|
| `kp-unlock` | demande le mot de passe KeePass, le garde **en mémoire uniquement** (trousseau noyau `keyctl`, lisible par le seul compte utilisateur) pendant `KP_TIMEOUT`, puis lance `ssh-unlock` et `gpg-unlock`. `KP_NO_SSH=1` ou `KP_NO_GPG=1` désactivent l'une de ces étapes. |
| `kp <cmd> …` | n'importe quelle commande `keepassxc-cli` sans ressaisir le mot de passe, par exemple `kp ls -R` |
| `kp get <entrée> [attribut]` | lit un mot de passe ou un attribut, par exemple `kp get GIT/github` ou `kp get SSH/p384 path` |
| `kp-lock` | verrouille la base et fait oublier les passphrases GPG à gpg-agent. Les clés SSH restent dans l'agent (`keychain --clear` pour les retirer). |
| `ssh-unlock` | charge les clés SSH dans l'agent `keychain` : sans rien demander si la base est déverrouillée, sinon en demandant la passphrase de `${SSH_KEY}` |
| `gpg-unlock` | pré-charge dans gpg-agent la passphrase des clés du groupe `GPG/` (base déverrouillée requise). `gpg-unlock --forget` recharge l'agent, ce qui vide son cache. |

**Au quotidien, il suffit d'un `kp-unlock` par démarrage de WSL.**

Contrôle : `kp-unlock && kp ls -R && ssh-add -l && kp-lock`

Contrôle GPG (signature sans saisie, pinentry désactivé) :

```bash
kp-unlock && echo t | "$GPG_BIN_DIR/gpg.exe" --batch --pinentry-mode cancel -u <empreinte> --clearsign >/dev/null && echo OK
```

## 10. GitHub : authentification SSH

Sur GitHub, une clé SSH est enregistrée **deux fois**, une fois par usage : *Authentication
key* (pour `git push` et `pull`) et *Signing key* (pour le badge « Verified »). Avec le
token stocké dans KeePass (`kp-unlock` d'abord) :

```bash
TK=$(kp get GIT/github); PUB=$(cut -d' ' -f1,2 "$SSH_KEY.pub")
for ep in keys ssh_signing_keys; do
  curl -fsS -X POST -H "Authorization: Bearer $TK" -H "Accept: application/vnd.github+json" \
    "https://api.github.com/user/$ep" -d "$(jq -n --arg k "$PUB" --arg t "$(basename "$SSH_KEY")" '{title:$t,key:$k}')" | jq '{id,title}'
done; unset TK
```

On peut aussi le faire à la main : Settings > SSH and GPG keys > New SSH key, avec le
type *Authentication* puis *Signing*.

Configurer SSH pour `github.com` des deux côtés, avec les empreintes d'hôte prises dans
l'API officielle de GitHub (pas d'acceptation à l'aveugle) :

```bash
KH=$(curl -fsS https://api.github.com/meta | jq -r '.ssh_keys[] | "github.com " + .')
# WSL
mkdir -p ~/.ssh && chmod 700 ~/.ssh; ssh-keygen -R github.com 2>/dev/null; echo "$KH" >> ~/.ssh/known_hosts
grep -q '^Host github.com' ~/.ssh/config 2>/dev/null || printf 'Host github.com\n    HostName github.com\n    User git\n    IdentityFile %s\n    IdentitiesOnly yes\n    AddKeysToAgent yes\n' "$SSH_KEY" >> ~/.ssh/config
chmod 600 ~/.ssh/config
# Windows (OpenSSH Windows lit %USERPROFILE%\.ssh\config et known_hosts)
WKEY="C:${SSH_KEY#/mnt/c}"
grep -q '^github.com ' "$SSH_DIR/known_hosts" 2>/dev/null || echo "$KH" >> "$SSH_DIR/known_hosts"
grep -q '^Host github.com' "$SSH_DIR/config" 2>/dev/null || printf 'Host github.com\r\n    HostName github.com\r\n    User git\r\n    IdentityFile %s\r\n    IdentitiesOnly yes\r\n    AddKeysToAgent yes\r\n' "$WKEY" >> "$SSH_DIR/config"
```

Agent SSH Windows. Le service est désactivé par défaut. Dans un PowerShell
**administrateur** :

```powershell
Set-Service ssh-agent -StartupType Automatic; Start-Service ssh-agent
```

Puis, dans un terminal normal : `ssh-add C:\Users\<windows_user>\.ssh\<nom>`. La clé
reste chargée, même après un redémarrage.

Contrôle (WSL et Windows) : `ssh -T git@github.com` doit répondre `Hi <login>!`. Sous
Windows, utiliser `C:\Windows\System32\OpenSSH\ssh.exe`.

## 11. Git : identité et signature SSH des commits et tags

Fichier des signataires de confiance, partagé par Windows et WSL, pour que
`git log --show-signature` valide les signatures localement :

```bash
f="$SSH_DIR/allowed_signers"
grep -q "^$GIT_EMAIL " "$f" 2>/dev/null || printf '%s namespaces="git" %s\n' "$GIT_EMAIL" "$(cut -d' ' -f1,2 "$SSH_KEY.pub")" >> "$f"
```

En cas de changement d'adresse, ajouter une ligne plutôt que de remplacer l'ancienne :
les anciens commits restent ainsi vérifiables localement.

WSL :

```bash
git config --global user.name  "$GIT_NAME"
git config --global user.email "$GIT_EMAIL"
git config --global gpg.format ssh
git config --global user.signingkey "$SSH_KEY.pub"
git config --global gpg.ssh.allowedSignersFile "$SSH_DIR/allowed_signers"
git config --global commit.gpgsign true
git config --global tag.gpgSign true
git config --global init.defaultBranch main
```

Windows. Même configuration, mais avec des chemins `C:/` et l'OpenSSH de Windows, qui
utilise l'agent Windows :

```bash
W="C:${SSH_DIR#/mnt/c}"
"$WIN_GIT" config --global user.name  "$GIT_NAME"
"$WIN_GIT" config --global user.email "$GIT_EMAIL"
"$WIN_GIT" config --global gpg.format ssh
"$WIN_GIT" config --global user.signingkey "$W/$(basename "$SSH_KEY").pub"
"$WIN_GIT" config --global gpg.ssh.program "C:/Windows/System32/OpenSSH/ssh-keygen.exe"
"$WIN_GIT" config --global gpg.ssh.allowedSignersFile "$W/allowed_signers"
"$WIN_GIT" config --global core.sshCommand "C:/Windows/System32/OpenSSH/ssh.exe"
"$WIN_GIT" config --global commit.gpgsign true
"$WIN_GIT" config --global tag.gpgSign true
"$WIN_GIT" config --global init.defaultBranch main
```

Pourquoi SSH plutôt que GPG : on réutilise une clé déjà acceptée par GitHub, avec un
agent unique de chaque côté. Faire appeler `gpg.exe` de Windows par le Git de WSL casse
la vérification, car Git lui passe des chemins `/tmp/...` qu'un programme Windows ne sait
pas lire.

Contrôle, dans un dépôt jetable :

```bash
cd "$(mktemp -d)" && git init -q && echo t > f && git add f && git commit -qm t && git tag -m v0 v0
git verify-commit HEAD && git verify-tag v0     # Good "git" signature for <email> …
```

## 12. Commandes de compatibilité

| Commande | Lance | Emplacement |
|---|---|---|
| `terraform` | `tofu` | `/usr/local/bin/terraform` |
| `vault` | `bao` | `~/.venvs/tools/bin/vault` |
| `ovh` | `ovhcloud` | `~/.venvs/tools/bin/ovh` |

## 13. Fichiers d'instructions IA (liens symboliques)

Chaque outil IA lit son propre fichier d'instructions. Les autres noms sont des liens
symboliques git (mode `120000`) vers `AGENTS.md` :

```bash
for f in CLAUDE.md GEMINI.md DESIGN.md SKILL.md .cursorrules .windsurfrules; do ln -sfn AGENTS.md "$f"; done
mkdir -p .github && ln -sfn ../AGENTS.md .github/copilot-instructions.md
```

Ces liens fonctionnent tels quels sous Linux, sur macOS et sur GitHub.

Sous Windows, il faut activer le **mode développeur** (Paramètres > Système > Pour les
développeurs) pour que des liens lisibles par Windows soient créés : par `ln -s` depuis
WSL, ou par `git clone` avec `core.symlinks=true`. Sans lui :
- un `ln -s` lancé depuis WSL sur `C:` crée un lien que seul WSL sait lire ;
- un clone Windows donne des fichiers texte contenant `AGENTS.md`.

Les outils Windows (Copilot, Cursor, Windsurf) lisent de toute façon `AGENTS.md`
directement.

## 14. Vérification finale

Dans un nouveau terminal :

```bash
sudo -n true && echo SUDO_OK
git --version; glab --version; tofu version; terraform version; keepassxc-cli --version
which openstack ovh bao vault          # doivent pointer vers ~/.venvs/tools/bin
openstack --version; ovh version; bao version
kp-unlock                              # base KeePass + clés SSH
ssh-add -l; ssh -T git@github.com      # Hi <login>!
```

Versions obtenues lors de la première installation (novembre 2026) :

| Outil | Version | Source |
|---|---|---|
| git | 2.47.3 | apt Debian |
| glab | 1.53.0 | apt Debian |
| tofu (+ `terraform`) | 1.13.9 | dépôt APT OpenTofu |
| keepassxc | 2.7.10 | apt Debian |
| keychain | 2.8.5 | apt Debian |
| openstack | 10.5.0 | pip (venv `tools`) |
| ovhcloud / ovh | 0.17.2 | release GitHub `ovh/ovhcloud-cli` |
| bao (+ `vault`) | 2.7.3 | release GitHub `openbao/openbao` |
