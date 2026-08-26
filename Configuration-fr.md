<img align="left" width="80" height="80" src="https://raw.githubusercontent.com/Hydro74000/ngPost/master/src/resources/icons/ngPost.png" alt="ngPost">

# Configuration

Langues: [English](Configuration) | Français

Cette page regroupe les informations pratiques de configuration qui étaient auparavant dispersées entre la page CLI, les exemples et les notes de version.

## Où ngPost stocke la configuration

Depuis la **v5.4.0**, ngPost utilise un dossier de configuration utilisateur dédié à l'application :

| Plateforme | Fichier de configuration par défaut |
|------------|-------------------------------------|
| Linux      | `$XDG_CONFIG_HOME/ngPost/ngPost.conf` ou `~/.config/ngPost/ngPost.conf` |
| Windows    | `%LOCALAPPDATA%\ngPost\ngPost.conf` |
| macOS      | `~/Library/Application Support/ngPost/ngPost.conf` |

Vous pouvez toujours utiliser un fichier spécifique pour une exécution :

```bash
ngPost -c /path/to/ngPost.conf
```

## Migration depuis les anciens chemins (v5.4)

Les anciennes versions utilisaient d'autres emplacements :

| Plateforme | Ancien chemin |
|------------|---------------|
| Linux/macOS | `~/.ngPost` |
| Windows | `ngPost.conf` à côté de l'exécutable |

Au premier lancement, si une ancienne configuration existe et que le nouveau fichier n'existe pas encore, ngPost copie l'ancien fichier vers le nouvel emplacement et conserve l'original. La v5.4+ peut ainsi utiliser la nouvelle organisation sans casser les installations plus anciennes.

## Nom de dossier stable et récupération (à partir de la version 5.5)

Avant la version 5.5, le dernier segment du dossier pouvait encore être dérivé
du nom du fichier programme. Renommer un exécutable, ou installer/mettre à jour une
AppImage renommée, pouvait donc créer un second dossier et donner l'impression
que la configuration ou l'historique avait disparu. À partir de la version 5.5,
ce segment est toujours exactement `ngPost`, selon les chemins du tableau ci-dessus.

Lors du premier démarrage normal, si le dossier canonique ne contient ni
configuration ni historique, ngPost peut récupérer un ancien dossier portant
un nom dérivé :

- `ngPost.conf`, les réglages de l'interface, les modèles de fiches et les
  profils VPN persistants sont copiés atomiquement, sans écraser de fichier ;
- les liens symboliques, fichiers spéciaux, sauvegardes et secrets VPN
  temporaires restent intacts ;
- la base SQLite et ses fichiers WAL/SHM ne sont **jamais copiés ni déplacés**.
  Un `POST_DB` existant est conservé ; si une ancienne base par défaut existe
  sans `POST_DB` exploitable, la configuration récupérée continue de pointer
  exactement vers cette ancienne base ;
- l'ancien fichier de configuration lit toujours les mêmes réglages avec
  `-c`, mais il n'enregistre plus ses posts dans la même base — voir la note
  ci-dessous. Si ce dossier est accessible en écriture, une copie est créée
  sous `ngPost.conf.save`, ou sous une variante `.save` horodatée si
  nécessaire ;
- si plusieurs anciens dossiers existent, un seul est choisi ; les autres sont
  signalés et laissés intacts.

Une récupération terminée ou une décision enregistrée crée
`.ngPost_config_migration`, ce qui rend la décision unique. En cas d'échec,
ngPost ne démarre pas sur un historique neuf : il s'arrête proprement et
réessaie lors d'un lancement ultérieur. `--help`, `--version` et une syntaxe
invalide ne créent ni ne migrent le dossier. Fournir `-c` désactive cette
récupération automatique ; les modèles relatifs et les profils VPN restent
résolus depuis le dossier de configuration explicitement choisi.

### Un script qui continue de désigner l'ancien fichier

La récupération copie, elle ne déplace jamais : une tâche cron qui passe
`-c <ancien dossier>/ngPost.conf` continue donc de fonctionner — mêmes
serveurs, mêmes options. Une chose change pourtant : cet ancien fichier n'a
pas de ligne `POST_DB`, il retombe donc sur la base *par défaut*, qui est
désormais celle du nouveau dossier, alors que la configuration récupérée
pointe vers la base restée dans l'ancien. Rien n'est perdu, mais l'historique
se retrouve discrètement dans deux fichiers.

