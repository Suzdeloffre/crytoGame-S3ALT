# Cryptomancy : jeu 2D en réseau avec chat chiffré (Unity)

Prototype de jeu 2D multijoueur sous Unity dont les joueurs échangent des messages privés chiffrés avec un RSA codé à la main.

## Contexte

- Projet universitaire de **BUT 2 Informatique** (IUT Nord Franche-Comté), semestre 3, groupe en alternance.
- Décembre 2025 – janvier 2026.
- Travail en binôme.
- Objectif : mettre en pratique la cryptographie asymétrique (génération de clés, chiffrement, déchiffrement) dans une application en réseau.

## Fonctionnalités

- **Multijoueur en réseau local** : démarrage en mode hôte, serveur ou client depuis un menu ; chaque joueur contrôle son personnage et dispose de sa propre caméra qui le suit.
- **Carte 2D** construite avec des tilemaps.
- **Chat** : fenêtre que l'on ouvre ou ferme, messages publics envoyés à tous les joueurs.
- **Messages privés chiffrés** :
  - au démarrage, chaque joueur génère sa paire de clés RSA (deux nombres premiers tirés au hasard, exposants public et privé) ;
  - les clés publiques sont partagées par le serveur avec tous les joueurs, y compris ceux qui se connectent plus tard ;
  - un menu déroulant permet de choisir le destinataire ; le message est chiffré avec sa clé publique, transite chiffré par le serveur et n'est déchiffré que par le destinataire avec sa clé privée.

> Le RSA est implémenté à des fins pédagogiques, avec de petits nombres premiers et un chiffrement octet par octet : il n'offre pas une sécurité réelle.

## Technologies

- Unity 6 (6000.0.62f1), C#
- Netcode for GameObjects (RPC serveur et clients), Unity Multiplayer
- Universal Render Pipeline 2D, Input System, TextMesh Pro

## Lancer le projet

1. Installer **Unity 6000.0.62f1** avec Unity Hub.
2. Cloner le dépôt, puis l'ouvrir depuis Unity Hub (« Add project from disk ») : Unity télécharge les paquets listés dans `Packages/manifest.json`.
3. Ouvrir la scène `Assets/Scenes/SampleScene.unity` et lancer le jeu.
4. Pour tester à plusieurs : lancer une instance en **Host**, puis d'autres instances en **Client** (build, ou Multiplayer Play Mode de l'éditeur).

Le dossier `version1_Data/` contient les données d'une première version compilée pour Linux.

## Structure

```
Assets/
├── Scripts/
│   ├── RSA.cs                     # génération des clés, chiffrement et déchiffrement
│   ├── NetworkChatManager.cs      # partage des clés publiques, RPC des messages publics et privés
│   ├── ChatManager.cs             # interface du chat (affichage, envoi, ouverture)
│   ├── DropDownManager.cs         # choix du destinataire parmi les joueurs connectés
│   ├── NetworkManagerUI.cs        # menu Host / Server / Client
│   ├── PlayerController2D.cs      # déplacements du joueur
│   └── InstantiatePlayerCamera.cs, CameraMove.cs   # caméra propre à chaque joueur
├── Prefabs/                       # joueur, caméra, chat, messages
├── Scenes/SampleScene.unity
└── Sprites/                       # tuiles de la carte
Packages/, ProjectSettings/        # configuration Unity
```

## Auteurs

- **Suzanne Deloffre** (Suzdeloffre)
- Thomas Millon

### Ma contribution

- Caméra propre à chaque joueur.
- Services du chat et gestionnaire réseau du chat (`NetworkChatManager`) : partage des clés publiques entre clients, puis envoi et réception des messages privés chiffrés.
- Menu déroulant de choix du destinataire et finitions de la fenêtre de chat.
