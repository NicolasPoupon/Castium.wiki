
## 1. Objectif

Atteindre un niveau WCAG 2.2 AA réaliste sur les parcours clés.

## 2. Backlog priorisé

## P0 (indispensable)

1. Focus visible uniforme sur tous les éléments interactifs.
2. Navigation clavier complète dans modales/menus/listes.
3. Hiérarchie de titres stricte (`h1 -> h2 -> h3`).
4. Validation contraste texte/fond sur toutes les pages majeures.

## P1 (important)

1. Ajouter des `aria-live` pour feedbacks dynamiques (toast, erreurs upload, progression).
2. Ajouter des labels accessibles aux contrôles player média.
3. Éviter les icônes seules sans texte alternatif.
4. Tests manuels NVDA/VoiceOver sur flux auth + lecture.

## P2 (amélioration continue)

1. Accessibilité des raccourcis clavier (player global).
2. Option "réduire animations" respectant `prefers-reduced-motion`.
3. Guide design interne orienté a11y (composants, couleurs, patterns).

## 3. Plan d'implémentation

Semaine 1-2:

- audit automatique (Lighthouse + axe),
- correction focus/contrastes sur pages critiques.

Semaine 3-4:

- durcissement composants complexes (modales/player),
- tests écran lecteur.

Semaine 5:

- publication d'une déclaration accessibilité,
- checklist QA a11y intégrée en PR.

## 4. Définition de succès

- Score Lighthouse Accessibility > 90 sur pages clés.
- Aucun blocage clavier majeur sur auth + lecture + settings.
- Checklist a11y obligatoire dans PR.
