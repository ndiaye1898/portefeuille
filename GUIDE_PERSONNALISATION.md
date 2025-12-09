# 🎨 GUIDE DE PERSONNALISATION RAPIDE

## Fichiers à Modifier en Priorité

### 1️⃣ **index.html** - Les 5 Premières Modifications

#### Modification 1: Titre et Description Meta
```html
<!-- Ligne 7-10 (à chercher: "meta name="description"") -->
<title>Développeur Web & Mobile - Portfolio Professionnel</title>
<meta name="description" content="Portfolio professionnel de [VOS NOM], développeur web et mobile spécialisé en [VOS SPÉCIALITÉS]">
<meta name="keywords" content="développeur web, mobile, [VOS KEYWORDS]">
```

#### Modification 2: Nombre de Projets
```html
<!-- Ligne ~148: Changer 150 en votre nombre réel -->
<span class="purecounter" data-purecounter-end="45">0</span>
<span class="stat-label">Projets Réalisés</span>

<!-- Ligne ~153: Changer 5 en vos années d'expérience -->
<span class="purecounter" data-purecounter-end="6">0</span>
<span class="stat-label">Années d'Expérience</span>

<!-- Ligne ~158: Changer 98 en nombre de clients -->
<span class="purecounter" data-purecounter-end="30">0</span>
<span class="stat-label">Clients Satisfaits</span>
```

#### Modification 3: À Propos de Vous
```html
<!-- Ligne ~364: Remplacer ce texte -->
<h2>Bonjour, je suis Ndiaye Diouf - Développeur Web & Mobile</h2>
<p>JE CRÉE DES APPLICATIONS WEB ET MOBILES PERFORMANTES...
[METTEZ VOTRE DESCRIPTION ICI - 3-4 phrases sur vous]
</p>
```

#### Modification 4: Localisation de Contact
```html
<!-- Ligne ~2150: Remplacer par votre ville -->
<h4>Localisation</h4>
<p>Dakar, Sénégal</p>
<p>Afrique de l'Ouest</p>

<!-- Ligne ~2162: Remplacer par votre téléphone -->
<h4>Téléphone</h4>
<p>+221 77 XXX XXXX</p>

<!-- Ligne ~2173: Remplacer par votre email -->
<h4>Adresse Email</h4>
<p>contact@ndiaydiouf.com</p>
```

#### Modification 5: Compétences Techniques
```html
<!-- Lignes 800-900 environ: Mettez à jour selon vos vraies compétences -->
<!-- Cherchez "HTML/CSS" et remplacez par vos technologies -->
<!-- Modifiez les pourcentages (aria-valuenow="95") -->
```

---

## 🖼️ Remplacer les Images

### Photo de Profil
**Ancienne:** `assets/img/profile/profile-square-1.webp`
**Nouvelle:** Remplacez le fichier avec une photo carrée (au moins 500x500px)

### Images de Projets
**Dossier:** `assets/img/portfolio/`
**Fichiers à remplacer:**
- portfolio-1.webp → Votre projet 1
- portfolio-2.webp → Votre projet 2
- portfolio-10.webp → Votre projet 3
- portfolio-11.webp → Votre projet 4
- Etc.

**Format recommandé:**
- Format: WebP ou JPG
- Dimension: 800x600px minimum
- Poids: < 150KB

### Photos de Témoignages
**Dossier:** `assets/img/person/`
**Pour remplacer:**
- person-f-1.webp (femme 1)
- person-m-2.webp (homme 2)
- person-f-3.webp (femme 3)
- person-m-4.webp (homme 4)

---

## 📝 Modifier les Textes Clés

### Section À Propos
**Fichier:** index.html
**Lignes:** ~360-380

Remplacez le texte par votre histoire personnelle:
- D'où venez-vous?
- Comment avez-vous commencé?
- Qu'est-ce qui vous distingue?
- Votre vision professionnelle?

### Section Services
**Fichier:** index.html
**Lignes:** ~1600-1700

Pour chaque service (6 au total):
1. Titre du service
2. Description courte
3. Icône (garder ou changer avec Bootstrap Icons)

### Témoignages
**Fichier:** index.html
**Lignes:** ~2100-2200

Remplacez par vos vrais clients:
```html
<!-- Template -->
<div class="testimonial-item">
  <div class="stars">
    <i class="bi bi-star-fill"></i> x 5 (ou 4 si vous préférez)
  </div>
  <p>VOTRE TÉMOIGNAGE ICI</p>
  <div class="testimonial-profile">
    <img src="assets/img/person/[IMAGE]">
    <div>
      <h3>NOM CLIENT</h3>
      <h4>TITRE/FONCTION</h4>
    </div>
  </div>
</div>
```

