<img align="left" width="80" height="80" src="https://raw.githubusercontent.com/Hydro74000/ngPost/master/src/resources/icons/ngPost.png" alt="ngPost">

# ngPost

Langues: [English](Home) | Français

ngPost v5.4.0 est un outil Usenet rapide, disponible en ligne de commande et avec interface graphique, destine a poster des binaires de facon sure et efficace. Developpe en C++17 avec [Qt 6.8.2](https://www.qt.io/blog/qt-6.8.2-released), il propose la compression de fichiers, la generation de fichiers par2, un historique structure avec reprise au niveau des articles, ainsi qu'une file d'attente pour gerer plusieurs envois.

![ngPost_v5.3.0](https://github.com/Hydro74000/ngPost/blob/master/pics/ngPost_v5.3.0.png?raw=true)

### Vue d'ensemble
L'outil peut compresser les fichiers avec un binaire externe `rar` et generer des fichiers `par2` avant l'envoi. Pour les utilisateurs AppImage et Windows, l'application detecte maintenant automatiquement les binaires `rar` et `par2` integres lorsqu'ils sont disponibles. Elle inclut une file d'attente qui permet de preparer plusieurs posts, particulierement efficace via les onglets de l'interface graphique.

Pendant l'envoi du post en cours, l'application prepare simultanement le suivant en gerant la compression et la generation des fichiers par2. Elle propose aussi des fonctions d'automatisation en scannant des dossiers et en postant chaque fichier ou dossier individuellement apres compression, avec possibilite d'utiliser des noms d'archives et mots de passe aleatoires, puis de generer les fichiers par2.

### Carte de la documentation
Commencez par le parcours qui correspond à votre besoin :

- **Installer ou compiler ngPost** : [Compiler et installer](Build-fr)
- **Configurer l'application** : [Configuration](Configuration-fr)
- **Utiliser la CLI** : [Ligne de commande](Command-Line-Usage-fr)
- **Comprendre l'historique SQLite et la reprise** : [Historique et reprise](History-and-Resume-fr)
- **Router uniquement ngPost via un VPN** : [Support VPN](VPN-Support-fr)

### Fonctionnalites principales
Toutes les fonctionnalites sont [detaillees ici](https://github.com/Hydro74000/ngPost/wiki/Features-fr). Parmi les plus importantes :
- **Support VPN cible** : route uniquement le trafic de ngPost via OpenVPN ou WireGuard. [En savoir plus](https://github.com/Hydro74000/ngPost/wiki/VPN-Support-fr).
- **Historique structure et reprise au niveau des articles** (v5.4+) : historique SQLite, regeneration de NZB et controle en ligne de commande. [En savoir plus](https://github.com/Hydro74000/ngPost/wiki/History-and-Resume-fr).
- **Obfuscation complete** du post (sujets et Message-IDs en UUID).
- **Gestion NFO avancee** : conserve l'extension .nfo visible et copie automatiquement le NFO a cote du NZB.
- **File d'attente integree** : permet d'ajouter des elements pendant le traitement de la file.
- **Automatisation complete des posts** : scan et surveillance de dossiers.
- **Multithreading** : optimise pour les architectures CPU modernes.
- **Multiplateforme** : binaires natifs pour Linux, Windows et macOS.

### Demarrage
- **Versions publiees** : [disponibles ici](https://github.com/Hydro74000/ngPost/releases) pour Linux, Windows et macOS.
- **Compilation** : pour compiler le projet vous-meme, consultez [le wiki](https://github.com/Hydro74000/ngPost/wiki/Build-fr).
- **Configuration** : [chemins par défaut, migration et options utiles](https://github.com/Hydro74000/ngPost/wiki/Configuration-fr).
- **Ligne de commande** : [consultez le wiki](https://github.com/Hydro74000/ngPost/wiki/Command-Line-Usage-fr).

### Remerciements
- Matthieu Bruel pour le projet de base.
- [disinclination](https://github.com/disinclination) pour la maintenance precedente.
