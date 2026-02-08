# Doc 2 - Tous les outils qu'on utilise et pourquoi

## 1. Stack principale

### Nuxt 4 + Vue 3

- Rôle: base frontend applicative.
- Pourquoi:
- routing/pages, middleware, serveur API et runtime config intégrés.
- accélère la mise en place d'une app complète.
- Où dans le code:
- `castium/nuxt.config.ts`
- `castium/app/pages`
- `castium/app/middleware/auth.global.ts`

### Vite (via Nuxt)

- Rôle: bundler/dev server.
- Pourquoi:
- HMR rapide, boucle de dev courte.
- bonne intégration Vue/Nuxt.
- Où:
- `castium/nuxt.config.ts` (section `vite`)

### Supabase

- Rôle: Auth, PostgreSQL, Storage.
- Pourquoi:
- modèle relationnel très adapté aux playlists/likes/progression.
- RLS pour sécuriser les données utilisateur.
- stockage fichiers multimédia par bucket.
- Où:
- `castium/app/composables/useSupabase.ts`
- `supabase/migrations/*.sql`

### Vercel (cible déploiement)

- Rôle: hébergement web app Nuxt.
- Pourquoi:
- pipeline simple, workflow orienté frontend.
- bon alignement avec app SSR/CSR moderne (ici SPA + API Nuxt).

## 2. Outils métier / APIs externes

### TMDB (The Movie Database)

- Rôle: métadonnées films/séries (affiches, détails, casting, vidéos).
- Pourquoi:
- API standardisée et complète pour enrichir l'expérience films.
- Où:
- `castium/app/composables/useTMDB.ts`

### Radio Browser (radio DB)

- Rôle: catalogue de radios en ligne.
- Pourquoi:
- API ouverte, orientée découverte des stations.
- intégration compatible avec les flux HLS.
- Où:
- `castium/app/composables/useRadio.ts`

### IPTV-org (GitHub IPTV)

- Rôle: catalogues de chaînes TV (catégories/langues, flux m3u).
- Pourquoi:
- dataset très rempli.
- bonne documentation et structuration des playlists.
- Où:
- `castium/app/composables/useIPTV.ts`

### Spotify API

- Rôle: connexion utilisateur + playlists/morceaux Spotify.
- Pourquoi:
- enrichit la partie musique via catalogue externe.
- OAuth standard + endpoints de lecture.
- Où:
- `castium/app/composables/useSpotify.ts`
- `castium/server/api/spotify/token.post.ts`

### YouTube Data API

- Rôle: playlists/vidéos YouTube côté "Lectures".
- Pourquoi:
- cas d'usage apprentissage/contenu vidéo externe.
- OAuth et récupération de playlists perso.
- Où:
- `castium/app/composables/useYouTube.ts`
- `castium/server/api/youtube/*.post.ts`

## 3. Qualité et productivité

### Vitest + Vue Test Utils + jsdom

- Rôle: tests unitaires, intégration, composants, fonctionnels.
- Pourquoi:
- stack naturelle pour Vue/Nuxt.
- tests automatisables en CI.
- Où:
- `castium/vitest.config.mts`
- `castium/tests/*`

### GitHub Actions

- Rôle: CI automatique des tests.
- Pourquoi:
- contrôle qualité à chaque push.
- Où:
- `.github/workflows/tests.yml`

### ESLint + Prettier

- Rôle: qualité statique + homogénéité du code.
- Où:
- `castium/eslint.config.ts`

### pnpm

- Rôle: gestionnaire de paquets.
- Pourquoi:
- rapide, verrouillage fiable, cohérent avec le projet.
- Où:
- `castium/package.json` (`packageManager: pnpm@10.x`)

## 4. Risques et alternatives

- APIs externes indisponibles: prévoir cache local minimal et messages d'erreur UX.
- Changement de quotas/pricing: surveiller trimestriellement.
- Volatilité de flux IPTV/radio: prévoir fallback et blacklist.

## 5. Sources

- TMDB docs: https://developer.themoviedb.org/docs/getting-started
- Radio Browser docs: https://docs.radio-browser.info/
- IPTV-org repo: https://github.com/iptv-org/iptv
- Vite docs: https://vite.dev/guide/
- Supabase docs: https://supabase.com/docs
- Vercel pricing: https://vercel.com/pricing
