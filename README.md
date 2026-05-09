# ⚡ TRVP Distribution

Plateforme de distribution musicale pour artistes africains — Spotify, Apple Music, Audiomack, Boomplay, Deezer et +10 autres plateformes.

---

## 📋 Table des matières

- [Aperçu du projet](#-aperçu-du-projet)
- [Stack technique](#-stack-technique)
- [Structure du projet](#-structure-du-projet)
- [Prérequis](#-prérequis)
- [Installation](#-installation)
- [Configuration des variables d'environnement](#-configuration-des-variables-denvironnement)
- [Lancer le projet en local](#-lancer-le-projet-en-local)
- [Déploiement Convex](#-déploiement-convex)
- [Pages & Routes](#-pages--routes)
- [Architecture backend (Convex)](#-architecture-backend-convex)
- [Authentification (Hercules Auth)](#-authentification-hercules-auth)

---

## 🎵 Aperçu du projet

**TRVP Distribution** est une plateforme full-stack permettant aux artistes de :
- Distribuer leurs musiques sur les grandes plateformes de streaming
- Gérer leurs sorties (singles, EP, albums)
- Suivre leurs streams et royalties en temps réel
- Gérer leur profil artiste public
- Effectuer des paiements via Orange Money ou Wave
- Accéder à un tableau de bord analytics complet

Un **panel admin** permet de gérer les utilisateurs, sorties, paiements, messages de contact, newsletter et articles de blog (avec génération IA via OpenAI).

---

## 🛠 Stack technique

| Technologie | Rôle |
|---|---|
| **React 19** | UI / Frontend |
| **TypeScript** | Typage statique |
| **Vite 7** | Bundler & dev server |
| **Tailwind CSS v4** | Styles |
| **shadcn/ui** | Composants UI (Radix UI) |
| **Convex** | Backend temps réel (BDD + fonctions serveur) |
| **Hercules Auth** | Authentification OIDC |
| **React Router v7** | Routing côté client |
| **TanStack Query** | Gestion d'état serveur |
| **Motion (Framer)** | Animations |
| **OpenAI SDK** | Génération IA d'articles |
| **Recharts** | Graphiques analytics |
| **Sonner** | Notifications toast |
| **pnpm** | Gestionnaire de paquets |

---

## 📁 Structure du projet

```
trvp-distribution/
├── convex/                     # Backend Convex (BDD + API)
│   ├── schema.ts               # Schéma de la base de données
│   ├── auth.config.ts          # Configuration auth OIDC
│   ├── users.ts                # Gestion utilisateurs
│   ├── releases.ts             # Sorties musicales
│   ├── artistProfiles.ts       # Profils artistes
│   ├── blog.ts                 # Articles de blog
│   ├── blogAI.ts               # Génération IA d'articles
│   ├── contacts.ts             # Messages de contact
│   ├── payments.ts             # Paiements (Orange Money, Wave)
│   └── admin.ts                # Fonctions admin
│
├── src/
│   ├── components/
│   │   ├── layout/             # Navbar, Footer, PageLayout
│   │   ├── providers/          # Auth, Convex, Theme, Query
│   │   └── ui/                 # Composants shadcn/ui
│   │
│   ├── hooks/
│   │   ├── use-auth.ts         # Hook authentification
│   │   ├── use-debounce.ts
│   │   ├── use-mobile.ts
│   │   └── use-service-worker.ts
│   │
│   ├── pages/
│   │   ├── index/              # Page d'accueil + sections
│   │   ├── dashboard/          # Espace artiste connecté
│   │   ├── admin/              # Panel administrateur
│   │   ├── artists/            # Annuaire & profils artistes
│   │   ├── blog/               # Blog public
│   │   ├── legal/              # CGU & Politique de confidentialité
│   │   └── ...                 # Services, Tarifs, Contact, FAQ...
│   │
│   ├── lib/utils.ts            # Utilitaires (cn, etc.)
│   ├── index.css               # Styles globaux + thème
│   ├── App.tsx                 # Routes principales
│   └── main.tsx                # Point d'entrée React
│
├── public/                     # Assets statiques (icônes PWA, manifest)
├── .env.example                # Template des variables d'environnement
├── package.json
├── vite.config.ts
├── tsconfig.json
└── convex.json
```

---

## ✅ Prérequis

- **Node.js** ≥ 18
- **pnpm** ≥ 8 → `npm install -g pnpm`
- Un compte **Convex** → [convex.dev](https://convex.dev)
- Un compte **Hercules** → [hercules.app](https://hercules.app)
- (Optionnel) Une clé API **OpenAI** pour la génération d'articles IA

---

## 🚀 Installation

```bash
# 1. Cloner ou décompresser le projet
cd trvp-distribution

# 2. Installer les dépendances
pnpm install

# 3. Configurer les variables d'environnement
cp .env.example .env
# Remplir les valeurs dans .env (voir section suivante)
```

---

## 🔑 Configuration des variables d'environnement

Copie `.env.example` en `.env` et remplis chaque valeur :

### Hercules Auth

1. Va sur [hercules.app](https://hercules.app) et crée un projet
2. Récupère les informations OIDC dans **Settings → Auth**
3. Ajoute `http://localhost:5173/auth/callback` comme redirect URI autorisée

```env
VITE_HERCULES_OIDC_AUTHORITY=https://auth.hercules.app/realms/YOUR_REALM
VITE_HERCULES_OIDC_CLIENT_ID=your-client-id
VITE_HERCULES_WEBSITE_ID=your-website-id

# Même valeurs côté serveur Convex (sans VITE_)
HERCULES_OIDC_AUTHORITY=https://auth.hercules.app/realms/YOUR_REALM
HERCULES_OIDC_CLIENT_ID=your-client-id
```

### Convex

1. Va sur [dashboard.convex.dev](https://dashboard.convex.dev) et crée un projet
2. Récupère l'URL dans **Settings → URL & Deploy Key**

```env
VITE_CONVEX_URL=https://your-project.convex.cloud
```

### OpenAI (optionnel)

Nécessaire uniquement pour la génération automatique d'articles de blog dans l'admin.

```env
OPENAI_API_KEY=sk-...
```

---

## 💻 Lancer le projet en local

### Terminal 1 — Dev Convex (backend)

```bash
pnpm dlx convex dev
```

Cette commande :
- Déploie les fonctions Convex en mode watch
- Configure l'URL dans `.env.local` automatiquement
- Lance le dashboard Convex en local

### Terminal 2 — Dev Vite (frontend)

```bash
pnpm dev
```

L'application tourne sur → [http://localhost:5173](http://localhost:5173)

---

## ☁️ Déploiement Convex

```bash
# Déployer le backend en production
pnpm dlx convex deploy

# Puis builder le frontend
pnpm build
```

Le dossier `dist/` contient le build statique à héberger sur Vercel, Netlify, Cloudflare Pages, etc.

---

## 🗺 Pages & Routes

| Route | Description | Auth requise |
|---|---|---|
| `/` | Page d'accueil | Non |
| `/services` | Nos services | Non |
| `/how-it-works` | Comment ça marche | Non |
| `/pricing` | Tarifs | Non |
| `/artists` | Annuaire artistes | Non |
| `/artists/:userId` | Profil artiste | Non |
| `/leaderboard` | Classement | Non |
| `/blog` | Blog | Non |
| `/blog/:slug` | Article de blog | Non |
| `/about` | À propos | Non |
| `/contact` | Contact | Non |
| `/faq` | FAQ | Non |
| `/payment` | Paiement (Orange Money / Wave) | Non |
| `/legal/privacy` | Politique de confidentialité | Non |
| `/legal/terms` | Conditions d'utilisation | Non |
| `/dashboard` | Tableau de bord artiste | ✅ Oui |
| `/dashboard/releases` | Mes sorties | ✅ Oui |
| `/dashboard/releases/new` | Nouvelle sortie | ✅ Oui |
| `/dashboard/analytics` | Analytics | ✅ Oui |
| `/dashboard/royalties` | Royalties | ✅ Oui |
| `/dashboard/payments` | Mes paiements | ✅ Oui |
| `/dashboard/settings` | Paramètres | ✅ Oui |
| `/admin` | Panel admin | ✅ Admin |
| `/admin/users` | Gestion utilisateurs | ✅ Admin |
| `/admin/releases` | Gestion sorties | ✅ Admin |
| `/admin/payments` | Gestion paiements | ✅ Admin |
| `/admin/messages` | Messages de contact | ✅ Admin |
| `/admin/newsletter` | Newsletter | ✅ Admin |
| `/admin/blog` | Gestion blog | ✅ Admin |

---

## 🗄 Architecture backend (Convex)

### Tables

| Table | Description |
|---|---|
| `users` | Comptes utilisateurs (liés à l'auth OIDC) |
| `releases` | Sorties musicales (single / EP / album) |
| `artistProfiles` | Profils publics des artistes |
| `blogPosts` | Articles de blog (markdown) |
| `contactMessages` | Messages du formulaire de contact |
| `newsletterSubscribers` | Abonnés newsletter |
| `payments` | Paiements Orange Money / Wave |

### Modules Convex

| Fichier | Description |
|---|---|
| `users.ts` | CRUD utilisateurs, sync auth |
| `releases.ts` | Gestion sorties musicales |
| `artistProfiles.ts` | Profils artistes |
| `blog.ts` | CRUD articles de blog |
| `blogAI.ts` | Action OpenAI pour génération d'articles |
| `contacts.ts` | Soumission & gestion messages |
| `payments.ts` | Création & suivi paiements |
| `admin.ts` | Fonctions réservées aux admins |

---

## 🔐 Authentification (Hercules Auth)

Le projet utilise **Hercules Auth** basé sur OIDC (OpenID Connect).

- Le provider `HerculesAuthProvider` enveloppe l'app dans `src/components/providers/auth.tsx`
- Convex est configuré pour valider les tokens via `convex/auth.config.ts`
- Le hook `useAuth()` (`src/hooks/use-auth.ts`) expose l'état de connexion
- Les composants `<Authenticated>` / `<Unauthenticated>` de Convex gèrent l'affichage conditionnel
- La page `/auth/callback` gère le retour après connexion OIDC

### Rendre un utilisateur admin

Dans le dashboard Convex, mettre le champ `isAdmin: true` sur l'entrée de l'utilisateur dans la table `users`.

---

## 🎨 Thème & Design

- Thème sombre par défaut (forcé via `document.documentElement.classList.add("dark")`)
- Couleur principale : rouge-bordeaux (`oklch(0.55 0.25 20)`)
- Fonts : **Outfit** (texte) + **Bebas Neue** (titres display) + **Geist Mono** (code)
- Animations via **Motion** (Framer Motion v12)
- Composants UI basés sur **shadcn/ui** (Radix UI)

---

## 📱 PWA

Le projet est configuré comme une **Progressive Web App** :
- `public/site.webmanifest` — manifest PWA
- `public/sw.js` — service worker
- `public/icon/` — icônes (192px, 512px)
- Support iOS (`apple-mobile-web-app-capable`)

---

*Développé sur la plateforme [Hercules](https://hercules.app)*
