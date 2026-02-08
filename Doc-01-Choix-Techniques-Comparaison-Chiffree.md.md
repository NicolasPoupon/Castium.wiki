# Doc 1 - Choix techniques avec comparaison chiffrée

## 1. Objectif

Ce document explique pourquoi Castium a retenu:

- Nuxt (au lieu d'un setup React nu),
- Supabase (au lieu d'un backend BaaS non-SQL),
- Vercel comme cible de déploiement web.

## 2. Méthode de comparaison

Score global par option:

- Coût (30%)
- Couverture fonctionnelle native (30%)
- Vitesse de livraison (20%)
- Complexité d'exploitation (20%)

Score final sur 100.

## 3. Frontend: Nuxt vs React (+Vite)

### 3.1 Besoins projet (quantifiés)

Castium frontend actuel:

- 17 pages (`castium/app/pages`)
- 24 composables (`castium/app/composables`)
- 12 composants réutilisables (`castium/app/components`)
- i18n multi-langues (`fr`, `en`, `pl`)
- middleware global d'auth
- routes API serveur (`castium/server/api`)

### 3.2 Matrice chiffrée

| Critère | Nuxt 4 | React + Vite |
|---|---:|---:|
| Couverture native (routing, middleware, API server, config runtime, auto-imports) | 5/5 | 2/5 |
| Dépendances "structurantes" à ajouter pour un socle équivalent | ~0 à 2 | ~5 à 8 |
| Vitesse de démarrage projet (estimation équipe) | 5/5 | 3/5 |
| Flexibilité brute | 4/5 | 5/5 |
| Score pondéré | **89/100** | **68/100** |

### 3.3 Décision

Nuxt a été retenu car le projet demandait une base complète rapidement avec moins d'assemblage manuel.

## 4. Backend BaaS: Supabase vs Firebase vs Appwrite Cloud

### 4.1 Exigences Castium

- Auth utilisateur + OAuth
- Base relationnelle (playlists, likes, jonctions)
- Stockage médias (music, videos, podcasts, photos)
- Contrôle fin d'accès (RLS)

### 4.2 Chiffres de référence

- Supabase: plan Pro à partir de **$25/mois**.
- Supabase "Micro" additionnel (plan payé): **$10/mois**.
- Appwrite Cloud Pro: à partir de **$25/mois**.
- Firebase (Blaze): modèle principalement **pay-as-you-go**.

### 4.3 Matrice chiffrée

| Critère | Supabase | Firebase | Appwrite Cloud |
|---|---:|---:|---:|
| SQL relationnel natif | 5/5 | 2/5 | 4/5 |
| RLS intégrée côté DB | 5/5 | 2/5 | 3/5 |
| Coût d'entrée (base) | 4/5 | 4/5 | 4/5 |
| Alignement avec schéma Castium actuel | 5/5 | 2/5 | 3/5 |
| Score pondéré | **92/100** | **57/100** | **71/100** |

### 4.4 Décision

Supabase est le meilleur fit pour la structure relationnelle de Castium + sécurité par politiques SQL.

## 5. Déploiement frontend: Vercel vs Netlify vs Render

### 5.1 Chiffres de référence

- Vercel Pro: **$20/mois par membre**.
- Netlify Pro: **$19/mois par membre**.
- Render Team/Professional: **$19/mois par membre**, avec coûts compute séparés (ex: instance de base à partir de $6/mois).

### 5.2 Matrice chiffrée

| Critère | Vercel | Netlify | Render |
|---|---:|---:|---:|
| Intégration front moderne (DX) | 5/5 | 4/5 | 3/5 |
| Simplicité de pipeline web | 5/5 | 4/5 | 3/5 |
| Coût équipe (ordre de grandeur) | 4/5 | 4/5 | 4/5 |
| Adéquation Nuxt/Nitro | 5/5 | 4/5 | 3/5 |
| Score pondéré | **93/100** | **82/100** | **69/100** |

### 5.3 Décision

Vercel est retenu comme cible prioritaire pour la partie web (simplicité CI/CD et expérience dev).

## 6. Conclusion synthétique

Choix validés:

- Front: **Nuxt 4**
- Backend data/auth/storage: **Supabase**
- Hébergement web cible: **Vercel**

Ces choix maximisent la vitesse de livraison tout en gardant une architecture sécurisée et maintenable.

## 7. Sources

- Vercel pricing: https://vercel.com/pricing
- Netlify pricing: https://www.netlify.com/pricing/
- Render pricing: https://render.com/pricing
- Supabase pricing/billing FAQ: https://supabase.com/docs/guides/platform/billing-on-supabase
- Supabase project compute pricing: https://supabase.com/docs/guides/platform/compute-and-disk
- Appwrite pricing: https://appwrite.io/pricing
- React docs (framework recommendation): https://react.dev/learn/start-a-new-react-project
- Nuxt docs (framework features): https://nuxt.com/docs/getting-started/introduction
