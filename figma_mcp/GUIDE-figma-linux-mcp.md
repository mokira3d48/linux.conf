# Installer Figma sur Linux et le connecter à Claude Code (MCP)

Mis à jour le 2 décembre 2026.

## Ce que nous allons construire

À la fin de ce guide, Figma tournera sur ton ordinateur Linux, et Claude Code pourra lire et modifier tes fichiers Figma à ta demande. Il faut pour cela relier quatre pièces, de gauche à droite sur le schéma.

```
          stdio            WebSocket, port 1994      API des plugins
┌─────────────┐     ┌──────────────────┐     ┌──────────────────┐     ┌─────────────┐
│ Claude Code │◄───►│  figma-mcp-go    │◄───►│  Plugin Figma    │────►│ Ton fichier │
│ l'assistant │     │  le serveur MCP  │     │ dans Figma Linux │     │  le design  │
└──────┬──────┘     └──────────────────┘     └──────────────────┘     └──────▲──────┘
       ┆                                                                     ┆
       ┆            ┌──────────────────┐          par internet               ┆
       └┄┄┄┄┄┄┄┄┄┄┄►│   MCP officiel   │┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┘
                    │ de Figma (option)│
                    └──────────────────┘
   Les pièces et leurs liaisons · le chemin en pointillés est facultatif
```

Claude Code envoie ses demandes au serveur figma-mcp-go, qui les transmet au plugin ouvert dans Figma ; le plugin modifie alors ton fichier. Le chemin en pointillés, en bas, est le serveur officiel de Figma, que tu peux ajouter en plus.

Voici les quelques mots nouveaux du guide :

- **MCP** (Model Context Protocol) est une façon standard de brancher un outil sur un assistant comme Claude. C'est un peu comme une prise électrique : tout appareil qui a la bonne prise peut se brancher.
- Un **serveur MCP** est le petit programme qui offre ces outils à Claude, par exemple « lire une page » ou « créer un rectangle ».
- Un **plugin Figma** est une extension qui s'exécute à l'intérieur de Figma et a le droit de modifier le fichier ouvert.
- Le **terminal** est la fenêtre où l'on tape des commandes. Chaque bloc de code gris de ce guide se copie dans le terminal.

## Ce qu'il faut avant de commencer

Tu as besoin d'un ordinateur Linux 64 bits, d'une connexion internet et d'un compte Figma. Tout s'installe dans ton dossier personnel, donc aucun mot de passe administrateur (`sudo`) n'est nécessaire.

| Élément | Pourquoi | Comment vérifier |
| --- | --- | --- |
| Linux 64 bits (x86_64) | Figma Linux et Go sont fournis pour ce type de processeur. | `uname -m` doit afficher `x86_64`. |
| Environ 1,5 Go d'espace libre | Figma, Go et Node prennent de la place, surtout pendant la compilation. | `df -h ~` montre l'espace libre. |
| `curl`, `git`, `unzip`, `tar`, `python3` | Ce sont les outils qui téléchargent et décompressent les fichiers. | `which curl git unzip tar python3` doit afficher cinq chemins. |
| Un compte Figma | Figma Linux ouvre le site figma.com et te demande de te connecter. | Va sur figma.com et connecte-toi une fois. |
| Claude Code | C'est l'assistant qui utilisera Figma. | `claude --version` doit répondre. |

Si un outil manque, installe-le avec le gestionnaire de paquets de ta distribution. Par exemple, sur Ubuntu : `sudo apt install curl git unzip`.

Dans tout le guide, le signe `~` veut dire « mon dossier personnel », par exemple `/home/marie`. Les commandes se tapent dans un terminal, ligne par ligne.

## Étape 1 : installer Figma Linux

Figma ne publie pas d'application officielle pour Linux. Nous utilisons donc **Figma Linux**, un client libre et non officiel qui affiche le vrai site figma.com dans une fenêtre d'application. Ce guide a été testé avec la version 0.11.5.

1. Crée un dossier de téléchargement temporaire, puis télécharge l'archive zip :

