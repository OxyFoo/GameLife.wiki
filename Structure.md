# Structure du Projet GameLife - Vue d'ensemble

> 🎮 Application React Native de gamification de la productivité personnelle

## 🌳 Arborescence Simplifiée

```
GameLife/
├── 📱 App.js                    # Point d'entrée React Native
├── ⚙️ package.json              # Dépendances & scripts
├── 🔧 Configurations            # babel, metro, jest, etc.
│
├── 📱 android/                  # Plateformes natives
├── 📱 ios/                      # Et configurations
│
├── 🎨 res/                      # 📦 Ressources (fonts, icons, themes, langs)
│   ├── fonts/                   # Polices
│   ├── icons/                   # Icônes SVG
│   ├── items/                   # Images PNG, Avatars, Coffres, etc
│   ├── langs/                   # Traductions (fr.json, en.json)
│   ├── logo/                    # Images de l'app
│   ├── onboarding/              # Images de l'onboarding
│   ├── zap/                     # Images de la mascotte Zap
│   └── themes/                  # Thèmes visuels
│
└── 💻 src/                      # Code source principal
    ├── 🚀 App/                  # Initialisation & chargement
    ├── 🏭 Class/                # Logique métier
    ├── 📊 Constants/            # Constantes
    ├── 🗃️ Data/                 # Modèles de données
    │   ├── App/                 # Achievements, Skills, Items
    │   └── User/                # Activities, Quests, Todos
    ├── 🏗️ Interface/            # 🎨 Interface utilisateur
    │   ├── Components/          # Composants principaux (Text, Button, CheckBox, Input, ...)
    │   ├── FlowEngine/          # Gestion de la navigation
    │   ├── Global/              # Éléments globaux, pouvant apparaître n'import où (NavBar, Popup, Console, ...)
    │   ├── Pages/               # Pages complète de l'application (Home, Calendar, Skills, Profile, ...)
    │   ├── PagesView/           # Pages popup (AddActivity, ProfileFriend, ...)
    │   ├── Primitives/          # Éléments UI de base (Gradient, Background, ...)
    │   └── Widgets/             # Ensembles de composants (TodayPieChart, Missions, QuestsList, ...)
    ├── 🎛️ Managers/             # 🧠 Gestionnaires globaux
    │   ├── UserManager.js       # Utilisateur central, qui orchestre l'entièreté de l'interface et de la logique métier    │   ├── DataManager.js       # Données app
    │   ├── DataManager.js       # Gestion des données de l'application
    │   ├── LangManager.js       # Gestion de l'internationalisation
    │   └── ThemeManager.js      # Gestion des thèmes
    └── 🛠️ Utils/                # Fonctions utilitaires
```

## 🎯 Concepts Clés

### 🧠 **Managers** - Orchestrent l'application
- **UserManager** → Utilisateur & interface
- **DataManager** → Données de l'app
- **LangManager** → Internationalisation  
- **ThemeManager** → Thèmes visuels

### 🌊 **FlowEngine** - Navigation personnalisée
- Routage entre pages
- Historique & animations
- Overlays globaux (popup, console)

### 📊 **Architecture Data/Class**
- **Data/** → Structures de données pures
- **Class/** → Logique métier & comportements

## 🔄 Flux Principal

```
App.js → UserManager → Interface
   ↓         ↓           ↓
Loading → DataManager → Pages/Components
```

## 🏗️ Structure Type d'un Composant

```
MyComponent/
├── index.js        # UI principal
├── back.js         # Logique métier
├── style.js        # Styles
└── Components/     # Sous-composants
```

## 📱 Pages Principales

- **🏠 Home** - Dashboard principal
- **🎯 ActivityTimer** - Chronomètre d'activités
- **📊 Skills** - Compétences & progression
- **🏆 Achievements** - Succès débloqués
- **📝 Quests** - Quêtes personnalisées
- **👥 Multiplayer** - Mode collaboratif
- **🛒 Shop** - Boutique in-app
- **⚙️ Settings** - Configuration

## 🎨 Conventions

- **Fichiers** : PascalCase (MyComponent.js)
- **Fonctions privées** : camelCase (loadData)
- **Fonctions publiques** : PascalCase (RefreshData)
- **Constantes** : UPPER_SNAKE_CASE (MAX_COUNT)
