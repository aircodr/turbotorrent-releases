# Changelog

## 0.3.0 (2026-12-11)

### Ajouté
- **Fichiers d'un téléchargement terminé** : la liste reste consultable (même après redémarrage de l'app). Recocher un fichier relance son téléchargement (le reste n'est pas re-téléchargé) ; le décocher le supprime du disque.
- **Suppression dans une fenêtre de confirmation**, avec la case « Effacer aussi les fichiers sur le disque ». Aussi sur la croix d'un téléchargement terminé : on peut maintenant effacer ses fichiers en le retirant.

### Corrigé
- Ajouter un torrent déjà dans la liste (même lien magnet, même .torrent) ne faisait rien, sans message. Un message l'indique maintenant, et précise s'il est en pause.
- Les fichiers décochés ne restent plus sur le disque : le moteur les créait quand même, partiellement remplis (octets partagés avec un fichier voisin). Ils sont supprimés à la fin du téléchargement, avec les dossiers devenus vides. La vérification finale en tient compte.

## 0.2.0 (2026-12-10)

### Plus rapide
- **Les sources « mortes » sont réessayées bien plus vite** : après ~5 s, 10 s, 20 s, 40 s, 80 s puis toutes les 2 min au plus, au lieu de 10 s, 1 min, 6 min, 36 min puis toutes les heures. Mesure sur un téléchargement réel : plus de 90 % des sources connues étaient mortes et presque jamais réessayées ; les 15 à 35 restantes faisaient tout le débit. Une partie de ces sources ne répondra jamais (adresses périmées, pare-feu), mais celles qui étaient seulement occupées reviennent maintenant en quelques secondes. Gain à confirmer avec `stats.csv`. Le moteur (librqbit 9.1.0) est désormais embarqué dans le projet avec cette modification (`vendor/librqbit`).

### Ajouté
- **Choix des fichiers à télécharger.** Sur un torrent à plusieurs fichiers, « N fichiers » se déplie en arborescence (dossiers repliables) avec une case par fichier et par dossier, la taille et l'avancement de chaque fichier. Décocher un fichier ou un dossier l'exclut du téléchargement, à tout moment (sauf pendant la vérification initiale). Il faut garder au moins un fichier coché.
- La réservation d'espace se réduit d'elle-même quand on décoche ; la vérification finale (SHA-1) et les réparations ne portent que sur les fichiers cochés.

### Corrigé
- Tailles sous 1 Mo affichées en Ko.

### Diagnostic
- `stats.csv` : nouvelles colonnes `live_incoming` (sources connectées qui sont venues d'elles-mêmes : le port est bien ouvert), `up_mbps` et `uploaded_bytes` (envoi). L'ancien fichier est mis de côté en `stats.csv.old`.
- `engine.log` : résultat de l'ouverture du port sur la box (UPnP), réussite comprise.

### Non changé, après mesure
- Pas de limite d'envoi : sur une ligne fibre (915 Mbit/s en réception, 643 en envoi), l'app envoyait environ 4 % de ce qu'elle recevait, loin de saturer l'envoi. Limiter ferait perdre des sources qui ne donnent qu'à ceux qui leur donnent. Les nouvelles colonnes d'envoi permettent de le revérifier.

## 0.1.1 (2026-12-10)

Corrections après analyse des journaux d'un téléchargement réel.

### Corrigé
- **Le débit affiché ne tombe plus à 0 à tort.** Le moteur mesurait la vitesse sur une demi-seconde seulement ; les données arrivant par paquets (~8 Mo), il affichait 0 entre deux paquets alors que le téléchargement continuait (jusqu'à 8 Mo/s réels pendant un « 0 » affiché). La vitesse et le temps restant sont maintenant mesurés sur les 3 dernières secondes de données réellement reçues ; un vrai blocage de plus de 3 s s'affiche toujours à 0.
- **Les sources ne meurent plus en masse au démarrage.** Le délai de connexion passe de 4 à 10 secondes : à 4 s, ~540 sources sur 545 étaient abandonnées d'un coup, puis réessayées seulement après 10 s, 1 min, 6 min… Il ne restait qu'une dizaine de sources connectées.
- **macOS : ouverture du port sur la box (UPnP) et découverte locale.** L'app déclare désormais l'accès au réseau local ; macOS le demande au premier lancement (à accepter), au lieu de le bloquer en silence (« No route to host »).
- Temps restant affiché en français (« 3 min 05 s »).

### Limites connues
- Une source morte est réessayée après 10 s, puis 1 min, 6 min… (réglage interne du moteur, non modifiable ici).
- macOS limite la mémoire tampon réseau d'uTP (avertissement sans effet bloquant dans `engine.log`).

## 0.1.0 (2026-12-10)

Première version publique.

### Téléchargement
- Ouvrir un `.torrent`, le glisser dans la fenêtre, ou coller un lien magnet.
- Moteur réglé pour la vitesse : jusqu'à 10 000 sources par torrent, TCP + uTP, DHT, PEX, LSD, 16 trackers publics ajoutés, port fixe ouvert par UPnP, aucune limite de débit.
- 32 écritures disque / contrôles de pièce en parallèle (8 par défaut dans librqbit), pour qu'un disque lent ne bloque pas toutes les sources à la fois.
- Espace disque vérifié puis réservé en entier avant de commencer : un téléchargement ne peut pas s'arrêter faute de place.
- Pause / reprise par torrent ; reprise automatique au redémarrage.
- À la fin : le torrent s'arrête (aucun envoi), chaque pièce est relue et contrôlée (SHA-1), les pièces corrompues sont re-téléchargées (3 essais).
- Suppression d'un téléchargement, avec option pour effacer aussi les fichiers.

### Interface
- Design sobre, thème clair et sombre qui suit le système.
- Une carte par torrent avec un état lisible d'un coup d'œil (téléchargement, pause, contrôle, réservation, vérifié, échec), débit, sources, temps restant.
- Débit total, sections « En cours » et « Terminés », zone de dépôt quand la liste est vide.
- Polices Inter et JetBrains Mono, icônes Phosphor, embarquées.

### Windows et macOS
- Installateur Windows : Program Files, menu Démarrer, raccourci Bureau (option), ouverture des `.torrent` et liens magnet (option), règle de pare-feu, désinstalleur.
- App macOS Apple Silicon (DMG).
- Une seule instance : relancer l'app, ouvrir un `.torrent` ou un lien magnet alors qu'elle tourne ramène la fenêtre déjà ouverte et y ajoute le torrent, sans lancer de deuxième copie.

### Diagnostic
- Bouton « Journaux » : `stats.csv` (une ligne par torrent et par seconde : débit, sources connectées, en connexion, mortes…) et `engine.log` (erreurs du moteur), pour comprendre une chute de débit.

### Limites connues
- Apps non signées : avertissement SmartScreen sur Windows, « clic droit → Ouvrir » au premier lancement sur Mac.
- Sur Mac, double-cliquer un `.torrent` dans le Finder ne l'ouvre pas dans l'app : utiliser « Ouvrir .torrent » ou le glisser dans la fenêtre.
- Des chutes de débit à 0 peuvent encore arriver : le journal `stats.csv` sert à en trouver la cause.