```bash
mkdir -p ~/Téléchargements/figma-tmp && cd ~/Téléchargements/figma-tmp
curl -L -o figma-linux.zip \
  https://github.com/Figma-Linux/figma-linux/releases/download/v0.11.5/figma-linux_0.11.5_linux_amd64.zip
```

2. Décompresse l'archive dans `~/.local/opt/figma-linux`. Ce dossier est l'endroit habituel pour ranger une application installée à la main :

```bash
mkdir -p ~/.local/opt/figma-linux
unzip -q -o figma-linux.zip -d ~/.local/opt/figma-linux
rm figma-linux.zip
```

3. Lance Figma une première fois pour vérifier qu'il démarre :

```bash
~/.local/opt/figma-linux/figma-linux --no-sandbox
```

L'option `--no-sandbox` désactive le « bac à sable » de Chromium, le moteur de navigateur caché dans l'application. Sans elle, Figma refuse souvent de démarrer quand il n'est pas installé par un administrateur, car le bac à sable demande des droits spéciaux. Avec elle, Figma démarre normalement.

4. Dans la fenêtre qui s'ouvre, clique sur **Log in** et connecte-toi à ton compte Figma.

Pour une version plus récente, ouvre la [page des versions de Figma Linux](https://github.com/Figma-Linux/figma-linux/releases) et prends le fichier qui finit par `linux_amd64.zip`.

## Étape 2 : créer la commande `figma` et le lanceur avec le logo

Taper la longue commande de l'étape 1 à chaque fois est pénible. Nous créons donc trois choses : une commande courte, le logo dans le thème du système, et un **lanceur**. Un lanceur est un petit fichier `.desktop` qui fait apparaître une application dans le menu, avec son nom et son icône.

1. Crée la commande courte `figma`. Le dossier `~/.local/bin` est déjà lu par le terminal sur la plupart des distributions :

```bash
mkdir -p ~/.local/bin
cat > ~/.local/bin/figma <<'EOF'
#!/usr/bin/env bash
# Start Figma Linux without the Chromium sandbox.
exec "$HOME/.local/opt/figma-linux/figma-linux" --no-sandbox "$@"
EOF
chmod +x ~/.local/bin/figma
```

2. Copie le logo dans toutes ses tailles. Le système choisira la bonne taille pour le menu, le dock et le Bureau :

```bash
SRC=~/.local/opt/figma-linux/icons
for s in 24 36 48 64 72 96 128 192 256 384 512; do
  install -Dm644 "$SRC/${s}x${s}.png" ~/.local/share/icons/hicolor/${s}x${s}/apps/figma-linux.png
done
install -Dm644 "$SRC/scalable.svg" ~/.local/share/icons/hicolor/scalable/apps/figma-linux.svg
gtk-update-icon-cache -f -t ~/.local/share/icons/hicolor 2>/dev/null || true
```

3. Écris le lanceur. La ligne `Exec` dit quelle commande lancer, et la ligne `Icon` dit quel logo afficher :

```bash
mkdir -p ~/.local/share/applications
cat > ~/.local/share/applications/figma-linux.desktop <<EOF
[Desktop Entry]
Type=Application
Version=1.0
Name=Figma
GenericName=Design tool
Comment=Unofficial Figma desktop client
Exec=$HOME/.local/bin/figma %U
TryExec=$HOME/.local/opt/figma-linux/figma-linux
Icon=figma-linux
Terminal=false
Categories=Graphics;
Keywords=figma;design;ui;ux;
MimeType=x-scheme-handler/figma;
StartupNotify=true
StartupWMClass=figma-linux
EOF
chmod +x ~/.local/share/applications/figma-linux.desktop
```

4. Fais connaître le lanceur au système. La dernière ligne permet aux liens `figma://` du navigateur de s'ouvrir dans Figma :

```bash
desktop-file-validate ~/.local/share/applications/figma-linux.desktop
update-desktop-database ~/.local/share/applications
xdg-mime default figma-linux.desktop x-scheme-handler/figma
```

5. Si tu veux aussi l'icône sur le Bureau, copie le lanceur et autorise-le :

```bash
cp ~/.local/share/applications/figma-linux.desktop ~/Desktop/
gio set ~/Desktop/figma-linux.desktop metadata::trusted true
```

Sur un système en français, le Bureau s'appelle peut-être `~/Bureau` au lieu de `~/Desktop`. Ensuite, tu peux ouvrir Figma depuis le menu, depuis le Bureau, ou en tapant simplement `figma` dans un terminal.

## Étape 3 : installer Go et Node.js

Le pont entre Figma et Claude est un programme que nous allons fabriquer nous-mêmes à partir de son code source. Pour cela, il faut deux outils de construction : **Go**, qui fabrique le serveur, et **Node.js**, qui fabrique le petit plugin qui vit dans Figma. Nous les installons dans `~/.local`, sans toucher au reste du système.

Si `go version` et `node --version` répondent déjà dans ton terminal, tu peux passer à l'étape 4.

1. Installe Go. Le script choisit la dernière version stable et vérifie que le fichier téléchargé n'est pas abîmé, grâce à son empreinte SHA-256 :

```bash
cd ~/Téléchargements/figma-tmp
read F SHA < <(curl -s "https://go.dev/dl/?mode=json" | python3 -c "
import json,sys
r=json.load(sys.stdin)[0]
for f in r['files']:
  if f['os']=='linux' and f['arch']=='amd64' and f['kind']=='archive': print(f['filename'], f['sha256'])")
curl -sSL -o "$F" "https://go.dev/dl/$F"
echo "$SHA  $F" | sha256sum -c -
tar -C ~/.local -xzf "$F" && rm "$F"
```

2. Installe Node.js 22, de la même façon :

```bash
B=https://nodejs.org/dist/latest-v22.x
F=$(curl -s $B/SHASUMS256.txt | awk '/linux-x64.tar.xz$/{print $2}')
SHA=$(curl -s $B/SHASUMS256.txt | awk '/linux-x64.tar.xz$/{print $1}')
curl -sSL -o "$F" "$B/$F"
echo "$SHA  $F" | sha256sum -c -
mkdir -p ~/.local/node && tar -C ~/.local/node --strip-components=1 -xJf "$F" && rm "$F"
```

3. Ajoute les deux outils au chemin de recherche du terminal, puis vérifie :

```bash
echo 'export PATH="$HOME/.local/bin:$HOME/.local/go/bin:$HOME/.local/node/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
go version
node --version
```

La ligne `sha256sum -c` doit afficher `OK`. Si elle affiche `FAILED`, le téléchargement est abîmé : supprime le fichier et recommence.

## Étape 4 : fabriquer le serveur figma-mcp-go et son plugin

**figma-mcp-go** est un projet libre qui contient deux pièces : un **serveur MCP**, que Claude Code démarre, et un **plugin Figma**, qui reçoit les ordres du serveur et dessine dans ton fichier. Contrairement au serveur MCP officiel de Figma, il n'a pas de limite d'appels sur le forfait gratuit Starter.

1. Récupère le code source. Le dépôt d'origine est `github.com/vkhanhqui/figma-mcp-go`. Il était inaccessible depuis notre réseau (erreur HTTP 451), donc nous avons utilisé une copie sur Gitee. Essaie d'abord GitHub, puis Gitee en cas d'échec :

```bash
mkdir -p ~/src && cd ~/src
git clone --depth 1 https://github.com/vkhanhqui/figma-mcp-go.git \
  || git clone --depth 1 https://gitee.com/Alimjan2009/figma-mcp-go.git
cd figma-mcp-go
```

2. Compile le serveur. Le résultat est un seul fichier exécutable, rangé dans `~/.local/bin` :

```bash
go build -trimpath -ldflags "-s -w" -o ~/.local/bin/figma-mcp-go ./cmd/figma-mcp-go
figma-mcp-go --help
```

La commande `--help` doit afficher deux options, `-ip` et `-port`. Par défaut, le serveur écoute seulement ta propre machine (`127.0.0.1`) sur le port `1994`.

3. Compile le plugin Figma, puis range-le dans un dossier stable :

```bash
cd plugin
npm install --ignore-scripts --no-audit --no-fund
npm run build
mkdir -p ~/.local/share/figma-mcp-go/plugin
cp manifest.json ~/.local/share/figma-mcp-go/plugin/
rm -rf ~/.local/share/figma-mcp-go/plugin/dist && cp -r dist ~/.local/share/figma-mcp-go/plugin/
```

4. Libère de la place. Les fichiers de construction ne servent plus :

```bash
rm -rf node_modules
go clean -cache
```

**Variante sans compilation.** Le projet est aussi publié sur npm. Tu peux sauter les points 1 et 2 et laisser Claude Code lancer `npx -y @vkhanhqui/figma-mcp-go@latest` (voir l'étape 6). Il te faut quand même les fichiers du plugin du point 3.

**Option avancée : l'outil `run_script`.** Sur cette machine, le serveur a été modifié pour ajouter un outil `run_script`, qui exécute un petit programme JavaScript directement dans Figma. La modification ajoute aussi un jeton secret, rangé dans `~/.config/figma-mcp-go/token`, et refuse les connexions venant de sites inconnus. Le patch est gardé dans `~/.local/share/figma-mcp-go/local-changes.patch`, et les nouveaux fichiers dans `~/.local/share/figma-mcp-go/local-src/`. Pour le réappliquer sur un code source neuf, place-toi dans le dossier `figma-mcp-go` avant le point 2 :

```bash
git apply ~/.local/share/figma-mcp-go/local-changes.patch
cp ~/.local/share/figma-mcp-go/local-src/token.go ~/.local/share/figma-mcp-go/local-src/tools_write_script.go internal/
cp ~/.local/share/figma-mcp-go/local-src/write-script.ts plugin/src/
```

## Étape 5 : importer le plugin dans Figma

Un plugin « en développement » se charge depuis un fichier `manifest.json` sur ton disque. Figma n'autorise cela que dans l'application de bureau, et pas dans le navigateur. C'est la vraie raison pour laquelle nous avons installé Figma Linux.

1. Ouvre Figma avec la commande `figma`, puis ouvre un fichier de design (ou crée-en un).
2. Clique sur le logo Figma en haut à gauche, puis va dans **Plugins → Development → Import plugin from manifest…**
3. Choisis le fichier `~/.local/share/figma-mcp-go/plugin/manifest.json`. Le dossier `.local` est caché : dans la fenêtre de choix, appuie sur `Ctrl + H` pour voir les dossiers cachés.
4. Lance le plugin avec **Plugins → Development → Figma MCP Go**. Une petite fenêtre s'ouvre et essaie de se connecter à `ws://127.0.0.1:1994`.

L'import ne se fait qu'une fois. En revanche, il faut **relancer le plugin à chaque ouverture de Figma**, et le laisser ouvert pendant que Claude travaille. Si tu fermes sa fenêtre, Claude ne voit plus Figma.

Tant que Claude Code n'a pas démarré le serveur, le plugin affiche qu'il n'est pas connecté. C'est normal : il se reconnecte tout seul dès que le serveur apparaît, à l'étape suivante.

## Étape 6 : déclarer le serveur MCP dans Claude Code

Claude Code doit savoir quel programme lancer pour parler à Figma. On le lui dit une seule fois, avec la commande `claude mcp add`. Le serveur peut être déclaré pour un seul projet ou pour tous tes projets.

| Portée | Option | Où c'est enregistré | Quand la choisir |
| --- | --- | --- | --- |
| Projet | `-s project` | Fichier `.mcp.json` à la racine du projet | Figma ne sert que dans ce projet. |
| Utilisateur | `-s user` | Ta configuration personnelle de Claude Code | Tu veux Figma dans tous tes projets. |

1. Place-toi dans le dossier de ton projet, puis ajoute le serveur. Remplace `-s project` par `-s user` si tu le veux partout :

```bash
cd ~/mon-projet
claude mcp add -s project figma-mcp-go -- "$HOME/.local/bin/figma-mcp-go"
```

Avec la variante npm de l'étape 4, la commande devient :

```bash
claude mcp add -s project figma-mcp-go -- npx -y @vkhanhqui/figma-mcp-go@latest
```

2. Pour un projet, le fichier `.mcp.json` doit maintenant ressembler à ceci. Le chemin doit être complet, car Claude Code ne comprend pas toujours le signe `~` :

```json
{
  "mcpServers": {
    "figma-mcp-go": {
      "type": "stdio",
      "command": "/home/TON_NOM/.local/bin/figma-mcp-go",
      "args": [],
      "env": {}
    }
  }
}
```

3. Quitte Claude Code, puis relance-le dans le dossier du projet. La première fois, il demande s'il peut faire confiance aux serveurs du fichier `.mcp.json` : réponds oui.

Le mot « stdio » veut dire que Claude Code démarre lui-même le serveur et lui parle par l'entrée et la sortie du programme. Tu n'as donc jamais besoin de lancer `figma-mcp-go` à la main : il démarre avec Claude Code et s'arrête avec lui.

## Étape 7 (facultative) : ajouter aussi le serveur MCP officiel de Figma

Figma propose son propre serveur MCP, hébergé sur internet. Il n'a besoin ni de Figma Linux ni du plugin, car il parle directement aux serveurs de Figma. Il sait aussi créer des fichiers et lire des liens figma.com. En revanche, sur le forfait gratuit **Starter**, le nombre d'appels est limité : nous avons atteint cette limite le 1er décembre 2026, et c'est pour cela que nous avons installé figma-mcp-go.

|  | figma-mcp-go (étapes 3 à 6) | MCP officiel de Figma |
| --- | --- | --- |
| Où il tourne | Sur ton ordinateur | Sur les serveurs de Figma |
| Besoin de Figma ouvert | Oui, avec le plugin lancé | Non |
| Limite d'appels | Aucune | Oui, selon ton forfait |
| Connexion | Automatique | Connexion à ton compte Figma dans le navigateur |

La façon la plus simple est d'installer le plugin Figma pour Claude Code. Dans Claude Code, tape `/plugin`, cherche **figma** dans la liste, puis installe-le. Il ajoute le serveur et des guides d'utilisation.

Tu peux aussi ajouter seulement le serveur, puis te connecter :

```bash
claude mcp add --transport http -s user figma https://mcp.figma.com/mcp
```

Ensuite, dans Claude Code, tape `/mcp`, choisis **figma**, puis **Authenticate**. Ton navigateur s'ouvre pour que tu autorises l'accès à ton compte. Les limites exactes sont décrites sur la [page des limites du serveur MCP de Figma](https://developers.figma.com/docs/figma-mcp-server/rate-limits-access/).

Les deux serveurs peuvent cohabiter. Claude choisira l'un ou l'autre selon la tâche, et tu peux lui dire lequel utiliser.

## Étape 8 : vérifier que tout fonctionne

Tout est en place quand Claude peut lire le nom de ton fichier Figma. Fais les vérifications dans cet ordre, car chaque étape dépend de la précédente.

- [ ] Figma s'ouvre avec la commande `figma`, et tu es connecté à ton compte.
- [ ] Un fichier de design est ouvert, et le plugin **Figma MCP Go** est lancé dedans.
- [ ] Dans Claude Code, la commande `/mcp` affiche **figma-mcp-go** avec l'état *connected*.
- [ ] La fenêtre du plugin indique qu'il est connecté au serveur.
- [ ] Tu demandes à Claude : « Liste les pages de mon fichier Figma ouvert. » Il répond avec les vrais noms de tes pages.

Tu peux aussi vérifier dans un terminal que le serveur écoute bien sur le port 1994 pendant que Claude Code tourne :

```bash
ss -ltnp | grep 1994
```

Une ligne avec `127.0.0.1:1994` et `figma-mcp-go` veut dire que le serveur attend le plugin.

## Dépannage

La plupart des pannes viennent d'une pièce qui n'est pas lancée : Figma, le plugin ou Claude Code. Cherche ton symptôme dans le tableau ci-dessous.

| Symptôme | Cause probable | Solution |
| --- | --- | --- |
| Figma ne démarre pas et parle de « sandbox ». | L'option `--no-sandbox` manque. | Lance Figma avec la commande `figma`, ou ajoute `--no-sandbox`. |
| La commande `figma` est introuvable. | `~/.local/bin` n'est pas dans le chemin de recherche. | Refais le point 3 de l'étape 3, puis ouvre un nouveau terminal. |
| Figma n'apparaît pas dans le menu. | Le menu n'a pas relu les lanceurs. | Lance `update-desktop-database ~/.local/share/applications`, puis déconnecte-toi et reconnecte-toi. |
| L'icône du Bureau ne se lance pas. | GNOME bloque les lanceurs non autorisés. | Fais un clic droit sur l'icône, puis choisis « Autoriser le lancement ». |
| Le menu Plugins n'a pas « Import plugin from manifest ». | Tu es dans le navigateur, ou aucun fichier n'est ouvert. | Utilise Figma Linux et ouvre d'abord un fichier de design. |
| `/mcp` affiche *failed* pour figma-mcp-go. | Le chemin dans `.mcp.json` est faux, ou le fichier n'est pas exécutable. | Vérifie le chemin complet, puis lance `chmod +x ~/.local/bin/figma-mcp-go`. |
| Claude dit que Figma n'est pas connecté. | Le plugin est fermé, ou il a été lancé dans un autre fichier. | Relance le plugin dans le fichier sur lequel Claude doit travailler. |
| Le port 1994 est déjà utilisé. | Une autre session de Claude Code a déjà démarré le serveur. | C'est prévu : la seconde session passe par la première. Ferme les sessions en trop si ça bloque. |
| `git clone` sur GitHub renvoie l'erreur 451. | Le dépôt est bloqué depuis ton réseau. | Utilise la copie Gitee de l'étape 4. |
| Le MCP officiel répond qu'une limite est atteinte. | Le quota du forfait Starter est épuisé. | Utilise figma-mcp-go, ou attends que le quota revienne. |
| La compilation échoue avec « no space left on device ». | Le disque est plein. | Libère de la place, puis lance `go clean -cache` et `npm cache clean --force`. |

## Récapitulatif : où se trouve chaque pièce

Tout vit dans ton dossier personnel. Pour désinstaller, il suffit de supprimer les fichiers de ce tableau.

| Pièce | Emplacement | Créée à l'étape |
| --- | --- | --- |
| Application Figma Linux | `~/.local/opt/figma-linux/` | 1 |
| Commande courte `figma` | `~/.local/bin/figma` | 2 |
| Lanceur du menu | `~/.local/share/applications/figma-linux.desktop` | 2 |
| Logos | `~/.local/share/icons/hicolor/*/apps/figma-linux.*` | 2 |
| Go | `~/.local/go/` | 3 |
| Node.js | `~/.local/node/` | 3 |
| Serveur MCP | `~/.local/bin/figma-mcp-go` | 4 |
| Plugin Figma | `~/.local/share/figma-mcp-go/plugin/` | 4 |
| Jeton secret (version modifiée seulement) | `~/.config/figma-mcp-go/token` | 4 |
| Déclaration pour Claude Code | `.mcp.json` dans le projet | 6 |

Au quotidien, il ne reste que trois gestes :

1. Lancer Figma avec `figma`, ou depuis le menu.
2. Ouvrir ton fichier, puis lancer **Plugins → Development → Figma MCP Go**.
3. Lancer `claude` dans le dossier du projet, puis lui demander ce que tu veux dessiner.
