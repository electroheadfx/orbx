---
gsd_state_version: "1.0"
milestone: v0.16
current_phase: 1
current_phase_name: Portes, CI et spikes
status: planning
stopped_at: ROADMAP.md et STATE.md écrits ; en attente de l'approbation du roadmap.
last_updated: "2026-10-25T15:58:22.722Z"
last_activity: 2026-10-25
last_activity_desc: "Corrigé l'essai de l'icône Lucide : l'espace entre les tracés du SVG n'est plus compté comme du texte."
state_head: 89eac41399cd21fd42f714c8e1a4063c1803511f
progress:
  total_phases: 5
  completed_phases: 0
  total_plans: 0
  completed_plans: 0
  percent: 0
---

# Project State

## Project Reference

See: .planning/PROJECT.md (updated 2026-10-24)

**Core value:** Rester un navigateur immédiatement fluide et léger : chaque fonctionnalité s'arbitre d'abord sur son coût au démarrage et à l'usage.
**Current focus:** Phase 1 — Portes, CI et spikes (à planifier)

## Current Position

Phase: 1 of 5 (Portes, CI et spikes)
Plan: 0 of 0 in current phase
Status: Ready to plan
Last activity: 2026-10-25 — Corrigé l'essai de l'icône Lucide (espace entre les tracés du SVG).

Progress: [░░░░░░░░░░] 0%

## Performance Metrics

**Velocity:**
- Total plans completed: 0
- Average duration: 0 min
- Total execution time: 0 hours

**By Phase:**

| Phase | Plans | Total | Avg/Plan |
|-------|-------|-------|----------|
| - | - | - | - |

**Recent Trend:**
- Last 5 plans: -
- Trend: Stable

*Updated after each plan completion*

## Accumulated Context

### Decisions

Decisions are logged in PROJECT.md Key Decisions table.
Recent decisions affecting current work:

- [Roadmap v0.16] Le socle de modules précède le terminal ; manifestes statiques, modules désactivés par défaut, chargement paresseux.
- [Roadmap v0.16] TUI Herdr complète via PTY retenue sous réserve du spike de la Phase 1 ; repli NDJSON documenté.
- [Roadmap v0.16] La validation d'identité des IPC terminal et les tests de refus font partie de la tranche verticale (Phase 3).
- [Roadmap v0.16] Windows, Paint/Notes, l'API de plugins et les extras terminal restent en v2.
- [Roadmap v0.16] `CORE-05` est vérifié en Phase 5, avec le module Terminal en place et désactivé.

### Pending Todos

None yet.

### Blockers/Concerns

- Phase 1 doit trancher D1 (surface Herdr) et D2 (packaging xterm `.mjs`) avant la Phase 3.
- La surface Herdr est en preview ; le transcript et les fixtures du spike conditionnent les tests des Phases 3 et 4.
- `node-pty` (si PTY) doit être validé dans l'app packagée, avec `spawn-helper` signé.
- La consigne Vitest de CLAUDE.md diverge des commandes réelles : `npm test`, `npm run test:ui`, `npm run test:ext`, `node --test`.
- Electron 44 atteint son EOL le 2027-03-02 ; la montée 45/46 (CORE-06) est hors milestone mais à suivre.

### Quick Tasks Completed

