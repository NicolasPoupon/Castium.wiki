

## 1. Vue d'ensemble

Backend data de Castium sur Supabase/PostgreSQL, avec:

- tables relationnelles par domaine,
- RLS activée sur les tables utilisateur,
- buckets Storage dédiés,
- migrations SQL versionnées.

Métriques observées:

- 19 migrations SQL
- ~2 122 lignes SQL
- 21 tables métier actives (hors tentative unifiée rollbackée)
- 92 policies SQL créées (historique migrations)

## 2. Domaines de tables

## 2.1 Identité

- `profiles`

Fonctions/triggers associés:

- `handle_new_user` (création profil auto depuis `auth.users`)
- `update_profiles_updated_at`

## 2.2 Musique locale

- `local_tracks`
- `local_playlists`
- `local_playlist_tracks`
- `local_liked_tracks`
- `local_recently_played`

## 2.3 Musique cloud

- `cloud_tracks`
- `cloud_playlists`
- `cloud_playlist_tracks`
- `cloud_liked_tracks`

## 2.4 Podcasts

- `local_podcasts`
- `cloud_podcasts`

## 2.5 Vidéo

- `videos`
- colonnes JSON de progression/favoris/ratings en complément dans `profiles`

## 2.6 TV / Radio

- `iptv_favorites`
- `radio_favorites`
- `custom_streams`

## 2.7 Photos

- `cloud_photos`
- `cloud_photo_folders`
- `cloud_photo_folder_items`
- `cloud_liked_photos`
- `local_liked_photos`

## 3. Storage buckets

Buckets observés:

- `videos`
- `music`
- `podcasts`
- `photos`

Pattern policy storage:

- upload/lecture/suppression limitée au dossier utilisateur (`auth.uid()` dans le chemin),
- policies publiques de lecture présentes sur certains buckets (`Public can view ...`).

## 4. Sécurité des accès données

- RLS activée sur les tables principales.
- Policies par `auth.uid() = user_id`.
- Tables de jonction protégées par `EXISTS` sur une ressource appartenant à l'utilisateur.

Exemples:

- lecture/écriture seulement sur ses propres playlists,
- suppression limitée aux données de l'utilisateur connecté.

## 5. Fonctions serveur liées à la suppression compte

Deux mécanismes coexistent:

- fonction SQL `public.delete_user()` (migrations 20260210/20260211),
- endpoint Nuxt `server/api/delete-account.post.ts` utilisant la service role key.

Point important:

- l'endpoint Nuxt supprime une liste de tables, mais la liste doit rester synchronisée avec les nouveaux domaines (ex: photos).

## 6. Tentative d'unification puis rollback

Migrations:

- `20260215_unified_media_schema.sql` (tables `media_*`)
- `20260216_rollback_unified_media_schema.sql`

Conclusion:

- le schéma unifié a été testé puis retiré,
- le modèle actuel reste "domain-driven" par type de média.

## 7. Diagramme relationnel simplifié

```text
auth.users
   |
   +--> profiles (1:1)

profiles/user_id
   +--> local_tracks --< local_playlist_tracks >-- local_playlists
   +--> local_liked_tracks
   +--> local_recently_played
   +--> cloud_tracks --< cloud_playlist_tracks >-- cloud_playlists
   +--> cloud_liked_tracks
   +--> local_podcasts
   +--> cloud_podcasts
   +--> videos
   +--> iptv_favorites
   +--> radio_favorites
   +--> custom_streams
   +--> cloud_photos --< cloud_photo_folder_items >-- cloud_photo_folders
   +--> cloud_liked_photos
   +--> local_liked_photos
```

## 8. Recommandations DB

1. Formaliser un dictionnaire de données (colonnes + contraintes + exemples).
2. Ajouter une vue "schéma courant" consolidée hors migrations historiques.
3. Centraliser la suppression compte dans une seule voie (SQL function ou API) pour réduire le risque d'oubli.
4. Revoir les policies "Public can view ..." selon la stratégie confidentialité produit.
