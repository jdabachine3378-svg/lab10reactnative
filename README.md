# Application React Native - Bottom Tab Navigation

Cette application React Native démontre l'utilisation de la navigation par onglets en bas (Bottom Tab Navigation) avec React Navigation.

## Fonctionnalités

-  Navigation par onglets en bas de l'écran
-  Deux onglets disponibles : **Login** et **Welcome**
- Changement d'écran instantané lors de l'appui sur un onglet
-  Titre de la route affiché correctement dans l'en-tête

## Prérequis

- Node.js (version 14 ou supérieure)
- npm ou yarn
- Expo CLI installé globalement (`npm install -g expo-cli`)
- Un émulateur Android/iOS ou l'application Expo Go sur votre appareil mobile

## Installation

1. Installez les dépendances :
```bash
npm install
```

ou

```bash
yarn install
```

## Lancement de l'application

Pour démarrer l'application :

```bash
npm start
```

ou

```bash
expo start
```

Ensuite, choisissez l'une des options suivantes :
- Appuyez sur `a` pour ouvrir sur Android
- Appuyez sur `i` pour ouvrir sur iOS
- Scannez le QR code avec l'application Expo Go sur votre téléphone

## Structure du projet

```
.
├── App.js                 # Composant principal avec la configuration de navigation
├── package.json           # Dépendances du projet
├── screens/               # Dossier contenant les écrans
│   ├── LoginScreen.js    # Écran Login
│   └── WelcomeScreen.js  # Écran Welcome
└── README.md             # Documentation du projet
```

## Technologies utilisées

- **React Native** : Framework pour le développement d'applications mobiles
- **React Navigation** : Bibliothèque de navigation pour React Native
  - `@react-navigation/native` : Bibliothèque de navigation de base
  - `@react-navigation/bottom-tabs` : Navigation par onglets en bas
- **React Native Safe Area Context** : Gestion des zones sûres de l'écran
- **Expo** : Plateforme et outils pour le développement React Native

## Résultat attendu

Après exécution dans l'émulateur :

- Une barre d'onglets apparaît en bas de l'écran
- Deux onglets sont visibles : **Login** et **Welcome**
- Un appui sur un onglet affiche immédiatement l'écran correspondant
- Le titre de la route s'affiche correctement dans l'en-tête existant

## Auteur
dabachine jamila

Application créée dans le cadre du Lab 10 - Configuration de la Bottom Tab Navigation dans une application React Native.

