
## 1. État actuel

Castium comporte déjà plusieurs bases d'accessibilité, mais la conformité complète WCAG AA n'est pas encore démontrée.

## 2. Éléments en place

- Labels de formulaires présents sur les composants auth (ex: `LoginForm.vue`).
- Attributs `alt` utilisés sur de nombreuses images (covers, avatars, thumbnails).
- `aria-label` présents sur certains boutons/icônes de navigation sociale.
- Usage large de composants UI standards (`UButton`, `UInput`, etc.) qui améliorent souvent le socle clavier/focus.
- Internationalisation FR/EN/PL facilitant la compréhension multi-public.

## 3. Bonnes pratiques déjà visibles

- Structure par pages et sections cohérentes.
- Feedback visuel d'état (chargement, erreur) fréquent.
- Libellés explicites dans les paramètres.

## 4. Limites identifiées

- Peu de traces explicites de gestion du focus clavier global.
- Pas de preuve d'audit contraste automatisé.
- Pas de page dédiée "accessibility statement".
- ARIA encore partielle sur les zones complexes (modales, lecteurs média).

## 5. Niveau de maturité (estimation)

- Socle: **intermédiaire**.
- Couverture accessibilité avancée: **partielle**.

## 6. Preuves de code (exemples)

- `castium/app/components/LoginForm.vue`
- `castium/app/components/Footer.vue`
- `castium/app/components/Navbar.vue`
- `castium/app/components/GlobalPlayer.vue`
