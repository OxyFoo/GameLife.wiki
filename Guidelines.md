# GameLife - Guidelines

## 📋 Règles Essentielles

### Résumé des règles de base
- Syntaxe
  - ✅ **Longueur**: 100-200 lignes max par fichier
  - ✅ **Imports**: Par blocs séparés par une ligne vide, par ordre d'importance puis par longueur
  - ✅ **Éviter**: Imbrication excessive des if, trop ou pas assez de commentaires
  - ✅ **Langue**: Anglais
- ESLint
  - ✅ **Indentation**: 4 espaces
  - ✅ **Strings**: Single quotes (') préférées
  - ✅ **Fin de ligne**: Point-virgule (;) sauf fonctions/classes (laisser ESLint gérer)
- Fichiers / Classes
  - ✅ **Fichiers**: PascalCase (MyComponent.js, UserManager.js)
  - ✅ **Fonctions publiques**: PascalCase (RefreshData, GetUserInfo)
  - ✅ **Fonctions semi privées**: camelCase (userData, loadData)
  - ✅ **Fonctions privées**: #camelCase (#userData, #loadData) ou via JSDoc (`@private`)
- Variables
  - ✅ **Variables de classe**: camelCase (userData, loadData)
  - ✅ **Variables privées de classe**: #camelCase (#userData, #loadData) ou via JSDoc (`@private`)
  - ✅ **Constantes**: SCREAMING_SNAKE_CASE (MAX_RETRY_COUNT) en début de fichier

### Structure de fichier recommandée

Structure adoptée pour la majorité des composants, widget et pages de l'application :

```
MyComponent/
├── index.js        # Composant principal (UI) - ce fichier
├── back.js         # Logique métier séparée (si nécessaire)
├── style.js        # Styles dédiés (si nécessaire)
└── Components/     # Sous-composants spécifiques (éventuellement)
```

### Exemple simplifié de conformité

```javascript
import * as React from 'react';
import { View, Text } from 'react-native';

import styles from './style';
import user from 'Managers/UserManager';

import { Button } from 'Interface/Components';
import { GetLocalTime } from 'Utils/Time';

const MAX_RETRY_COUNT = 5;
const DEFAULT_LANGUAGE = 'en';

class MyComponent extends React.Component {
    // Propriétés statiques en premier
    static defaultProps = {};

    // État du composant
    state = {};

    // Méthodes du cycle de vie
    componentDidMount() {}

    // Méthodes privées personnalisées
    handleSomething = () => {};

    // Méthodes privées
    #loadData = async () => {}

    // Méthodes publiques
    FonctionPublique = () => {};

    // Render en dernier - Ou dans un fichier séparé (index.js) si le composant est complexe
    render() {}
}
```

<details>
<summary>Exemple complet de conformité</summary>

### Exemple complet

```javascript
// 1er bloc - DÉPENDANCES EXTERNES - React, React Native, puis autres libs
import * as React from 'react';                             // React en premier
import { View, Text } from 'react-native';                  // React Native ensuite
import LinearGradient from 'react-native-linear-gradient';  // Autres libs externes

// 2e bloc - FICHIERS LOCAUX + MANAGERS
import styles from './style';                               // Fichiers locaux (styles, back)
import BackComponent from './back';                         // Logique métier locale
import user from 'Managers/UserManager';                    // Grosses dépendances internes
import langManager from 'Managers/LangManager';             // (Managers principaux)

// 3e bloc - AUTRES DÉPENDANCES - Composants, utils, etc.
import { Button } from 'Interface/Components';              // Composants d'interface
import { GetLocalTime } from 'Utils/Time';                  // Utilitaires et helpers

// CONSTANTES - Début de fichier - Majuscules avec underscores
const MAX_RETRY_COUNT = 5;                                  // Valeurs numériques
const API_BASE_URL = 'https://api.gamelife.com';            // URLs et endpoints

class MyComponent extends React.Component {                 // CLASSE - PascalCase pour fichiers et classes
    static defaultProps = {};                               // Propriétés statiques en premier - Props par défaut

    state = {                                               // ÉTAT DU COMPOSANT
        isLoading: false,                                   // camelCase pour variables
        userData: null,                                     // noms en anglais
        errorMessage: ''                                    // descriptifs et précis
    };

    // Commencer avec les méthodes du cycle de vie
    componentDidMount() {                                   // Hooks React standard
        this.#loadUserData();                                // Initialisation
    }

    // Ensuite les méthodes privées
    #loadUserData = async () => {                            // Fonctions privées en camelCase
        // Early return plutôt qu'imbrication
        if (!user.IsConnected()) {                          // Éviter les if imbriqués
            this.setState({ errorMessage: 'User not connected' });
            return;                                         // Return anticipé plutôt que else ou if imbriqués
        }

        try {
            const data = await this.fetchData();            // Gestion async/await
            this.setState({ userData: data });              // Mise à jour état
        } catch (error) {
            this.handleError(error);                        // Délégation ou gestion d'erreur
        }
    };

    handleError = (error) => {                              // Méthodes utilitaires privées
        console.error('Error loading data:', error);        // Logging des erreurs
        this.setState({ errorMessage: error.message });     // Affichage utilisateur
    };

    // Méthodes publiques - PascalCase
    RefreshData = () => {                                   // Fonctions publiques PascalCase
        this.#loadUserData();                                // API publique du composant
    };

    // Render en dernier, ou dans un fichier séparé si le composant est complexe
    render() {
        const { isLoading, userData, errorMessage } = this.state; // Destructuring

        return (
            <View style={styles.container}>               {/* Composants JSX */}
                <Text style={styles.title}>               {/* Single quotes préférées */}
                    {'GameLife Dashboard'}
                </Text>
                {errorMessage && (                         // Rendu conditionnel
                    <Text style={styles.error}>
                        {errorMessage}
                    </Text>
                )}
            </View>
        );
    }
}

export default MyComponent;
```

</details>
