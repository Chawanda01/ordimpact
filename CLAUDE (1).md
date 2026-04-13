# CLAUDE.md — ORD'IMPACT Website Project

> Ce fichier guide Claude Code dans le développement du site vitrine de **ORD'IMPACT**, société de services en accompagnement et organisation administrative, basée à Cayenne, Guyane française.

---

## 🏢 Contexte métier

| Champ | Valeur |
|---|---|
| **Société** | ORD'IMPACT |
| **Statut** | Micro-entreprise (auto-entrepreneur) |
| **SIRET** | 103 314 258 00015 |
| **Gérante** | Chawanda |
| **Adresse** | 44 Rue Albert Darnal, 97300 Cayenne, Guyane française |
| **Email** | ordimpact@gmail.com |
| **Téléphone** | 0694 47 33 22 |
| **Positionnement** | Premium — accompagnement administratif haut de gamme |

### Services proposés

ORD'IMPACT offre un accompagnement complet aux particuliers et aux entreprises dans les domaines suivants :

- **Assistance administrative** : démarches fiscales, aides au logement, rendez-vous en préfecture, DPAE, démarches d'emploi
- **Rédaction de documents** : contrats, courriers, lettres de motivation, documents juridiques
- **Rédaction de CV** et lettres de candidature professionnelles
- **Services numériques** : montage vidéo, retouche photo, création de contenu réseaux sociaux
- **Organisation & secrétariat** : gestion administrative externalisée pour TPE/PME
- **Conseil B2B** : accompagnement à la structuration administrative des entreprises

---

## 🛠️ Stack technique

```
Framework :     Astro (dernière version stable)
Styling :       Tailwind CSS v4
Composants :    Astro components (.astro) — React uniquement si interactivité requise
Déploiement :   À définir (Netlify / Vercel recommandés)
Images :        Astro Image (optimisation automatique)
Formulaires :   Netlify Forms ou Formspree (pas de backend custom)
```

### Commandes principales

```bash
# Démarrer le dev server
npm run dev

# Build de production
npm run build

# Prévisualiser le build
npm run preview
```

---

## 🎨 Charte graphique

> ⚠️ Le logo et la charte graphique officielle seront fournis par la gérante.
> En attendant, respecter les conventions ci-dessous.

### Couleurs (provisoires — à remplacer par la charte officielle)

```css
:root {
  --color-primary:     #E07B00;   /* Orange ORD'IMPACT */
  --color-primary-dark:#B85F00;   /* Orange foncé */
  --color-dark:        #1A1A2E;   /* Fond sombre */
  --color-light:       #FFFFFF;   /* Blanc */
  --color-gray:        #F5F5F5;   /* Fond sections claires */
  --color-text:        #2D2D2D;   /* Texte principal */
  --color-text-muted:  #6B6B6B;   /* Texte secondaire */
}
```

> 🔄 Dès que la charte graphique officielle est fournie : mettre à jour les variables CSS dans `src/styles/global.css` et remplacer toutes les couleurs provisoires.

### Logo

- Fichier à placer dans : `public/images/logo.svg` (ou `.png`)
- Usage : header, footer, favicon, og:image
- Ne jamais déformer, recolorer ou étirer le logo

---

## 📁 Structure du projet

```
ordimpact-site/
├── public/
│   ├── images/
│   │   ├── logo.svg              ← À fournir par la gérante
│   │   └── og-image.jpg          ← Image Open Graph
│   └── favicon.ico
│
├── src/
│   ├── components/
│   │   ├── layout/
│   │   │   ├── Header.astro
│   │   │   ├── Footer.astro
│   │   │   └── Navigation.astro
│   │   ├── sections/
│   │   │   ├── Hero.astro
│   │   │   ├── Services.astro
│   │   │   ├── About.astro
│   │   │   ├── Testimonials.astro
│   │   │   ├── Pricing.astro     ← Optionnel
│   │   │   └── Contact.astro
│   │   └── ui/
│   │       ├── Button.astro
│   │       ├── Card.astro
│   │       └── Badge.astro
│   │
│   ├── layouts/
│   │   └── BaseLayout.astro      ← Layout principal avec SEO
│   │
│   ├── pages/
│   │   ├── index.astro           ← Page d'accueil
│   │   ├── services.astro        ← Détail des services
│   │   ├── a-propos.astro        ← Présentation
│   │   ├── contact.astro         ← Formulaire de contact
│   │   └── mentions-legales.astro
│   │
│   └── styles/
│       └── global.css            ← Variables CSS + styles globaux
│
├── CLAUDE.md                     ← Ce fichier
├── astro.config.mjs
├── tailwind.config.mjs
└── package.json
```

