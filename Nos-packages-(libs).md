# Nos Packages (Libs)

GameLife utilise plusieurs packages personnalisés développés spécialement pour l'application. Ces librairies sont open-source et peuvent être utilisées dans d'autres projets React Native.

## 📦 Nos Packages

### 🎮 [React Native App Control](https://github.com/Gerem66/react-native-app-control)
Contrôle basiques de l'application installée sur l'appareil.

**Fonctionnalités :**
- `Exit` - Quitter l'application
- `Restart` - Redémarrer l'application

### 🔒 [React Native Pinned WebSocket](https://github.com/Gerem66/react-native-pinned-ws)
WebSocket sécurisé pour protéger les connexions contre les attaques man-in-the-middle (MITM) en utilisant le SSL Certificate Pinning.

**Fonctionnalités :**
- Connexions WebSocket & WebSocket sécurisées (ws et wss)
- SSL Certificate Pinning

## 🛠️ Setup pour le Développement

Si vous voulez contribuer ou modifier ces packages pour GameLife :

### 1. Cloner les repositories
```bash
# Cloner à côté du repo GameLife
git clone https://github.com/Gerem66/react-native-app-control.git
git clone https://github.com/Gerem66/react-native-pinned-ws.git
```

### 2. Installer et build
```bash
# Pour App Control
cd react-native-app-control
npm install
npm run build

# Pour Pinned WebSocket
cd ../react-native-pinned-ws
npm install
npm run build
```

### 3. Relier aux repos locaux
Modifier le `package.json` de GameLife pour pointer vers les repos locaux :

```json
{
  "dependencies": {
    "react-native-app-control": "file:../react-native-app-control",
    "react-native-pinned-ws": "file:../react-native-pinned-ws"
  }
}
```

### 4. Réinstaller dans GameLife
```bash
cd GameLife
npm install
```

## 🤝 Contribuer

Ces packages sont open-source et nous accueillons les contributions !

### Comment contribuer :
1. Fork le repository
2. Créer une branche pour votre feature
3. Développer et tester vos modifications
4. Créer une Pull Request avec :
   - Titre clair et descriptif
   - Description détaillée des changements
   - Tests ajoutés si applicable
   - Screenshots pour les changements visuels

### Guidelines de contribution :
- Suivre les conventions de code du projet
- Ajouter tests pour les nouvelles fonctionnalités
- Documenter les changements dans le README
- Respecter la compatibilité avec les versions existantes

## 📚 Documentation

- **App Control** : [README](https://github.com/Gerem66/react-native-app-control#readme)
- **Pinned WebSocket** : [README](https://github.com/Gerem66/react-native-pinned-ws#readme)

## 🔗 Liens Utiles

- [NPM - App Control](https://www.npmjs.com/package/react-native-app-control)
- [NPM - Pinned WebSocket](https://www.npmjs.com/package/react-native-pinned-ws)
- [GameLife Types](https://www.npmjs.com/package/@oxyfoo/gamelife-types)

---

> 💡 **Note** : Ces packages ont été créés spécifiquement pour répondre aux besoins de GameLife, mais ils sont conçus pour être réutilisables dans d'autres projets React Native.
