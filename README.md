# TurboTorrent

Client BitTorrent simple et rapide pour Windows et macOS (Apple Silicon).

Ce dépôt ne contient que les versions publiées : **[télécharger la dernière version](../../releases/latest)**.

## Fichiers

- `TurboTorrent-Setup-X.Y.Z.exe` : installateur Windows 64 bits (recommandé, met à jour les versions précédentes)
- `TurboTorrent-X.Y.Z-x64-portable.exe` : Windows 64 bits, sans installation
- `TurboTorrent-X.Y.Z-arm64.dmg` : macOS Apple Silicon

## Premier lancement

- **macOS** : l'app n'est pas signée par un développeur Apple. Au premier lancement, clic droit sur l'app → **Ouvrir**, puis confirmer (ou Réglages Système → Confidentialité et sécurité → **Ouvrir quand même**).
- **Windows** : SmartScreen peut afficher « Windows a protégé votre ordinateur » → **Informations complémentaires** → **Exécuter quand même**. Autoriser ensuite l'app dans le pare-feu (réseaux privés et publics) pour recevoir les connexions entrantes ; l'installateur ajoute la règle lui-même.

## Nouveautés

Voir [CHANGELOG.md](CHANGELOG.md).

## Composants

Moteur BitTorrent : [librqbit](https://github.com/ikatson/rqbit) (Apache-2.0). Polices Inter, JetBrains Mono (SIL OFL 1.1) et icônes Phosphor (MIT).
