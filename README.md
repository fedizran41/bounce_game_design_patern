# Bounce Quest

## Description
Brève description du jeu et de ses fonctionnalités principales.

## Membres du Groupe
- Fedi Zran  
- Fadwa Zran  
- Lamis Sfaxi  
- May Besbes  

## Technologies Utilisées
- **React 18** : Framework UI avec hooks  
- **TypeScript** : Typage statique et interfaces  
- **Canvas HTML5** : Rendu graphique 2D  
- **Web Audio API** : Effets sonores 8-bit  
- **Tailwind CSS** : Styles et design system  

## Installation

### Prérequis
- Node.js 18+  
- npm ou yarn  
- Navigateur moderne (Chrome, Firefox, Edge, Safari)  

### Étapes
1. Cloner le dépôt : `git clone [URL]`  
2. Installer les dépendances : `npm install` ou `yarn install`  
3. Lancer le serveur de développement : `npm run dev` ou `yarn dev`  
4. Ouvrir le jeu dans le navigateur à l'adresse indiquée (par défaut `http://localhost:5173`)  

## Utilisation
- Flèches directionnelles : Déplacement  
- Espace : Saut  
- Échap : Pause  

## Structure du Projet

📦 platformer-game/  
├── 📁 public/  
│   ├── favicon.png  
│   └── robots.txt  
│  
├── 📁 src/  
│   ├── 📁 components/  
│   │   ├── 📁 game/  
│   │   │   ├── BackgroundMusic.tsx      # Gestion audio  
│   │   │   ├── GameCanvas.tsx           # Canvas principal (State Pattern)  
│   │   │   ├── GameLog.tsx              # Système de logging (Observer)  
│   │   │   ├── GameMenu.tsx             # Menu pause  
│   │   │   ├── GameOverScreen.tsx       # Écran game over  
│   │   │   ├── GameUI.tsx               # HUD (Score, Vies)  
│   │   │   ├── LevelCompleteScreen.tsx  # Écran victoire  
│   │   │   ├── MainMenu.tsx             # Menu principal  
│   │   │   └── TouchControls.tsx        # Contrôles tactiles  
│   │   │  
│   │   ├── 📁 ui/                       # Composants shadcn/ui  
│   │   │   ├── button.tsx  
│   │   │   ├── card.tsx  
│   │   │   ├── badge.tsx  
│   │   │   └── ... (autres composants UI)  
│   │   │  
│   │   └── NavLink.tsx                  # Navigation  
│   │  
│   ├── 📁 game/  
│   │   └── levels.ts                    # Définition des niveaux (Factory, Composite)  
│   │  
│   ├── 📁 hooks/  
│   │   ├── use-mobile.tsx  
│   │   └── use-toast.ts  
│   │  
│   ├── 📁 lib/  
│   │   └── utils.ts                     # Utilitaires  
│   │  
│   ├── 📁 pages/  
│   │   ├── Index.tsx                    # Page principale du jeu  
│   │   ├── DesignPatterns.tsx           # Documentation patterns  
│   │   └── NotFound.tsx                 # Page 404  
│   │  
│   ├── 📁 types/  
│   │   └── game.ts                      # Interfaces TypeScript  
│   │  
│   ├── 📁 utils/  
│   │   └── soundEffects.ts              # Effets sonores (Observer)  
│   │  
│   ├── App.tsx                          # Composant racine  
│   ├── main.tsx                         # Point d'entrée  
│   └── index.css                        # Styles globaux  
│  
├── 📄 tailwind.config.ts                # Configuration Tailwind  
├── 📄 vite.config.ts                     # Configuration Vite  
├── 📄 tsconfig.json                      # Configuration TypeScript  
└── 📄 package.json                       # Dépendances  
