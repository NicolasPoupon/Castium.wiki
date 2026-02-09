# Décisions d’architecture et choix technologiques – Castium

## 1. Objectif

Ce document décrit et justifie les choix technologiques réalisés pour le projet **Castium**, notamment :

- le framework frontend,
- la stratégie backend (PaaS vs VPS vs self-host),
- la sélection du backend (auth, base de données, stockage),
- la cible de déploiement web.

L’objectif principal était de **livrer rapidement un MVP fonctionnel**, tout en conservant une architecture **réaliste, maintenable et proche des pratiques industrielles**.

---

## 2. Méthodologie de décision

Les technologies ont été évaluées à l’aide d’une matrice pondérée selon les critères suivants :

- **Coût (30 %)** – priorité aux offres gratuites (free tier)
- **Couverture fonctionnelle native (30 %)**
- **Vitesse de livraison / DX (20 %)**
- **Complexité d’exploitation (20 %)**

Score final exprimé sur **100**.

---

## 3. Choix du frontend

### 3.1 Besoins du projet

Le frontend Castium comprend actuellement :

- 17 pages
- 24 composables
- 12 composants UI réutilisables
- Internationalisation (`fr`, `en`, `pl`)
- Middleware global d’authentification
- Routes serveur intégrées (API)
- Besoin de **SSR** (SEO et performance perçue)

---

### 3.2 Technologies frontend étudiées

| Technologie | Remarques |
|---|---|
| **Nuxt 4** | Framework Vue full-stack (SSR, routing, API, auto-imports) |
| React + Vite | Setup manuel (router, SSR, auth, API) |
| Next.js | SSR solide mais plus lourd et plus opinionated |
| Vue + Vite | Léger mais peu structurant pour une app complète |
| SvelteKit | DX intéressante mais moins maîtrisée par l’équipe |

---

### 3.3 SSR, DX et objectif d’apprentissage

Les motivations principales pour Nuxt :

- **SSR natif**, sans configuration complexe
- API backend intégrées via Nitro
- Structure de projet claire et conventionnelle
- Réduction drastique du boilerplate
- Volonté de **tester et apprendre une technologie moderne** largement utilisée en production

Le SSR était requis pour :
- améliorer le SEO,
- éviter les temps de chargement client-only,
- se rapprocher d’un environnement de production réel.

---

### 3.4 Matrice de comparaison frontend

| Critère | Nuxt 4 | React + Vite |
|---|---:|---:|
| Couverture native (routing, SSR, API, middleware) | 5/5 | 2/5 |
| Dépendances nécessaires | 5/5 | 2/5 |
| Vitesse de livraison | 5/5 | 3/5 |
| Flexibilité brute | 4/5 | 5/5 |
| **Score pondéré** | **89/100** | **68/100** |

---

### 3.5 Décision

**Nuxt 4** a été retenu pour son excellent compromis entre productivité, structure, SSR natif et valeur pédagogique.

---

## 4. Stratégie backend : PaaS vs VPS vs self-hosted

Avant de choisir un backend précis, la **stratégie d’hébergement** a été comparée.

### 4.1 Contraintes MVP

- Coût nul (free tier)
- Mise en place rapide
- URL publique
- Authentification + base de données
- Maintenance minimale (petite équipe)

---

### 4.2 Comparaison des stratégies

| Option | Coût | Rapidité | Maintenance | Points forts | Points faibles |
|---|---|---|---|---|---|
| **PaaS / serverless** | Gratuit | Très rapide | Faible | Déploiement Git, SSL, auth intégrée | Limites free tier |
| VPS gratuit | Gratuit (rare) | Moyenne | Élevée | Contrôle total | Sécurité & ops |
| Replit / Glitch | Gratuit | Très rapide | Faible | Simplicité | Ressources très limitées |

---

### 4.3 Décision de stratégie

➡ **PaaS / serverless retenu**

Raisons :
- Meilleur compromis pour un MVP
- Permet de se concentrer sur le produit
- Découverte d’une approche très utilisée en industrie
- Migration vers VPS possible ultérieurement

---

## 5. Choix du backend BaaS (après sélection du PaaS)

### 5.1 Exigences backend Castium

- Authentification + OAuth
- Modèle relationnel (playlists, likes, relations)
- Stockage média
- Sécurité fine via politiques d’accès

---

### 5.2 Matrice comparative BaaS

| Critère | Supabase | Firebase | Appwrite |
|---|---:|---:|---:|
| Base SQL relationnelle | 5/5 | 2/5 | 4/5 |
| RLS native | 5/5 | 2/5 | 3/5 |
| Exploitabilité free tier | 4/5 | 4/5 | 4/5 |
| Adéquation schéma Castium | 5/5 | 2/5 | 3/5 |
| **Score pondéré** | **92/100** | **57/100** | **71/100** |

---

### 5.3 Décision backend

**Supabase** a été retenu pour :
- son modèle relationnel SQL,
- sa sécurité RLS intégrée,
- son free tier adapté à un MVP,
- sa bonne intégration avec Nuxt.

---

## 6. Déploiement frontend

| Plateforme | Score |
|---|---:|
| **Vercel** | **93/100** |
| Netlify | 82/100 |
| Render | 69/100 |

**Vercel** a été choisi pour :
- sa compatibilité native Nuxt/Nitro,
- son excellente DX,
- son CI/CD simple,
- son free tier suffisant pour le projet.

---

## 7. Réalité du free tier

Le stack final fonctionne **entièrement sur des offres gratuites** :

- Nuxt + Vercel (free)
- Supabase (free tier)

Limitations connues :
- quotas CPU / stockage,
- cold starts,
- streaming limité.

Ces contraintes sont acceptables pour un MVP.

---

## 8. Synthèse finale

**Architecture retenue :**

- Frontend : **Nuxt 4**
- Backend (auth, DB, storage) : **Supabase**
- Déploiement web : **Vercel**

Cette stack maximise :
- la vitesse de livraison,
- la maintenabilité,
- la cohérence architecturale,
- la valeur d’apprentissage,
tout en restant évolutive vers une infrastructure plus avancée.

---

## 9. Sources

- Vercel pricing: https://vercel.com/pricing
- Netlify pricing: https://www.netlify.com/pricing/
- Render pricing: https://render.com/pricing
- Supabase pricing/billing FAQ: https://supabase.com/docs/guides/platform/billing-on-supabase
- Supabase project compute pricing: https://supabase.com/docs/guides/platform/compute-and-disk
- Appwrite pricing: https://appwrite.io/pricing
- React docs (framework recommendation): https://react.dev/learn/start-a-new-react-project
- Nuxt docs (framework features): https://nuxt.com/docs/getting-started/introduction
