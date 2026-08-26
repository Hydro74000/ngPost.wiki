<img align="left" width="80" height="80" src="https://raw.githubusercontent.com/Hydro74000/ngPost/master/src/resources/icons/ngPost.png" alt="ngPost">

# Historique et reprise

Langues: [English](History-and-Resume) | Français

Depuis la **v5.4.0**, ngPost enregistre les posts dans une base SQLite structurée au lieu de s'appuyer uniquement sur l'ancien fichier d'historique CSV.

## Ce qui est stocké

La base suit chaque post jusqu'au niveau des articles :

- métadonnées du post : nom, groupes, chemin du NZB, nom d'archive, état du mot de passe ;
- fichiers et articles appartenant au post ;
- statut des articles et tentatives NNTP ;
- informations nécessaires pour régénérer un NZB ou reprendre les articles manquants.

La base par défaut est stockée à côté du fichier de configuration sous le nom `ngPost_history.sqlite`. Vous pouvez la déplacer avec `POST_DB` ou `--post_db`.

À partir de la version 5.5, ngPost ne crée plus cette base pour `--help`,
`--version` ou une autre exécution d'inspection. Lorsque la version 5.5 récupère un dossier nommé
d'après un ancien exécutable/AppImage, une base existante peut volontairement
rester dans cet ancien dossier : le `POST_DB` récupéré continue de la désigner,
afin de ne jamais copier ni déplacer un ensemble SQLite/WAL volumineux ou
actif. Un script qui passe encore `-c <ancien dossier>/ngPost.conf` écrirait
alors dans une base *différente* — voir
[Configuration](Configuration-fr#un-script-qui-continue-de-désigner-lancien-fichier).

Consultez [Configuration](Configuration-fr) pour les chemins par défaut.

## Pourquoi SQLite remplace le CSV

L'ancien `POST_HISTORY` CSV était utile comme journal simple, mais il ne pouvait pas suivre les articles individuellement. SQLite permet :

- une reprise fiable après perte réseau ou crash ;
- la régénération de NZB depuis l'historique ;
- le filtrage, les statistiques et les actions dans l'interface graphique ;
- une sortie CLI exploitable par script, avec JSON optionnel ;
- l'import explicite de l'ancien historique CSV.

## Workflow dans l'interface graphique

Utilisez l'onglet **History** pour parcourir les posts, filtrer les résultats, inspecter les détails, régénérer des NZB, exporter une fiche de post, copier ou purger les mots de passe stockés, et gérer les posts pouvant être repris.

La vue de reprise indique si un post est totalement reprenable, partiellement reprenable ou non reprenable, avec le nombre d'articles pour décider quoi faire avant tout nouvel envoi.

## Workflow CLI

```bash
ngPost --history
ngPost --history_show 42
ngPost --regenerate_nzb 42 -o output.nzb
ngPost --export_post_info 42 --post_info_template ma_fiche.txt -o fiche.txt
ngPost --resume_list
ngPost --resume_check 42
ngPost --resume_post 42
```

Ajoutez `--json` aux commandes de liste/vérification lorsque vous voulez une sortie lisible par des scripts.

*Exporter la fiche…* *(à partir de la version 5.5)* (bouton ou clic droit dans l'onglet History, `--export_post_info` en ligne de commande) écrit la fiche d'un ancien post à partir d'un modèle que vous fournissez. Les posts réalisés avant l'existence de cette fonctionnalité n'ont ni pourcentage par2, ni nom source, ni métadonnées enregistrés : ces lignes ressortent vides, et ngPost le signale. Voir [Fiches de post](Post-Info-Files-fr).

## Importer l'ancien historique CSV

```bash
ngPost --history_import_csv /path/to/POST_HISTORY.csv
```

Le CSV original est conservé. Les entrées importées depuis le CSV restent des entrées d'historique seulement : les anciens fichiers CSV ne contiennent pas les Message-IDs des articles nécessaires à une reprise complète ou à une régénération complète de NZB.

Pour la référence complète des options, consultez [Ligne de commande](Command-Line-Usage-fr).
