
## 1. Objectif

Prouver que les stratégies annoncées ont bien été appliquées sur Castium.

## 2. Matrice "stratégie -> preuve"

| Stratégie | Preuve technique | Où le montrer |
|---|---|---|
| Développement incrémental | 104 commits sur période continue | `git log --reverse` |
| Collaboration PR | 23 merges de pull requests | historique Git (`Merge pull request`) |
| Respect des normes de commit | Préfixes `[ADD]`, `[FIX]`, `[DOC]`, `[TEST]`, etc. visibles dans l'historique | `git log --pretty=%s` |
| Gouvernance des branches | Flux `dev` -> PR -> `main` | captures GitHub branches/protection rules |
| Qualité continue | CI tests à chaque push | `.github/workflows/tests.yml` |
| Tests automatisés | 4 fichiers/7 tests passants | sortie `pnpm --dir castium test` |
| Structuration front | pages/composables/components séparés | arborescence `castium/app/*` |
| Sécurité data | RLS + policies SQL | migrations Supabase |
| Sécurité réseau proxy | filtrage URL/IP privées | `server/api/radio-proxy.get.ts` |
| Cadence agile | weekly du lundi | comptes-rendus Notion |

## 3. Indicateurs chiffrés observés

- 104 commits totaux.
- 23 merges PR.
- Commits par mois observés:
- 2025-11: 9
- 2025-12: 34
- 2026-01: 19
- 2026-02: 42
- Préfixes commits dominants:
- `[ADD]`: 31
- `[FIX]`: 16

## 4. Conclusion

Le projet montre une exécution concrète des stratégies de delivery, de qualité et de structuration technique.
La prochaine étape est de mieux formaliser les preuves process (réunions, feedbacks, décisions) pour la soutenance.