| # | Description | Date | Commit | Directory |
|---|-------------|------|--------|-----------|
| 261024-sdx | Corriger le blocage Google/Backblaze causé par le user-agent d'Orbe. | 2026-10-24 | 9e8841c | [261024-sdx-corriger-le-blocage-google-backblaze-cau](./quick/261024-sdx-corriger-le-blocage-google-backblaze-cau/) |
| 261024-sxk | Deux correctifs navigateur : autoplay YouTube et popups publicitaires. | 2026-10-24 | 89ab947 | [261024-sxk-deux-correctifs-navigateur-autoplay-yout](./quick/261024-sxk-deux-correctifs-navigateur-autoplay-yout/) |
| 261024-txf | Bloquer les téléchargements automatiques lancés depuis une popup. | 2026-10-24 | 200db2f | [261024-txf-bloquer-les-t-l-chargements-automatiques](./quick/261024-txf-bloquer-les-t-l-chargements-automatiques/) |
| 261024-u40 | Demander l'autorisation dès le premier téléchargement automatique. | 2026-10-24 | 076f6e0 | [261024-u40-supprimer-le-premier-t-l-chargement-auto](./quick/261024-u40-supprimer-le-premier-t-l-chargement-auto/) |
| 261024-v41 | Remplacer l’icône de l’application Orbe par la piste C « Nuit » validée dans pen.dev : •x EFX orange agrandi à 72 % de la pastille, point en bleu azur, squircle indigo avec halo orange. | 2026-10-24 | 5a87a0e | [261024-v41-remplacer-l-ic-ne-de-l-application-orbe-](./quick/261024-v41-remplacer-l-ic-ne-de-l-application-orbe-/) |
| 261025-bc6 | Change Orbe to Orbx | 2026-10-25 | 96e0e41 | [261025-bc6-change-orbe-to-orbx](./quick/261025-bc6-change-orbe-to-orbx/) |
| 261025-cqq | Afficher l’icône de chaque pastille d’Espace dans la barre latérale, et non seulement celle de l’Espace affiché. | 2026-10-25 | 45b65c1 | [261025-cqq-fix-orbx-icon-space-actually-it-doesn-t-](./quick/261025-cqq-fix-orbx-icon-space-actually-it-doesn-t-/) |
| 8 | Rendre visibles les icônes des Espaces inactifs dans la barre du bas (12 px, opacité 0,85 ; icône active 14 px). | 2026-10-25 | 01aa126 | — |
| 9 | Rendre les icônes des Espaces inactifs pleinement opaques et porter l'espacement des pastilles à 3 px (pastille inactive 14 px pour que 9 Espaces tiennent toujours). | 2026-10-25 | 34ff8ec | — |
| 10 | Porter à 6 px l'espacement des pastilles d'Espace (pastille inactive 12 px pour que 9 Espaces tiennent dans la largeur par défaut). | 2026-10-25 | 288fe9b | — |
| 261025-eik | Préparer Orbx pour son dépôt indépendant : rattacher GSD et MemPalace, README en anglais sans captures, licence au nom du nouveau mainteneur. | 2026-10-25 | e202cdb | [261025-eik-rebranding-orbx-commit-planning-mempalac](./quick/261025-eik-rebranding-orbx-commit-planning-mempalac/) |
| 12 | Retirer la ligne d'état Windows du README. | 2026-10-25 | 414ee26 | — |
| 13 | Passer la version à 0.15.6. | 2026-10-25 | a2a2ab6 | — |
| 261025-f9z | Add lucide icons as a choice for the space icon picker | 2026-10-25 | ac95a62 | [261025-f9z-add-lucide-icons-as-a-choice-for-the-spa](./quick/261025-f9z-add-lucide-icons-as-a-choice-for-the-spa/) |
| 15 | Uniformiser la taille et l'écart des pastilles d'Espace : icône 16 px, même largeur sélectionnée ou non. | 2026-10-25 | 0fcb5cb | — |
| 261025-i7r | Stabiliser l'essai CI macOS de la pochette d'un hôte public : attendre le mandataire local après setProxy avant les vérifications. | 2026-10-25 | f3b971d | [261025-i7r-stabiliser-l-essai-ci-macos-pochette-d-u](./quick/261025-i7r-stabiliser-l-essai-ci-macos-pochette-d-u/) |
| 17 | Corriger l'essai de l'icône Lucide : ignorer l'espace entre les tracés du SVG dans l'en-tête. | 2026-10-25 | d3ecd38 | — |
| 18 | Corriger les pastilles d'Espace (13 px) et aligner les essais UI sur l'accueil et le dépôt. | 2026-10-25 | 89eac41 | — |
| 261215-fza | Mettre à jour Electron vers 44.12.2 et castlabs vers 44.11.6+wvcus (Chromium 152.0.7977.169), sans toucher à la version 0.15.6 ni publier. | 2026-12-15 | 5d4e5f880e23aa9a482cecb54d927ccc3ef3c726 | [261215-fza-mettre-jour-electron-pour-rattraper-le-retard-de-s-curit-chr](./quick/261215-fza-mettre-jour-electron-pour-rattraper-le-retard-de-s-curit-chr/) |
| 261215-fzb | Déplacer un dossier (avec tout son contenu) d’un Espace à un autre par glisser sur la pastille ou l’entrée « Déplacer vers ». | 2026-12-15 | 81f910592fd80f9a790895a915b2171f0d97f571 | [261215-fzb-pouvoir-d-placer-un-dossier-avec-tout-son-contenu-d-un-espac](./quick/261215-fzb-pouvoir-d-placer-un-dossier-avec-tout-son-contenu-d-un-espac/) |

## Deferred Items

Items acknowledged and deferred at milestone close, most recent first:

| Category | Item | Status | Deferred At | Milestone |
|----------|------|--------|-------------|-----------|
| Modules | PAINT-01, NOTES-01 | Deferred | 2026-10-24 | v2 |
| Modules | PLUGIN-01 | Deferred | 2026-10-24 | v2 |
| Terminal | TERM-11, TERM-12, TERM-13, HERDR-01 | Deferred | 2026-10-24 | v2 |
| Maintenance | CORE-06 (Electron 45/46 avant EOL) | Deferred | 2026-10-24 | Post-M1 |

## Session Continuity

Last session: 2026-10-24 — Création du roadmap
Stopped at: ROADMAP.md et STATE.md écrits ; en attente de l'approbation du roadmap.
Resume file: None
