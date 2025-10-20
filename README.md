# Thierry Foulon - Site Web Photographe

Site web moderne et élégant pour Thierry Foulon, photographe professionnel basé à Paris et Lyon.

## 🎨 Caractéristiques

- **Design Moderne**: Interface épurée et élégante qui met en valeur le travail photographique
- **Responsive**: Optimisé pour tous les appareils (desktop, tablette, mobile)
- **Animations Fluides**: Transitions et animations soignées pour une expérience utilisateur premium
- **Navigation Intuitive**: Menu de navigation sticky avec effet de scroll
- **Portfolio Organisé**: Sections dédiées pour Portraits, Reportages et Natures Mortes
- **Formulaire de Contact**: Interface de contact complète et fonctionnelle
- **Performance Optimisée**: Code optimisé pour un chargement rapide

## 📂 Structure du Projet

```
thierry/
├── index.html          # Page principale
├── styles.css          # Styles CSS
├── script.js           # Scripts JavaScript
└── README.md          # Documentation
```

## 🚀 Installation et Utilisation

### Option 1: Ouverture Directe
Ouvrez simplement le fichier `index.html` dans votre navigateur web.

### Option 2: Serveur Local
Pour un meilleur rendu et tester toutes les fonctionnalités:

```bash
# Avec Python 3
python3 -m http.server 8000

# Avec Node.js (si npx est installé)
npx serve

# Avec PHP
php -S localhost:8000
```

Puis ouvrez `http://localhost:8000` dans votre navigateur.

## 🎯 Sections du Site

1. **Hero Section**: Accueil avec titre impactant et call-to-action
2. **Portfolio**: Présentation des trois catégories principales
   - Portraits
   - Reportages
   - Natures Mortes
3. **Clients**: Liste des collaborations prestigieuses
4. **À Propos**: Présentation de Thierry Foulon et son parcours
5. **Contact**: Formulaire de contact et informations

## 🎨 Personnalisation

### Couleurs
Les couleurs principales peuvent être modifiées dans `styles.css`:

```css
:root {
    --primary-color: #1a1a1a;      /* Noir principal */
    --secondary-color: #f5f5f5;     /* Gris clair */
    --accent-color: #c9a961;        /* Or/Doré */
    --text-primary: #1a1a1a;        /* Texte principal */
    --text-secondary: #666666;      /* Texte secondaire */
}
```

### Polices
Polices utilisées (Google Fonts):
- **Playfair Display**: Titres et éléments élégants
- **Inter**: Texte principal et corps de texte

## 📱 Responsive

Le site est entièrement responsive avec des breakpoints pour:
- Mobile: < 480px
- Tablette: < 768px
- Desktop: < 1024px
- Large Desktop: > 1024px

## ✨ Fonctionnalités JavaScript

- Navigation sticky avec effet au scroll
- Menu mobile hamburger
- Smooth scroll pour les ancres
- Animations au scroll (Intersection Observer)
- Compteurs animés pour les statistiques
- Effets parallax subtils
- Gestion du formulaire de contact
- Optimisation des performances (debouncing)

## 🖼️ Ajout d'Images Réelles

Pour ajouter vos propres photos:

1. Créez un dossier `images/` à la racine
2. Ajoutez vos images dans ce dossier
3. Remplacez les placeholders dans `index.html`:

```html
<!-- Exemple pour le hero -->
<div class="hero" style="background-image: url('images/hero-background.jpg');">

<!-- Exemple pour le portfolio -->
<img src="images/portrait-1.jpg" alt="Portrait">
```

## 🔧 Améliorations Futures

- [ ] Galerie photo complète avec lightbox
- [ ] Intégration backend pour le formulaire de contact
- [ ] Système de gestion de contenu (CMS)
- [ ] Blog/Actualités
- [ ] Intégration Instagram API
- [ ] Mode sombre
- [ ] Multi-langue (FR/EN)
- [ ] SEO avancé avec meta tags dynamiques

## 📞 Support

Pour toute question ou personnalisation supplémentaire, n'hésitez pas à me contacter.

## 📄 Licence

Ce site web est créé pour Thierry Foulon Photographe. Tous droits réservés.

---

**Développé avec ❤️ pour mettre en valeur l'art photographique de Thierry Foulon**