ngPost le dit au moment de la récupération, puis à chaque lancement qui passe
ce fichier précis, en nommant les deux bases. Deux sorties, l'une ou l'autre
suffit :

- faites pointer le script vers le nouveau `ngPost.conf` ; ou
- ajoutez une ligne `POST_DB = <chemin de l'ancienne base>` à l'ancien fichier.

Une configuration qui choisit déjà son propre `POST_DB`, et tout fichier situé
hors du dossier récupéré, ne sont jamais concernés.

## Fichiers associés dans le dossier de configuration

Le même dossier sert aussi aux données utilisateur de ngPost :

- `ngPost.conf` : fichier de configuration principal.
- `ngPost_history.sqlite` : base SQLite d'historique structurée par défaut.
- `vpn/` : profils OpenVPN/WireGuard importés.
- `vpn/runtime/` : fichiers d'authentification VPN temporaires pendant une connexion active.

## Vérification des nouvelles versions

`CHECK_FOR_UPDATES` est actif par défaut : ngPost demande à GitHub une fois
par jour s'il existe une version plus récente. Il reste sur le canal auquel
appartient votre build.

- Une version **stable** ne se voit proposer que d'autres versions stables.
  Une version instable publiée entre-temps est ignorée : rien ne vous fait
  basculer par accident sur une version de test.
- Une version **instable** suit le canal instable, et accepte aussi la version
  stable à laquelle il mène : `5.5-unstable` est remplacée par une
  `5.5-unstable` ultérieure, et par `5.5` à sa sortie.

Les utilisateurs d'**AppImage** font exception : la vérification est
entièrement ignorée, car une AppImage embarque ses propres informations de
mise à jour zsync et se met à jour par l'outil qui l'a installée.

Mettez `CHECK_FOR_UPDATES = false`, ou décochez la case dans les préférences,
et ngPost ne contacte jamais GitHub.

## Base d'historique

`POST_HISTORY` était l'ancien fichier d'historique CSV. Depuis la v5.4.0, l'historique principal est une base SQLite.

```ini
POST_DB = /path/to/ngPost_history.sqlite
HISTORY_STORE_PASSWORDS = true
```

Utilisez `POST_DB` pour placer la base ailleurs. Un ancien historique CSV peut être importé depuis la CLI :

```bash
ngPost --history_import_csv /path/to/POST_HISTORY.csv
```

Consultez [Historique et reprise](History-and-Resume-fr) pour le workflow complet.

## Options de configuration courantes

| Clé | Rôle |
|-----|------|
| `nzbPath` | Dossier par défaut des fichiers NZB générés. |
| `GROUPS` | Newsgroups utilisés pour poster. |
| `GROUP_POLICY` | Répartition des posts lorsque plusieurs groupes sont configurés. |
| `FROM` / `GEN_FROM` | Email du posteur fixe ou généré. |
| `POST_DB` | Chemin de la base SQLite d'historique structurée. |
| `RAR_PATH`, `PAR2_PATH` | Chemins des outils externes lorsque les outils intégrés ne sont pas utilisés. |
| `VPN_AUTO_CONNECT` | Démarre/arrête automatiquement le profil VPN configuré lorsque nécessaire. |
| `POST_INFO_TEMPLATE` | Modèle utilisé pour écrire une fiche après chaque post. |

## Fiches de post

*À partir de la version 5.5.*

ngPost peut écrire un petit fichier texte à côté de chaque NZB, décrivant le
post : nom, taille, nom d'archive, plus votre propre titre, lien vers un portail
ou catégorie. Certains index Usenet réclament ce genre de fiche.

Il ne connaît aucun format d'index : vous fournissez le modèle, il remplit les
trous. La fonctionnalité est désactivée tant que `POST_INFO_TEMPLATE` n'est pas
renseigné.

Voir [Fiches de post](Post-Info-Files-fr) pour le guide pas à pas.

Pour toutes les options CLI et d'automatisation, consultez [Ligne de commande](Command-Line-Usage-fr).

Pour la référence complète du fichier de configuration, avec toutes les clés supportées et des exemples, consultez [Référence ngPost.conf](NgPost-conf-fr).
