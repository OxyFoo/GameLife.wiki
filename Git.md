# GameLife – Convention Git

## 🌿 Branches

Travaillez toujours à partir de `dev`.

- `feature/*` : Ajout/modif de fonctionnalité
- `bugfix/*` : Correction de bug
- `hotfix/*` : Correction urgente (production)

Branche protégées : `dev`, `test`, `prod`

- Flux normal : feature → dev → [test] → prod
- Urgence : hotfix → prod (+ merge vers dev)

## ✅ Commits – Format recommandé (Conventional Commits)

Format : `type(scope): message`

Exemples :
```
feat(calendar): add day selection
fix(auth): resolve login timeout
chore: update dependencies
```

Types courants :
- feat : nouvelle fonctionnalité
- fix : correction de bug
- chore : tâche interne
- docs : documentation
- style : formatage/code style
- refactor : amélioration du code
- test : ajout ou modif de tests
- build : dépendances ou build system
- ci : config CI/CD
- perf : amélioration des performances

+ breaking change ? ➜ ajouter dans le corps :
BREAKING CHANGE: description

Plus d’infos : https://www.conventionalcommits.org