---

## 📄 Pages & contenu

### `/` — Accueil
- **Hero** : accroche forte, CTA principal vers Contact / Services
- **Services en bref** : grille des 6 grandes catégories de services
- **Pourquoi ORD'IMPACT ?** : différenciateurs (réactivité, expertise, confidentialité)
- **Témoignages** clients (à alimenter)
- **CTA final** : "Prendre rendez-vous" ou "Nous contacter"

### `/services` — Services
- Présentation détaillée de chaque service
- Tarifs (si la gérante souhaite les afficher) ou mention "Devis sur demande"

### `/a-propos` — À propos
- Présentation de la gérante et de la vision d'ORD'IMPACT
- Valeurs : rigueur, confidentialité, accessibilité, accompagnement humain

### `/contact` — Contact
- Formulaire : Nom, Email, Téléphone, Objet, Message
- Coordonnées complètes (adresse, email, tel)
- Horaires / disponibilité
- Lien WhatsApp : `https://wa.me/33694473322`

### `/mentions-legales` — Mentions légales
- SIRET, statut juridique, hébergeur, politique de confidentialité RGPD

---

## 🧩 Conventions de code

### Composants Astro

```astro
---
// Props typées en TypeScript
interface Props {
  title: string;
  description?: string;
}

const { title, description = '' } = Astro.props;
---

<section class="...">
  <h2>{title}</h2>
  {description && <p>{description}</p>}
</section>
```

### Règles générales

- **Langue du site** : Français (fr-FR)
- **Accessibilité** : attributs `alt`, `aria-label`, contraste WCAG AA minimum
- **Performance** : images optimisées via `<Image />` d'Astro, lazy loading
- **Mobile-first** : toutes les sections responsive dès 320px
- **Pas de JavaScript inutile** : favoriser les composants Astro statiques

### SEO (dans `BaseLayout.astro`)

```astro
<meta name="description" content={description} />
<meta property="og:title" content={title} />
<meta property="og:description" content={description} />
<meta property="og:image" content="/images/og-image.jpg" />
<meta property="og:locale" content="fr_FR" />
<link rel="canonical" href={Astro.url} />
```

---

## ✅ Checklist avant mise en production

- [ ] Logo officiel intégré (`public/images/logo.svg`)
- [ ] Charte graphique appliquée (variables CSS mises à jour)
- [ ] Contenu de toutes les pages validé par la gérante
- [ ] Formulaire de contact testé (réception email confirmée)
- [ ] Lien WhatsApp fonctionnel
- [ ] Mentions légales complètes et conformes RGPD
- [ ] Favicon configuré
- [ ] Open Graph image créée
- [ ] Score Lighthouse > 90 sur toutes les métriques
- [ ] Test mobile (iOS + Android)
- [ ] Nom de domaine configuré + HTTPS actif

---

## 🚫 Ce que Claude Code ne doit PAS faire

- Ne pas inventer ni modifier les informations légales (SIRET, adresse, etc.)
- Ne pas afficher de tarifs sans validation explicite de la gérante
- Ne pas utiliser de photos génériques de banques d'images sans accord
- Ne pas déployer en production sans validation du client
- Ne pas modifier la charte graphique officielle une fois fournie
- Ne pas ajouter de cookies ou trackers sans bandeau RGPD conforme

---

## 📞 Contact projet

Toute question ou blocage : contacter la gérante **Chawanda** via **ordimpact@gmail.com** ou **0694 47 33 22**.
