<img align="left" width="80" height="80" src="https://raw.githubusercontent.com/Hydro74000/ngPost/master/src/resources/icons/ngPost.png" alt="ngPost">

# ngPost

Langues: [English](Features) | Français

Cette page donne une vue d'ensemble des fonctionnalités. Pour les pages orientées configuration, consultez [Configuration](Configuration-fr), [Historique et reprise](History-and-Resume-fr) ou [Support VPN](VPN-Support-fr).

Domaines :

- [Sécurité et confidentialité](#support-vpn-cible)
- [Workflow de post](#file-dattente)
- [Automatisation et packaging](#automatisation-des-posts)
- [Historique et récupération](#historique-structure-et-reprise-v54)
- [Performance et fiabilité](#capacites-multithread)

### Support VPN cible
- **Tunnel isole** : seul le trafic de ngPost est route via le VPN ; le reste du systeme n'est pas affecte.
- **OpenVPN et WireGuard** : support natif des deux backends.
- **Routage par serveur** : activez le VPN serveur par serveur.
- **Connexion/deconnexion automatique** : gestion automatique du VPN selon l'activite de la file d'attente.
- Disponible depuis la v5.3.0. Consultez la page [Support VPN](https://github.com/Hydro74000/ngPost/wiki/VPN-Support-fr) pour plus de details.

### Obfuscation des en-tetes d'articles
- Obfuscation complete avec des UUID pour le sujet et le Message-ID, ainsi qu'un posteur aleatoire.
- **Note :** si le fichier NZB est perdu, le post ne pourra pas etre retrouve sur Usenet ni via les indexeurs.
- Methode sure qui ne necessite pas d'obfuscation de fichiers ni de mot de passe.

### Gestion NFO avancee (v5.2+)
- **Conserver le NFO visible** : option pour garder l'extension .nfo visible meme lorsque l'obfuscation des noms de fichiers est activee. Cela permet aux indexeurs d'identifier plus facilement le contenu tout en gardant les donnees principales securisees.
- **Copier le NFO avec le NZB** : copie automatiquement le fichier .nfo original a cote du NZB genere, ce qui facilite les uploads manuels vers les indexeurs.

### File d'attente
- Prepare plusieurs posts pendant que d'autres sont en cours d'envoi.
- Permet d'annuler les posts en attente.

### Automatisation des posts
- Scanne un dossier et poste automatiquement chaque fichier/dossier apres compression.
- Accessible via l'option de ligne de commande `--auto` ou l'onglet "Auto Posting" dans l'interface graphique.
- **Fiches de post** *(à partir de la version 5.5)* : écrire un petit fichier texte décrivant chaque post, à partir d'un modèle que vous fournissez. ngPost ne connaît aucun format d'index, donc n'importe quel index peut être servi en distribuant son propre modèle. Voir [Fiches de post](Post-Info-Files-fr).
- **Commandes post-NZB** *(améliorées à partir de la version 5.5)* : exécuter des scripts après chaque post, avec toutes les valeurs du post disponibles en variable ou en variable d'environnement. ngPost les attend avant de se terminer et rapporte ce qu'elles ont renvoyé.
- **Dossier de configuration stable** *(à partir de la version 5.5)* : mettre à jour ou renommer une AppImage/un exécutable ne change plus l'emplacement de la configuration et de l'historique. Un ancien dossier portant un nom dérivé peut être récupéré prudemment ; SQLite reste à sa place. Voir [Configuration](Configuration-fr#nom-de-dossier-stable-et-récupération-à-partir-de-la-version-55).

### Compression et generation Par2
- Compression avec RAR ou 7zip, avec obfuscation aleatoire du nom et protection par mot de passe.
- Generation de fichiers par2 avant l'envoi.
- **Auto-detection** : pour AppImage et Windows, l'application detecte automatiquement les binaires `rar` et `par2` integres.

### Historique structure et reprise (v5.4+)
- **Base SQLite** : les posts sont enregistres dans une base structuree avec une tracabilite complete jusqu'a chaque article individuel (remplace l'ancien fichier CSV `POST_HISTORY`).
- **Reprise au niveau des articles** : republie uniquement les articles echoues ou perdus, avec un nouveau Message-ID ; inutile de reuploader toute l'archive.
- **Regeneration de NZB** : reconstruit un fichier NZB complet depuis l'historique a tout moment, y compris en ligne de commande.
- **Onglet Historique dans l'interface** : parcourez les posts, consultez les graphiques statistiques et gerez les reprises ; la selection multiple et la touche `Del` suppriment les entrees.
- **Controle complet en CLI** : listez, inspectez, regenerez et reprenez depuis la ligne de commande (`--history`, `--history_show`, `--regenerate_nzb`, `--resume_list`, `--resume_post`, etc., plus `--json` pour les scripts). Consultez la page [Historique et reprise](https://github.com/Hydro74000/ngPost/wiki/History-and-Resume-fr).
- **Import de l'ancien CSV** : l'historique CSV existant est importe automatiquement au premier lancement (le fichier original est conserve) ; un import manuel avec `--history_import_csv` est aussi disponible.
- **Mots de passe d'archive** : stockes par defaut dans l'historique, masques dans l'interface/CLI/exports, et inclus dans les NZB regeneres uniquement sur demande explicite (`--include_password`).

### Options de ligne de commande Par2
- Fourni avec **ParPar** comme moteur de redondance par defaut (sous Windows, `par2cmdline` et MultiPar sont inclus comme solutions de repli) ; l'utilisateur peut aussi pointer vers un autre outil comme MultiPar.
- Configuration via les mots-cles `PAR2_PATH`/`PAR2_ARGS` dans le fichier de configuration (ou `--par2_path` / `--par2_pct` en ligne de commande).

### Support fichiers et serveurs
- Supporte l'envoi de plusieurs fichiers et dossiers.
- Plusieurs connexions serveur sont supportees, configurables via le fichier de configuration ou l'IHM.
- Support SSL pour les connexions (OpenSSL 3.x supporte).

### Capacites multithread
- Repartit les connexions sur plusieurs threads.
- Nombre de threads par defaut base sur les coeurs du systeme, personnalisable par l'utilisateur.

### Preparation efficace des articles
- Les articles sont prepares sur le thread principal avec l'encodage yEnc.
- Les threads d'upload sont optimises avec deux articles prepares a l'avance par connexion.

### Sockets asynchrones
- Utilise des sockets asynchrones dans les threads d'upload.

### Reduction des acces disque
- Les fichiers sont ouverts une seule fois dans le thread principal et traites sequentiellement.
- Les articles sont repartis sur toutes les connexions pour eviter d'ouvrir plusieurs fichiers simultanement.

### Generation du posteur
- Genere un posteur aleatoire ou utilise un posteur fixe si souhaite.

### Fonctionnalites du fichier NZB
- Genere le fichier NZB apres la preparation des posts.
- Ajoute des metadonnees, comme un mot de passe, dans l'en-tete du NZB.

### Gestion des erreurs
- Reessaie de poster les articles avec un UUID different en cas d'erreur.
- Des tentatives de reconnexion sont effectuees lors d'erreurs socket selon les parametres de retry.

### Gestion des interruptions
- Gere les interruptions en generant un fichier NZB avec les fichiers deja postes.
- Les fichiers non postes sont listes pour faciliter un repost et une concatenation manuelle du NZB.
- Fermeture correcte de l'application en mode commande lors des interruptions.
