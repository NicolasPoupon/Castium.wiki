
## 1. Résumé

Castium possède une base sécurité sérieuse côté data/auth, avec des points à renforcer pour un niveau production avancé.

## 2. Mesures déjà en place

### Authentification

- Auth Supabase (session token, refresh, OAuth).
- Middleware global de protection des routes `/app/*`.

Preuves:

- `castium/app/composables/useAuth.ts`
- `castium/app/middleware/auth.global.ts`

### Isolation des données (RLS)

- RLS activée sur les tables métiers.
- Policies basées sur `auth.uid()`.
- restrictions sur tables de jonction via `EXISTS`.

Preuves:

- `supabase/migrations/20260130_create_music_tables.sql`
- `supabase/migrations/20260204_create_cloud_music_tables.sql`
- `supabase/migrations/20260217_create_photos_tables.sql`

### Protection API proxy radio

- Validation stricte URL (http/https uniquement).
- blocage localhost/adresses privées (IPv4/IPv6).
- réduction du risque SSRF.

Preuve:

- `castium/server/api/radio-proxy.get.ts`

### Secrets côté serveur

- `SUPABASE_SERVICE_ROLE_KEY` utilisé uniquement côté serveur runtime config.

Preuve:

- `castium/nuxt.config.ts`
- `castium/server/api/delete-account.post.ts`

## 3. Risques résiduels

1. Endpoint suppression compte: vérifier exhaustivité des tables supprimées.
2. Policies storage publiques à réévaluer selon exigences confidentialité.
3. Logging serveur à épurer (éviter logs trop verbeux en prod).
4. Pas de scan sécurité dépendances intégré observé en CI.

## 4. Recommandations sécurité

1. Ajouter rate limiting sur endpoints sensibles (auth, proxy, delete-account).
2. Mettre en place audit log sécurité (actions critiques).
3. Introduire secret scanning + dependency scanning dans CI.
4. Réaliser un mini threat model STRIDE pour les parcours critiques.

## 5. Niveau de maturité (estimation)

- Contrôle d'accès données: élevé.
- Durcissement opérationnel (monitoring, rate-limit, audit): intermédiaire.
