# Live Graphics

Application web professionnelle pour la création et la diffusion d'habillages graphiques live (timers, lower-thirds, crédits, etc.) pour des streams et événements.

## 🎯 Fonctionnalités

### MVP
- ✅ **Gestion de projets** : Créer, dupliquer, supprimer, importer/exporter
- ✅ **Rundown** : Liste ordonnée de graphiques avec drag & drop
- ✅ **Preview & Live** : Deux sorties indépendantes pour prévisualiser avant diffusion
- ✅ **Outputs multiples** : Créer plusieurs sorties configurables
- ✅ **Types de graphiques** :
  - ⏱️ Big Timer (compte à rebours / chronomètre)
  - 📊 Lower Third (nom, titre, sous-titre)
  - 💬 Message plein écran
  - 🎬 Crédits (scroll vertical)
  - 📱 QR Code (avec label)
  - 🕐 Horloge (heure du jour)
  - 🎨 Mire de test (barres, grille, zones safe, damier alpha)
- ✅ **Thèmes** : Personnalisation des couleurs et typographie
- ✅ **Variables** : Variables dynamiques texte et listes
- ✅ **Synchronisation** : Temps réel entre Control Room et sorties (BroadcastChannel)
- ✅ **PWA** : Fonctionne offline après premier chargement
- ✅ **Animations** : Fade, slide (up, down, left, right)

## 🚀 Déploiement sur GitHub Pages

### Méthode 1 : Upload ZIP

1. Téléchargez le fichier `live-graphics.zip`
2. Extrayez le contenu dans votre repository GitHub
3. Activez GitHub Pages dans les paramètres du repository
4. L'application sera disponible à `https://votre-username.github.io/votre-repo/`

### Méthode 2 : Build depuis les sources

```bash
# Installation des dépendances
npm install

# Build de production
npm run build

# Le dossier 'dist' contient tous les fichiers statiques
# Copiez le contenu de 'dist' dans votre repo GitHub
```

## 📖 Guide d'utilisation

### 1. Créer un projet

1. Ouvrez l'application
2. Cliquez sur "Nouveau projet"
3. Donnez un nom à votre projet
4. Le projet s'ouvre automatiquement dans la Control Room

### 2. Ajouter des graphiques

1. Dans le Rundown (panneau gauche), cliquez sur "Ajouter"
2. Choisissez le type de graphique
3. Le graphique apparaît dans la liste
4. Cliquez dessus pour éditer ses propriétés (panneau central)

### 3. Diffuser en live

1. Sélectionnez un graphique dans le Rundown
2. Cliquez sur "To Preview" pour prévisualiser
3. Ouvrez la fenêtre Preview (bouton "Preview" en haut)
4. Quand vous êtes prêt, cliquez sur "To Live"
5. Ouvrez la fenêtre Live (bouton "Live" en haut)

### 4. Utiliser dans OBS/VMix

1. Dans OBS, ajoutez une source "Browser"
2. URL : copiez l'URL de la page Live ou Output
3. Résolution : 1920x1080 (ou votre résolution)
4. Cochez "Shutdown source when not visible" pour économiser les ressources
5. Le graphique apparaît transparent sur votre stream

### 5. Variables dynamiques

1. Dans le panneau Variables (droite), cliquez sur "+"
2. Créez une variable (ex: `speaker_name`)
3. Dans les propriétés d'un graphique, utilisez `{{speaker_name}}`
4. La valeur sera remplacée automatiquement

### 6. Exporter/Importer

**Exporter :**
1. Page d'accueil → Clic sur l'icône "Download" du projet
2. Un fichier JSON est téléchargé

**Importer :**
1. Page d'accueil → Bouton "Importer"
2. Sélectionnez le fichier JSON
3. Le projet est ajouté à votre liste

## 🎨 Personnalisation

### Thèmes

Les thèmes sont définis dans `src/themes.ts`. Pour créer un nouveau thème :

```typescript
export const myTheme: Theme = {
  id: 'my-theme',
  name: 'Mon Thème',
  colors: {
    primary: '#6366f1',
    secondary: '#8b5cf6',
    // ...
  },
  // ...
};
```

### Nouveau type de graphique

1. Créer le composant dans `src/graphics/`
2. L'ajouter dans `GraphicRenderer.tsx`
3. Définir les propriétés dans `types.ts`
4. Ajouter les contrôles dans `PropertiesPanel.tsx`

## 🔧 Développement

```bash
# Mode développement
npm run dev

# Build de production
npm run build

# Preview du build
npm run preview

# Lint
npm run lint
```

## 📁 Structure du projet

```
live-graphics/
├── src/
│   ├── components/       # Composants réutilisables
│   ├── graphics/         # Composants graphiques
│   ├── pages/           # Pages principales
│   ├── db.ts            # Base de données IndexedDB
│   ├── store.ts         # State management (Zustand)
│   ├── types.ts         # Types TypeScript
│   └── themes.ts        # Thèmes
├── public/              # Assets statiques
└── dist/                # Build de production
```

## 🌐 Technologies utilisées

- **React 18** : Framework UI
- **TypeScript** : Typage statique
- **Vite** : Build tool ultra-rapide
- **Zustand** : State management
- **Dexie.js** : Base de données IndexedDB
- **@dnd-kit** : Drag & drop
- **TailwindCSS** : Styling (via classes inline)
- **Lucide React** : Icônes
- **QRCode** : Génération de QR codes
- **Vite PWA** : Service Worker

## 🎯 Roadmap

### Version 2.0 (Futures fonctionnalités)

- [ ] Video playback (MP4/WebM)
- [ ] Audio playback (MP3/WAV)
- [ ] Animated backgrounds
- [ ] Celebration effects (confetti)
- [ ] Lyrics (navigation phrase par phrase)
- [ ] Now/Next/Then agenda
- [ ] API locale pour contrôle externe
- [ ] WebRTC P2P pour contrôle réseau

## 📝 Licence

MIT License - Libre d'utilisation pour tous projets

## 🤝 Contribution

Les contributions sont les bienvenues ! N'hésitez pas à ouvrir une issue ou une pull request.

## 💡 Support

Pour toute question ou problème, ouvrez une issue sur GitHub.

---

Made with ❤️ for live production
