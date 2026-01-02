# Guide de Déploiement sur GitHub Pages

## Déploiement Rapide (3 étapes)

### 1. Créer un repository GitHub

1. Allez sur https://github.com/new
2. Nom du repository : `live-graphics` (ou autre)
3. Public ou Private (les deux fonctionnent)
4. Ne pas initialiser avec README, .gitignore, ou licence
5. Cliquez sur "Create repository"

### 2. Uploader les fichiers

**Option A : Interface Web (Simple)**

1. Sur la page de votre repo GitHub, cliquez sur "uploading an existing file"
2. Extrayez le contenu de `live-graphics.zip`
3. Glissez-déposez TOUS les fichiers (y compris `.nojekyll`)
4. Commit message : "Initial commit"
5. Cliquez sur "Commit changes"

**Option B : Git CLI (Avancé)**

```bash
# Extraire le ZIP
unzip live-graphics.zip
cd live-graphics

# Initialiser Git
git init
git add .
git commit -m "Initial commit"

# Connecter au repository
git remote add origin https://github.com/VOTRE-USERNAME/VOTRE-REPO.git
git branch -M main
git push -u origin main
```

### 3. Activer GitHub Pages

1. Dans votre repo, allez dans **Settings** → **Pages**
2. Source : **Deploy from a branch**
3. Branch : **main** / **/ (root)**
4. Cliquez sur **Save**
5. Attendez 1-2 minutes

✅ Votre app sera disponible à : `https://VOTRE-USERNAME.github.io/VOTRE-REPO/`

---

## Vérification du Déploiement

### Checklist
- [ ] La page d'accueil s'affiche correctement
- [ ] Vous pouvez créer un nouveau projet
- [ ] La Control Room fonctionne
- [ ] Les fenêtres Preview/Live s'ouvrent
- [ ] Les graphiques s'affichent correctement
- [ ] L'application fonctionne offline (après premier chargement)

### En cas de problème

**Page blanche ou 404 ?**
- Vérifiez que le fichier `.nojekyll` est présent à la racine
- Vérifiez que vous avez bien uploadé TOUS les fichiers
- Attendez 2-3 minutes, GitHub Pages peut mettre du temps

**Les routes ne fonctionnent pas ?**
- Normal avec HashRouter : les URLs contiennent `#/`
- Exemple : `https://votre-site.github.io/live-graphics/#/control/123`

**Les assets ne chargent pas ?**
- Vérifiez le dossier `assets/` est bien présent
- Ouvrez la console du navigateur (F12) pour voir les erreurs

---

## Utilisation dans OBS/VMix

### Configuration OBS

1. Ajoutez une source "Browser"
2. Propriétés :
   - **URL** : Copiez l'URL de votre page Live
     (Ex: `https://votre-user.github.io/live-graphics/#/live/PROJECT_ID`)
   - **Largeur** : 1920
   - **Hauteur** : 1080
   - **FPS** : 30
3. Cochez :
   - ✅ "Shutdown source when not visible"
   - ✅ "Refresh browser when scene becomes active"
4. Cliquez sur OK

### Workflow Streaming

1. Ouvrez la **Control Room** dans votre navigateur
2. Créez vos graphiques
3. Cliquez sur "To Preview" pour prévisualiser
4. Ouvrez la fenêtre **Live** (bouton en haut)
5. Copiez l'URL de la fenêtre Live
6. Configurez cette URL dans OBS
7. Dans la Control Room, cliquez sur "To Live" pour diffuser

---

## Mise à Jour de l'Application

Pour mettre à jour après modification :

```bash
# Si vous avez fait des changements dans le code source
npm run build

# Upload les nouveaux fichiers dans le dossier dist/
# Via l'interface GitHub ou :
git add dist/*
git commit -m "Update"
git push
```

GitHub Pages se met à jour automatiquement après quelques minutes.

---

## Astuce Pro : Domaine Personnalisé

Pour utiliser votre propre domaine (ex: `graphics.votre-domaine.com`) :

1. Settings → Pages → Custom domain
2. Entrez votre domaine
3. Configurez vos DNS chez votre hébergeur :
   ```
   Type: CNAME
   Name: graphics
   Value: VOTRE-USERNAME.github.io
   ```
4. Attendez la propagation DNS (jusqu'à 24h)

---

## Support & Contributions

- 📖 Documentation complète : README.md
- 🐛 Issues : https://github.com/VOTRE-USERNAME/VOTRE-REPO/issues
- 💡 Suggestions bienvenues !

---

Made with ❤️ for live production
