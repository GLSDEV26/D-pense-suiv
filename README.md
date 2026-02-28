# 💸 Mes Dépenses — Application mobile iPhone

Application web progressive (PWA) de suivi de dépenses quotidiennes, optimisée pour iPhone. Fonctionne directement depuis Safari, sans installation depuis l'App Store.

## ✨ Fonctionnalités

- ➕ **Saisie rapide** — montant, description, catégorie en quelques secondes
- 📅 **Date automatique** — heure et date enregistrées à l'instant de la saisie
- 📊 **Vue mensuelle** — graphique des 14 derniers jours + répartition par catégorie
- 📋 **Liste des transactions** — groupées par jour, avec glisser pour supprimer
- 🗓️ **Navigation entre mois** — glisser gauche/droite sur le header
- 💾 **Export JSON** — sauvegarde de toutes les dépenses en fichier local
- 📥 **Import JSON** — restauration sans doublons

## 📱 Installation sur iPhone (écran d'accueil)

1. Ouvre **Safari** sur iPhone
2. Va sur l'URL de ton GitHub Pages (ex: `https://tonusername.github.io/depenses-app`)
3. Appuie sur le bouton **Partager** (carré avec flèche)
4. Sélectionne **"Sur l'écran d'accueil"**
5. L'app apparaît comme une vraie application, en plein écran !

## 🚀 Déploiement GitHub Pages

1. Crée un dépôt GitHub (public ou privé)
2. Upload les fichiers de ce projet
3. Va dans **Settings → Pages**
4. Source : `Deploy from a branch` → branche `main` → dossier `/ (root)`
5. Sauvegarde → ton app est en ligne en 1-2 minutes !

## 📁 Structure du projet

```
depenses-app/
├── index.html        # Application complète (HTML + CSS + JS)
├── manifest.json     # Manifest PWA (icône, nom, plein écran)
├── sw.js             # Service Worker (mode hors-ligne)
└── README.md         # Ce fichier
```

## 💾 Sauvegarde des données

Les données sont stockées dans le **localStorage** de Safari.
- **Sauvegarder** : bouton 📤 → télécharge un fichier `.json` dans tes Fichiers iPhone
- **Restaurer** : bouton 📥 → sélectionne ton fichier `.json`
- Conseil : stocke le fichier dans **iCloud Drive** pour une sauvegarde automatique

## 🗂️ Catégories disponibles

| Emoji | Catégorie |
|-------|-----------|
| ⛽ | Transport |
| 🛒 | Courses |
| 🍽️ | Restaurant |
| 💊 | Santé |
| 🎮 | Loisirs |
| 👕 | Vêtements |
| 🏠 | Maison |
| 📦 | Autre |

## 🛠️ Technologies

- HTML5 / CSS3 / JavaScript Vanilla
- PWA (Progressive Web App) — manifest + service worker
- localStorage pour la persistance des données
- Aucune dépendance externe (fonts Google uniquement)

---

Made with ❤️ — optimisé iPhone, fonctionne hors-ligne
