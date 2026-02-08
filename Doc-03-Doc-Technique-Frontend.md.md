
## 1. Vue d'ensemble

Castium frontend est une application Nuxt (mode SPA) organisée par domaines métier (movies, music, podcasts, radio, tv, lectures, photos, settings).

Métriques observées:

- 17 pages
- 24 composables
- 12 composants réutilisables
- ~12 724 lignes `.vue`
- ~10 972 lignes `.ts` (app + server + plugins)

## 2. Structure

```text
castium/
├─ app/
│  ├─ pages/
│  ├─ components/
│  ├─ composables/
│  ├─ middleware/
│  ├─ layouts/
│  └─ assets/
├─ server/api/
├─ i18n/locales/
└─ plugins/
```

## 3. Routage et garde d'accès

- Routes publiques: `/`, `/auth/*` (selon exceptions).
- Routes protégées: `/app/*`.
- Middleware central: `castium/app/middleware/auth.global.ts`.
- Composable d'auth: `castium/app/composables/useAuth.ts`.

Flux principal:

1. Initialisation session Supabase.
2. Redirection login si non authentifié sur `/app/*`.
3. Redirection `/auth/*` -> `/app/movies` si déjà connecté.

## 4. Organisation par composables

Composables clés:

- Auth/session: `useAuth`, `useSupabase`
- Films: `useTMDB`, `useMovieDetails`, `useMovieViewModel`
- Audio global: `useGlobalPlayer`
- Musique: `useLocalMusic`, `useCloudMusic`, `useSpotify`
- Podcasts: `useLocalPodcasts`, `useCloudPodcasts`
- Vidéo/lectures: `useLocalVideos`, `useVideoUpload`, `useYouTube`
- TV/Radio: `useIPTV`, `useRadio`, `useCustomStreams`
- Photos: `useLocalPhotos`, `useCloudPhotos`
- UX globale: `useTheme`, `useDataRefresh`, `useUserDataManagement`

Pattern dominant:

- état singleton avec `useState` ou `ref` global dans composable,
- pages minces qui orchestrent les appels,
- logique d'accès aux APIs concentrée dans les composables.

## 5. Intégrations frontend externes

- TMDB via `useTMDB`.
- Spotify OAuth via `useSpotify` + endpoint serveur `server/api/spotify/token.post.ts`.
- YouTube OAuth via `useYouTube` + endpoints `server/api/youtube/*`.
- Radio Browser via `useRadio`.
- IPTV-org via `useIPTV`.

## 6. UI, design system et i18n

- Nuxt UI + Tailwind.
- Police principale: DM Sans.
- i18n via `@nuxtjs/i18n`.
- Langues: `fr`, `en`, `pl`.
- Strategy i18n: `no_prefix`.
- Théming catégorie via `useTheme`.

## 7. Player global

- Composant: `castium/app/components/GlobalPlayer.vue`.
- Composable: `castium/app/composables/useGlobalPlayer.ts`.
- Gère plusieurs types média: musique, radio, podcast.
- Évite les doublons de lecteurs dans chaque page.

## 8. API Nuxt côté frontend

Endpoints présents:

- `castium/server/api/spotify/token.post.ts`
- `castium/server/api/youtube/token.post.ts`
- `castium/server/api/youtube/refresh.post.ts`
- `castium/server/api/radio-proxy.get.ts`
- `castium/server/api/delete-account.post.ts`

Le proxy radio protège aussi contre des cibles privées (protection SSRF) avant le fetch distant.

## 9. Dette technique identifiée

- `typescript.strict = false` dans `nuxt.config.ts`.
- tests encore concentrés sur des exemples simples.
- logique volumineuse dans certaines pages (`music.vue`, `lectures.vue`).

## 10. Recommandations front

1. Activer une trajectoire vers TypeScript strict (par étapes).
2. Extraire les gros blocs UI/pages en composants plus petits.
3. Ajouter des tests sur les composables métier critiques.
4. Ajouter des budgets de performance (taille bundle, temps de chargement).
