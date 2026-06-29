# TP02 — Calculatrice & Navigation entre écrans

**Android Natif — Java**  
**ENSET Mohammedia | Master 1 BDCC | Développement Mobile Multi-Plateforme**

---

Ce TP comporte deux séries indépendantes, chacune explorant des concepts différents du développement Android natif. J'ai choisi de les garder dans des projets séparés pour éviter les conflits de configuration.

## Série A — Calculatrice scientifique

**Dossier :** `SeriesA-Calculator/Calculator/`

L'objectif était de développer une calculatrice avec deux modes d'affichage selon l'orientation de l'écran.

### Fonctionnalités

- **Mode portrait** : Calculatrice simple avec les opérations de base (+, -, x, /), changement de signe, pourcentage et remise à zéro. Les boutons suivent un design sombre inspiré de l'interface iOS.
- **Mode paysage** : Calculatrice scientifique avec fonctions trigonométriques (sin, cos, tan), logarithmes (log, ln), exponentielle, racine carrée, constante π, parenthèses et évaluation d'expressions complètes.
### Gestion de l'orientation

J'ai utilisé `configChanges="orientation|screenSize"` dans le manifest pour intercepter les changements de configuration. Quand l'écran pivote, une nouvelle activité est lancée (`PortraitActivity` ↔ `LandscapeActivity`) avec préservation de l'état de calcul. Ce n'était pas la solution la plus évidente au début, mais elle permet d'avoir deux layouts complètement différents sans duplication.

L'évaluateur d'expressions utilise l'algorithme Shunting-yard avec une pile d'opérandes et d'opérateurs, ce qui permet de gérer les priorités opératoires et les fonctions imbriquées.

### Captures

**Portrait**

![portrait-vide](./SeriesA-Calculator/screenshots/calculator-portrait-vide.png)

![portrait-calcul](./SeriesA-Calculator/screenshots/calculator-portrait-calcul.png)

**Paysage**

![landscape-vide](./SeriesA-Calculator/screenshots/calculator-landscape-vide.png)

![landscape-calcul](./SeriesA-Calculator/screenshots/calculator-landscape-calcul.png)

---

## Série B — Splash Screen, Navigation & Internationalisation

**Dossier :** `SeriesB-SplashNavigation/SplashLogin/`

Cette série couvre la navigation entre activités, le splash screen et l'internationalisation.

### Fonctionnalités

- **SplashActivity** : Écran de démarrage avec logo et barre de progression. Après 3 secondes, redirection vers le formulaire de connexion.
- **FirstActivity** : Formulaire de connexion avec validation des champs. Si les champs sont vides, un message d'erreur s'affiche dans la langue courante.
- **SecondActivity** : Affiche les informations de connexion reçues via Bundle. Utilise également le splash screen API d'AndroidX.
- **Internationalisation** : L'application est traduite en trois langues — français, anglais et arabe (avec support RTL activé dans le manifest). Les chaînes sont externalisées dans `values/`, `values-fr/` et `values-ar/`.
- **Lifecycle** : Des Toasts sur onCreate, onStart, onRestart, onStop, onDestroy, onPause permettent de visualiser le cycle de vie des activités, ce qui m'a aidé à comprendre le fonctionnement des transitions.

### Captures

![splash-1](./SeriesB-SplashNavigation/screenshots/splash-1.png)

![splash-2](./SeriesB-SplashNavigation/screenshots/splash-2.png)

![splash-3](./SeriesB-SplashNavigation/screenshots/splash-3.png)

---

## Build

Chaque projet est indépendant avec son propre wrapper Gradle :

```bash
cd SeriesA-Calculator/Calculator
./gradlew assembleDebug

cd ../../SeriesB-SplashNavigation/SplashLogin
./gradlew assembleDebug
```

Le support de cours (PDF) pour cette séance est disponible dans le dossier `resources/`.
