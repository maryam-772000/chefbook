# ChefBook 🍽️

Application web & mobile responsive de recettes, construite avec **HTML / CSS / JavaScript vanilla** et l'API gratuite [TheMealDB](https://www.themealdb.com).

## ✨ Fonctionnalités

- **4 écrans** avec navigation et bouton retour contextuel
- **Responsive** : s'adapte parfaitement du mobile au desktop
- **Aucune dépendance** : zéro framework, zéro build tool — un seul fichier HTML

## 🌐 APIs consommées

| # | API | Endpoint |
|---|-----|----------|
| 1 | Liste des catégories | `GET /categories.php` |
| 2 | Filtrer par catégorie | `GET /filter.php?c={category}` |
| 3 | Recherche par nom | `GET /search.php?s={name}` |
| 4 | Détail d'un plat | `GET /lookup.php?i={id}` |

## 📱 Écrans

1. **Accueil** — Hero card + grille des catégories
2. **Liste des plats** — Cartes horizontales filtrées par catégorie
3. **Détail** — Image + onglets Ingrédients / Instructions + lien YouTube
4. **Recherche** — Résultats par mot-clé (en anglais)

## 🚀 Lancement

```bash
# Cloner le dépôt
git clone https://github.com/votre-username/chefbook.git
cd chefbook

# Ouvrir directement dans le navigateur
open chefbook.html

# Ou servir localement
npx serve .
# ou
python -m http.server 8080
```

## 🛠️ Technologies

- **HTML5 / CSS3 / JavaScript ES6+** — vanilla, sans framework
- **API REST** : TheMealDB (gratuite, sans clé API)
- **Polices** : Syne + Nunito (Google Fonts)
- **Icônes** : Tabler Icons

## 📁 Structure

```
chefbook/
├── chefbook.html   ← Application complète (tout-en-un)
└── README.md
```

## 📄 Licence

MIT
