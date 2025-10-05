# QCM Interactif - Bloc 2 : Formation Pharmacien

Application de QCM interactif pour la formation pharmaceutique sur le Bloc 2 : Actualisation du métier du pharmacien.

## 📚 Thèmes couverts

- **Femme enceinte** : Conseils pharmaceutiques et précautions
- **Opioïdes antalgiques** : Bonnes pratiques et sécurité
- **Asthme** : Suivi officinal et éducation thérapeutique
- **AVK** (Anti-Vitamine K) : Gestion et précautions
- **AOD** (Anticoagulants Oraux Directs) : Modalités de prise

## ✨ Fonctionnalités

- ✅ 15 questions (choix simple et multiple)
- ⏱️ Chronométrage automatique
- 📊 Statistiques par catégorie
- 💡 Explications détaillées après chaque réponse
- 🎯 Feedback immédiat et progression visuelle
- 🔄 Possibilité de recommencer

## 🚀 Installation et lancement

### Prérequis
- Node.js 18+
- npm ou yarn

### Installation des dépendances

```bash
npm install
```

### Développement local

```bash
npm run dev
```

L'application sera accessible sur `http://localhost:5173`

### Build de production

```bash
npm run build
```

### Prévisualisation du build

```bash
npm run preview
```

## 📦 Déploiement sur Vercel

### Option 1 : Via l'interface Vercel

1. Créez un compte sur [Vercel](https://vercel.com)
2. Importez votre repository GitHub
3. Vercel détectera automatiquement la configuration Vite
4. Déployez !

### Option 2 : Via CLI Vercel

```bash
# Installer Vercel CLI
npm i -g vercel

# Se connecter
vercel login

# Déployer
vercel --prod
```

## 📋 Déploiement sur Git

```bash
# Initialiser le repository
git init

# Ajouter tous les fichiers
git add .

# Créer le commit initial
git commit -m "Initial commit: QCM Bloc 2 Formation Pharmacien"

# Ajouter le remote (remplacer par votre URL)
git remote add origin https://github.com/votre-username/qcm-bloc2-formation.git

# Push sur GitHub
git push -u origin main
```

## 🛠️ Technologies utilisées

- **React 18** - Framework UI
- **TypeScript** - Typage statique
- **Vite** - Build tool ultra-rapide
- **Tailwind CSS** - Framework CSS utility-first
- **Lucide React** - Icônes modernes
- **Vercel** - Plateforme de déploiement

## 📄 Structure du projet

```
qcm-bloc2-formation/
├── src/
│   ├── components/
│   │   └── QCMBloc2.tsx      # Composant principal du QCM
│   ├── App.tsx                # Composant racine
│   ├── main.tsx               # Point d'entrée
│   └── index.css              # Styles Tailwind
├── public/                    # Assets statiques
├── index.html                 # Template HTML
├── package.json               # Dépendances
├── tsconfig.json              # Configuration TypeScript
├── vite.config.ts             # Configuration Vite
├── tailwind.config.js         # Configuration Tailwind
├── postcss.config.js          # Configuration PostCSS
├── vercel.json                # Configuration Vercel
└── README.md                  # Documentation

```

## 👨‍⚕️ Auteur

**Contenu réalisé par le Docteur Dan Amzallag**

## 📝 Licence

Ce projet est sous licence privée. Tous droits réservés.

---

**© 2025 - QCM Formation Pharmacien - Bloc 2**