---

## 🔗 Remplacer les Liens

### Liens Réseau Sociaux
**Cherchez et remplacez:**
```html
<!-- Navigation -->
<a href="#" class="twitter"><i class="bi bi-twitter-x"></i></a>
```

Par:
```html
<a href="https://twitter.com/[VOTRE_USERNAME]" class="twitter"><i class="bi bi-twitter-x"></i></a>
```

Faites pareil pour:
- LinkedIn
- GitHub
- Instagram
- Facebook

### Lien Télécharger CV
```html
<!-- Ligne ~439 environ -->
<a href="#" class="btn btn-outline">Télécharger CV</a>
```

Remplacer par:
```html
<a href="assets/docs/CV_NdiayeDiouf.pdf" class="btn btn-outline">Télécharger CV</a>
```

---

## 💻 Formulaire de Contact

### Configurer le Backend
**Fichier:** `forms/contact.php`

Ouvrez le fichier et cherchez:
```php
$contact_email = "info@example.com";
```

Remplacez par votre email:
```php
$contact_email = "votre@email.com";
```

### Solution Alternative (Gratuite)
Si vous ne voulez pas gérer PHP:

1. Utilisez **Formspree**:
   - Allez sur https://formspree.io/
   - Créez un compte gratuit
   - Récupérez votre endpoint
   - Modifiez le formulaire action

2. Ou utilisez **EmailJS**:
   - Intégration JavaScript
   - Gratuit jusqu'à 200 emails/mois

---

## 🎨 Modifier les Couleurs

**Fichier:** `assets/css/main.css`

### Couleurs Principales
Cherchez les variables ou remplacez les couleurs:
```css
--primary-color: #005BAC; /* Bleu principal */
--secondary-color: #00D4FF; /* Cyan secondaire */
--dark: #1a1a1a;
--light: #f5f5f5;
```

Les couleurs actuelles sont:
- Bleu: `#005BAC`
- Cyan: `#00D4FF`
- Noir: `#1a1a1a`
- Blanc: `#ffffff`

---

## 📱 Vérifier le Responsive

**Testez sur:**
1. **Mobile**: iPhone 12 (390x844)
2. **Tablette**: iPad (768x1024)
3. **Desktop**: 1920x1080

**Outils de test:**
- Chrome DevTools (F12)
- Firefox Developer Tools
- ResponsiveDesignChecker.com

---

## ✅ Checklist Finale

Avant de publier, vérifiez:

- [ ] Tous les textes en français correct
- [ ] Photo de profil mise à jour
- [ ] Photos de projets ajoutées
- [ ] Témoignages remplacés
- [ ] Email de contact vérifié
- [ ] Liens réseaux sociaux corrects
- [ ] Formulaire contact testé
- [ ] Pas de "placeholder" ou "lorem ipsum"
- [ ] URL et titre page valides
- [ ] Pas de liens cassés
- [ ] Performance optimale (Lighthouse > 90)

---

## 🚀 Étapes de Déploiement

### 1. Préparation Locale
```bash
# Testez localement d'abord
# Ouvrez index.html dans navigateur
# Vérifiez tous les liens, images, formulaires
```

### 2. Netlify (Gratuit & Recommandé)
```bash
# Option 1: Connecter GitHub
# - Poussez sur GitHub
# - Connectez à Netlify
# - Déploiement auto

# Option 2: Drag & Drop
# - Zippez le dossier
# - Déposez sur Netlify.com
# - C'est tout!
```

### 3. Domaine Personnalisé
```bash
# Sur Netlify: Settings > Domain management
# Achetez domaine sur Namecheap, GoDaddy, etc.
# Configurez DNS vers Netlify
```

---

## 📊 Après le Lancement

### Analytics (Google)
```html
<!-- Ajoutez dans le <head> -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXX'); // Remplacez XXXXX
</script>
```

### SEO
1. Google Search Console
2. Sitemap.xml
3. Meta descriptions
4. Alt text sur images

---

## 🎯 Prochaines Étapes

**Court terme (1-2 semaines):**
- ✅ Personnaliser contenu
- ✅ Ajouter images/projets
- ✅ Tester et vérifier

**Moyen terme (1-2 mois):**
- 📝 Ajouter blog/articles
- 📊 Configurer analytics
- 🔍 Optimiser SEO

**Long terme (6+ mois):**
- 📈 Ajouter nouveaux projets
- ⭐ Récolter témoignages
- 🚀 Promouvoir sur réseaux

---

**💡 Besoin d'aide?**
Relisez le README_FR.md ou NOTES_IMPORTANTES.md pour plus de détails.

**📅 Dernière mise à jour:** 10 novembre 2025
