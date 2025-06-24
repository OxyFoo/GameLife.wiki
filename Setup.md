# GameLife - Guide d'installation

## 🚀 Installation détaillée

### 1. Cloner et installer

```bash
git clone https://github.com/OxyFoo/GameLife.git
cd GameLife
```

### 2. Installer les dépendances

Installation des dépendances du projet (dans le `package.json`) :

```bash
npm install
```

Pour iOS, installez aussi les Pods nécessaires :

```bash
npm run podi
```

### 3. [Optionnel] Configuration des environnements

Modifiez le fichier `.env` avec les variables nécessaires.

Par défaut aucune modification n'est requise. Plus d'infos dans le [Wiki](https://github.com/OxyFoo/GameLife/wiki/Home).

### 4. Lancer l'application

Lancez le serveur Metro dans un terminal :

```bash
npm start
```

Ensuite, dans un autre terminal, lancez l'application sur la plateforme de votre choix :

```bash
npm run android
```

ou

```bash
npm run ios
```

Sous macOS si la commande `npm run ios` échoue, essayez de build l'application directement via xcode, en ouvrant l'application avec `open`:

```
open ios/GameLife.xcworkspace
```

### 5. [Optionnel] Nettoyer le projet

Commande pour Nettoyer l'ensemble du projet (caches Metro, Pods, Gradle et npm).

Cette commande est utile si vous rencontrez des problèmes de compilation, de dépendances, de caches corrompus, de modifications lourdes des fichiers de configuration Android/iOS ou si vous souhaitez repartir sur une base propre.

```bash
npm run clean
```
