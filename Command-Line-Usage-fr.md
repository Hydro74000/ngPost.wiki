<img align="left" width="80" height="80" src="https://raw.githubusercontent.com/Hydro74000/ngPost/master/src/resources/icons/ngPost.png" alt="ngPost">

# ngPost

Langues: [English](Command-Line-Usage) | Français

## Utilisation en ligne de commande

Cette page est la référence complète de la CLI. Pour des explications guidées, consultez [Configuration](Configuration-fr) et [Historique et reprise](History-and-Resume-fr).

Dans cette page :

- [Syntaxe complète](#utilisation-en-ligne-de-commande)
- [Historique et reprise en CLI](#historique--reprise-cli)
- [Chemin de configuration et migration](#chemin-de-configuration-et-migration-de-lancien-fichier)

<pre>
Syntaxe : ngPost (options)* (-i &lt;fichier ou dossier&gt; | --auto &lt;dossier&gt; | --monitor &lt;dossier&gt;)+
        --help             : aide : affiche la syntaxe
        -v ou --version    : version de l'application
        -c ou --conf       : utilise un fichier de configuration (sinon, ngPost utilise le chemin de configuration utilisateur decrit ci-dessous)
        --disp_progress    : affiche la barre de progression en ligne de commande : NONE (defaut), BAR ou FILES
        -d ou --debug      : affiche des informations supplementaires
        --fulldebug        : affiche toutes les informations de debug
        -l ou --lang       : langue de l'application
        --check            : verifie un fichier nzb (si les articles sont disponibles sur Usenet)
        -q ou --quiet      : mode silencieux (aucune sortie sur stdout)

// historique structure et reprise au niveau des articles (base SQLite)
// toutes les options ci-dessous acceptent les formes _ et - (ex. --history_show ou --history-show)
        --history             : liste l'historique structure des posts (ajouter --json pour une sortie exploitable par script)
        --history_show &lt;id&gt;   : affiche les details d'un post de l'historique
        --history_import_csv &lt;file&gt; : importe un ancien POST_HISTORY csv dans la base
        --regenerate_nzb &lt;id&gt; : regenere un nzb depuis l'historique (utiliser -o pour definir le chemin de sortie)
        --include_password    : inclut le mot de passe d'archive stocke dans la sortie regeneree/affichee
        --post_db &lt;file&gt;      : chemin vers la base SQLite de l'historique structure
        --export_post_info &lt;id&gt; : ecrit la fiche de post d'un post de l'historique (-o fichier, ou stdout)
        --resume_list         : liste les posts partiels ou pouvant etre repris (ajouter --json)
        --resume_check &lt;id&gt;   : affiche l'etat de reprise d'un post
        --resume_post &lt;ids&gt;   : reprend un ou plusieurs ids de posts (separes par des virgules)
        --resume_all          : reprend tous les posts pouvant l'etre
        --resume_abandon &lt;id&gt; : marque un post incomplet comme abandonne (requiert --yes)
        --resume_purge &lt;id&gt;   : purge les donnees techniques de reprise d'un post (requiert --yes)
        --dry_run             : simule une commande de reprise sans poster reellement
        --yes                 : repond oui aux commandes destructives non interactives
        --json                : emet une sortie JSON pour l'utilisation dans des scripts

// post automatise (scan et/ou surveillance)
        --auto             : parcourt un dossier et poste chaque fichier/dossier separement. Vous devez utiliser --compress, et devriez ajouter --gen_par2, --gen_name et --gen_pass
        --monitor          : surveille un dossier et poste chaque nouveau fichier/dossier. Vous devez utiliser --compress, et devriez ajouter --gen_par2, --gen_name et --gen_pass
        --rm_posted        : supprime le fichier/dossier une fois poste. Vous devez utiliser --auto ou --monitor avec cette option.

// post rapide (plusieurs fichiers/dossiers)
        -i ou --input      : fichier d'entree a uploader (fichier seul ou dossier), utilisable plusieurs fois
        -o ou --output     : chemin du fichier de sortie (nzb)
        -x ou --obfuscate  : obfusque les sujets des articles (ATTENTION : vous ne retrouverez pas votre post si vous perdez le fichier nzb)
        -g ou --groups     : newsgroups ou poster les fichiers (separes par des virgules, sans espace)
        -m ou --meta       : un de vos champs, ecrit dans la fiche de post ET publie dans l'en-tete du nzb (typiquement "password=qwerty42")
        --post_meta        : un de vos champs, ecrit uniquement dans la fiche de post, jamais publie dans le nzb (ex : "title=Photo backup 2026")
        -f ou --from       : email du posteur (aleatoire s'il n'est pas fourni)
        -a ou --article_size: taille des articles (valeur par defaut : 716800)
        -z ou --msg_id     : signature du msg id, apres le @ (valeur par defaut : ngPost)
        -r ou --retry      : nombre de tentatives pour un article en erreur (defaut : 5)
        -t ou --thread     : nombre de threads (les connexions seront reparties entre eux)
        --gen_from         : genere un nouvel email aleatoire pour chaque post (--auto ou --monitor)

// fiches de post, post-commandes et envoi du nzb
        --post_info_template: fichier modele utilise pour ecrire une fiche de post a cote du nzb
        --post_info_output : ou ecrire la fiche de post (variables autorisees)
        --no_post_info     : n'ecrire aucune fiche de post pour ce lancement, quoi que dise la configuration (vos champs --meta restent publies dans le nzb)
        --post_info_only_on_success: n'ecrire la fiche de post que si le post a totalement reussi (defaut)
        --no_post_info_only_on_success: ecrire la fiche de post meme pour un post echoue ou partiel
        --nzb_post_cmd     : commande a lancer a la fin de chaque post, repetable ; remplace celles du fichier de configuration
        --post_cmd_timeout : secondes avant de tuer une post-commande bloquee (0 : sans limite)
        --post_cmd_fail_is_error: une post-commande en echec fait sortir ngPost en erreur
        --no_post_cmd_fail_is_error: une post-commande en echec est seulement signalee (defaut)
        --post_cmd_expose_password: mettre le mot de passe de l'archive dans l'environnement et le json donnes aux post-commandes
        --no_post_cmd_expose_password: les en tenir a l'ecart (defaut)
        --nzb_upload_url   : envoyer le nzb vers cette URL (ftp, http ou https)
        --nzb_upload_timeout: secondes avant d'abandonner un envoi de nzb bloque (0 : sans limite)
        --post_history     : ancien fichier d'historique csv, une ligne ajoutee par post

// compression et support par2
        --tmp_dir          : dossier temporaire ou seront stockes les fichiers compresses et par2
        --rar_path         : chemin absolu vers RAR (application externe)
        --rar_size         : taille en Mo des volumes RAR (0 par defaut signifie PAS de decoupage)
        --rar_max          : nombre maximum de volumes d'archive
        --par2_pct         : pourcentage de redondance par2 (0 par defaut signifie PAS de generation par2)
        --par2_path        : chemin absolu vers par2
        --pack             : prepare les posts avec la definition PACK de la config (sous-ensemble de COMPRESS, GEN_NAME, GEN_PASS, GEN_PAR2)
        --auto_compress    : alias de --pack : active le packaging automatique avec la definition PACK de la config
        --compress         : compresse les entrees avec RAR ou 7z
        --gen_par2         : genere les par2 (a utiliser avec --compress)
        --rar_name         : fournit le nom du fichier RAR (a utiliser avec --compress)
        --rar_pass         : fournit le mot de passe RAR (a utiliser avec --compress)
        --gen_name         : genere un nom RAR aleatoire (a utiliser avec --compress)
        --gen_pass         : genere un mot de passe RAR aleatoire (a utiliser avec --compress)
        --length_name      : longueur du nom RAR aleatoire (a utiliser avec --gen_name), defaut : 17
        --length_pass      : longueur du mot de passe RAR aleatoire (a utiliser avec --gen_pass), defaut : 13
        --rar_no_root_folder: retire le dossier racine (parent) lors de la compression de dossiers avec RAR

// options NFO
        --keep_nfo_extension: conserve l'extension .nfo visible lors de l'obfuscation des noms de fichiers
        --nzb_copy_nfo     : copie le fichier .nfo original a cote du nzb genere
        --auto_include_nfo : auto-post : inclut un .nfo voisin (meme nom, autre extension) dans le meme post

// surcharges VPN (uniquement pour cette execution, non sauvegardees dans la config)
        --vpn              : force toutes les connexions NNTP a passer par le VPN configure (interrupteur global ON)
        --no_vpn           : desactive le VPN pour cette execution (interrupteur global OFF, useVpn par serveur ignore)
        --vpn_profile      : selectionne le profil VPN actif par nom (doit exister dans la config)

// vous pouvez fournir les serveurs dans une seule chaine avec -S et/ou separer les parametres pour UN SEUL serveur
        -S ou --server     : serveur NNTP au format (&lt;user&gt;:&lt;pass&gt;@@@)?&lt;host&gt;:&lt;port&gt;:&lt;nbCons&gt;:(no)?ssl
        -h ou --host       : nom d'hote (ou IP) du serveur NNTP
        -P ou --port       : port du serveur NNTP
        -s ou --ssl        : utilise SSL
        -u ou --user       : nom d'utilisateur du serveur NNTP
        -p ou --pass       : mot de passe du serveur NNTP
        -n ou --connection : nombre de connexions NNTP

Exemples :
  - avec surcharge VPN : ngPost-v5.5-x86_64.AppImage -i /data/myPost --pack --vpn --vpn_profile Mullvad-NL
  - avec surveillance : ngPost-v5.5-x86_64.AppImage --monitor /data/folder1 --auto_compress --rm_posted --disp_progress files
  - avec auto-post : ngPost-v5.5-x86_64.AppImage --auto /data/folder1 --compress --gen_par2 --gen_name --gen_pass --rar_size 42 --disp_progress files
  - avec options NFO : ngPost-v5.5-x86_64.AppImage -i /data/myPost --auto_compress --keep_nfo_extension --nzb_copy_nfo
  - lister l'historique en JSON : ngPost-v5.5-x86_64.AppImage --history --json
  - reprendre un post echoue : ngPost-v5.5-x86_64.AppImage --resume_post 42
</pre>

## Historique & reprise (CLI)

Depuis la **v5.4.0**, ngPost enregistre chaque post dans une **base SQLite** structuree (qui remplace l'ancien fichier CSV `POST_HISTORY`, toujours importable avec `--history_import_csv`). La base suit chaque post jusqu'au niveau de l'article individuel, ce qui permet d'inspecter l'historique, de regenerer un NZB ou de reprendre un post partiel/echoue directement depuis la ligne de commande.

Par defaut, la base se trouve a cote de la configuration :

| Plateforme | Chemin par defaut |
|------------|-------------------|
| Linux      | `~/.config/ngPost/ngPost_history.sqlite` |
| Windows    | `%LOCALAPPDATA%\ngPost\ngPost_history.sqlite` |
| macOS      | `~/Library/Application Support/ngPost/ngPost_history.sqlite` |

Utilisez `--post_db <file>` (ou le mot-cle de configuration `POST_DB`) pour pointer vers une autre base.

> **Note :** chaque option accepte la forme avec underscore ou tiret, par exemple `--history_show` ou `--history-show`.

### Lire l'historique

```bash
# liste tous les posts (colonnes TSV : id, status, created, name, groups, password)
ngPost --history

# meme liste en JSON compact pour les scripts
ngPost --history --json

# details complets d'un post (fichiers, chemin nzb, nom d'archive, nombre d'articles)
ngPost --history_show 42
ngPost --history_show 42 --include_password   # revele le mot de passe d'archive stocke
```

Les objets JSON retournes par `--history` exposent : `id`, `name`, `status`, `groups`, `created_at`, `has_password` et `password_stored`. Cela fonctionne tres bien avec `jq` :

```bash
# noms de tous les posts termines
ngPost --history --json | jq -r '.[] | select(.status=="done") | .name'
```

Comme il s'agit d'une base SQLite standard, vous pouvez aussi l'interroger directement :

```bash
sqlite3 ~/.config/ngPost/ngPost_history.sqlite \
  "SELECT id, status, created_at, nzb_name FROM posts ORDER BY id DESC LIMIT 20;"
```

### Regenerer un NZB

```bash
ngPost --regenerate_nzb 42 -o /path/to/output.nzb
ngPost --regenerate_nzb 42 -o output.nzb --include_password
```

### Exporter une fiche de post

*À partir de la version 5.5.*

La fiche d'un post deja present dans l'historique, a partir d'un modele que vous
fournissez.

```bash
# dans un fichier
ngPost --export_post_info 42 --post_info_template ma_fiche.txt -o fiche.txt

# sur la sortie standard, pour la rediriger : seule la fiche y va
ngPost --export_post_info 42 --post_info_template ma_fiche.txt
```

Pour un post realise avant l'existence de cette fonctionnalite, le pourcentage
par2, le nom source et vos propres metadonnees ressortent vides, et ngPost le
signale sur la sortie d'erreur.

Le meme modele est utilise automatiquement apres chaque post quand
`POST_INFO_TEMPLATE` est renseigne. Les metadonnees se donnent avec
`--post_meta "nom=valeur"` ou `-m "nom=valeur"` : les deux ecrivent le champ
dans la fiche, et `-m` le publie en plus dans l'en-tete du nzb. Voir
[Fiches de post](Post-Info-Files-fr).

### Reprendre des posts partiels ou echoues

Lorsqu'un post est interrompu (perte reseau, crash, etc.), les articles qui n'ont jamais atteint le serveur sont marques et peuvent etre repostes avec un nouveau Message-ID, sans devoir reuploader toute l'archive.

```bash
ngPost --resume_list                 # affiche les posts pouvant etre repris / partiels (ajouter --json)
ngPost --resume_check 42             # affiche l'etat de reprise d'un post
ngPost --resume_post 42              # reprend un post
ngPost --resume_post 42,43,57        # reprend plusieurs posts (separes par des virgules)
ngPost --resume_all                  # reprend tout ce qui peut l'etre
ngPost --resume_post 42 --dry_run    # affiche ce qui serait reposte, sans poster
```

### Maintenance (destructif, requiert `--yes`)

```bash
ngPost --resume_abandon 42 --yes     # marque un post incomplet comme abandonne
ngPost --resume_purge 42 --yes       # supprime les donnees techniques de reprise d'un post
```

### Migrer l'ancien CSV

```bash
ngPost --history_import_csv /path/to/POST_HISTORY.csv
```

Le fichier CSV original est conserve ; ngPost l'importe aussi automatiquement au premier lancement.

## Piloter l'automatisation des posts sans fichier de configuration

*À partir de la version 5.5.*

Tout ce que le fichier de configuration peut dire des fiches de post, des post-commandes et de l'envoi du nzb existe aussi en option de ligne de commande : ngPost se pilote donc depuis un script ou un conteneur sans aucun `ngPost.conf`. Ce qui est donné en ligne de commande l'emporte toujours sur le fichier de configuration.

| Option | Rôle |
|---|---|
| `--post_info_template <fichier>` | modèle utilisé pour écrire la fiche |
| `--post_info_output <motif>` | où l'écrire, variables autorisées |
| `--post_info_only_on_success` / `--no_post_info_only_on_success` | n'écrire la fiche que pour un post entièrement réussi (défaut), ou toujours |
| `--nzb_post_cmd <commande>` | commande à lancer après chaque post, répétable. Elle **remplace** les lignes `NZB_POST_CMD` du fichier de configuration au lieu de s'y ajouter |
| `--post_cmd_timeout <secondes>` | tuer une post-commande bloquée (`0` : sans limite) |
| `--post_cmd_fail_is_error` / `--no_post_cmd_fail_is_error` | une post-commande en échec fait sortir ngPost en erreur, ou est seulement signalée (défaut) |
| `--post_cmd_expose_password` / `--no_post_cmd_expose_password` | mettre le mot de passe d'archive dans l'environnement et le json des post-commandes, ou l'en tenir à l'écart (défaut) |
| `--nzb_upload_url <url>` | envoyer le nzb (ftp, http ou https uniquement) |
| `--nzb_upload_timeout <secondes>` | abandonner un envoi bloqué (`0` : sans limite) |
| `--post_history <fichier>` | historique csv historique, une ligne ajoutée par post |

Chaque booléen vient par paire, afin qu'une valeur posée dans le fichier de configuration puisse être inversée le temps d'une exécution, comme le font déjà `--vpn` et `--no_vpn`.

## Chemin de configuration et migration de l'ancien fichier

Depuis la **v5.4.0**, le fichier de configuration par defaut a ete deplace de l'ancien emplacement vers un dossier de configuration utilisateur dedie a l'application :

| Plateforme | Nouveau chemin de configuration par defaut | Ancien chemin |
|------------|--------------------------------------------|---------------|
| Linux      | `$XDG_CONFIG_HOME/ngPost/ngPost.conf` ou `~/.config/ngPost/ngPost.conf` | `~/.ngPost` |
| Windows    | `%LOCALAPPDATA%\ngPost\ngPost.conf` | `ngPost.conf` a cote de l'executable |
| macOS      | `~/Library/Application Support/ngPost/ngPost.conf` | `~/.ngPost` |

Au premier lancement, si une ancienne configuration existe et que le nouveau fichier n'existe pas encore, ngPost copie l'ancien fichier vers le nouvel emplacement et conserve le fichier original. Les anciennes versions de ngPost restent ainsi utilisables pendant que la v5.4+ adopte la nouvelle organisation.

Le meme dossier de configuration sert aussi aux donnees utilisateur associees, notamment les profils VPN et la base d'historique structuree par defaut `ngPost_history.sqlite`.

À partir de la **version 5.5**, le dernier segment du dossier est fixé à `ngPost` et ne
suit plus le nom de l'exécutable/AppImage. Un premier démarrage normal peut
récupérer un ancien dossier portant un nom dérivé, sans rien écraser. Les
fichiers de configuration sont copiés ; SQLite et ses fichiers WAL restent à
leur ancien chemin, que le `POST_DB` récupéré continue de sélectionner. Une
décision terminée est enregistrée une seule fois. Un échec arrête proprement le
démarrage et pourra être réessayé.

`--help`, `--version` et une syntaxe invalide ne créent ni ne récupèrent de
dossier. Un `-c` explicite désactive également cette récupération et conserve
les modèles relatifs et profils VPN ancrés au fichier choisi. Voir
[Configuration](Configuration-fr#nom-de-dossier-stable-et-récupération-à-partir-de-la-version-55)
pour toutes les règles de sécurité et de sélection.

Une chose à savoir avant de figer un script sur l'ancien fichier : il n'a pas
de ligne `POST_DB` et enregistrerait donc ses posts dans une base différente de
celle qu'utilise la configuration récupérée. ngPost le signale à chaque
lancement concerné, et
[Configuration](Configuration-fr#un-script-qui-continue-de-désigner-lancien-fichier)
donne les deux façons de conserver un historique unique.

Vous pouvez toujours forcer explicitement un fichier de configuration avec :

```bash
ngPost -c /path/to/ngPost.conf
```
