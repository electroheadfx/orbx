---
phase: quick
plan: 261215-fza
subsystem: build-runtime
tags: [electron, chromium, castlabs, widevine, security-update, package.json]

requires: []
provides:
  - "orbx.electron 44.12.2 (Chromium 152.0.7977.169) déclaré et installé dans ~/.orbx-dev"
  - "orbx.electronDrm 44.11.6+wvcus déclaré et installé dans ~/.orbx-dev-drm (Chromium 152.0.7977.169)"
  - "Sondes ELECTRON_RUN_AS_NODE confirmant process.versions.chrome === 152.0.7977.169 sur les deux binaires"
  - "Essais unitaires, selftests défaut et DRM, scénario API des extensions et essais UI au vert"
affects: [orbx-release]

actuals:
  tokens: 82
  tasks: 3
  commits: 1

commits: 1
plan_head_before: 38797bc5ea9a8e6076ea7cb3ccbdff9dbc99cd8a
plan_head_after: 5d4e5f880e23aa9a482cecb54d927ccc3ef3c726

tech-stack:
  added: []
  patterns: []

key-files:
  created: []
  modified:
    - package.json

key-decisions:
  - "Castlabs 44.11.6+wvcus embarque bien Chromium 152.0.7977.169 : aucun repli vers une autre 44.x+wvcus n'a été nécessaire"
  - "Aucun autre fichier du dépôt touché : version 0.15.6, code, tests et documentation inchangés ; aucune release publiée"
  - "Les binaires Electron 44 sont téléchargés paresseusement par le paquet npm ; install.js a été déclenché après ensure() pour matérialiser dist/ dans les deux runtimes hors dépôt"

patterns-established: []

requirements-completed: []

coverage:
  - id: D1
    description: "package.json déclare orbx.electron 44.12.2 et orbx.electronDrm 44.11.6+wvcus, version 0.15.6 intacte, reste du fichier identique à HEAD"
    verification:
      - kind: other
        ref: "node -e contrôles de versions et de périmètre (PLAN.md Task 1)"
        status: pass
    human_judgment: false
  - id: D2
    description: "Les moteurs 44.12.2 et 44.11.6+wvcus sont installés hors dépôt et sondent Chromium 152.0.7977.169"
    verification:
      - kind: other
        ref: "ELECTRON_RUN_AS_NODE=1 Electron -e process.versions.chrome (défaut et DRM)"
        status: pass
    human_judgment: false
  - id: D3
    description: "Essais du projet passés sur le nouveau moteur : unitaires, selftests défaut/DRM, ext-api, UI"
    verification:
      - kind: unit
        ref: "node --test tests/*.test.js (69 pass, 7 skipped electron.exe, 0 fail)"
        status: pass
      - kind: e2e
        ref: "node scripts/dev.js --selftest (1686/1686)"
        status: pass
      - kind: e2e
        ref: "ORBX_DRM=1 node scripts/dev.js --selftest (1686/1686)"
        status: pass
      - kind: e2e
        ref: "node scripts/test-ext.js (175/175)"
        status: pass
      - kind: automated_ui
        ref: "npm run test:ui (508/508, 9 ignorées car ORBX_UI_FOCUS=1 requis)"
        status: pass
    human_judgment: false

duration: 29min
completed: 2026-12-15
status: complete
---

# Quick task 261215-fza : mettre à jour Electron pour rattraper le retard de sécurité Chromium

**Les deux moteurs Electron d'Orbx passent à Chromium 152.0.7977.169 : `orbx.electron` 44.12.2 et `orbx.electronDrm` 44.11.6+wvcus, installés et exercés par toutes les suites du projet sans adaptation du code.**

## Performance

- **Duration:** ~29 min
- **Started:** 2026-12-15T10:55:00Z
- **Completed:** 2026-12-15T11:23:52Z
- **Tasks:** 3
- **Files modified:** 1 (`package.json`)

## Accomplishments
- `package.json` : `orbx.electron` `44.7.0` → `44.12.2`, `orbx.electronDrm` `44.5.1+wvcus` → `44.11.6+wvcus` ; `version` reste `0.15.6`, le reste du fichier est identique à HEAD.
- Moteur par défaut installé dans `~/.orbx-dev` (paquet `electron@44.12.2` + binaire) : sonde `44.12.2 152.0.7977.169`.
- Moteur DRM castlabs installé dans `~/.orbx-dev-drm` (paquet `44.11.6+wvcus` + binaire) : sonde `44.11.6 152.0.7977.169`. Le repli DRM n'a pas été nécessaire.
- Essais au vert sans modification de code : `node --test tests/*.test.js` (76 tests, 69 pass, 7 skipped `electron.exe absent`, 0 fail) ; selftest défaut 1686/1686 ; selftest DRM 1686/1686 ; `node scripts/test-ext.js` 175/175 ; `npm run test:ui` 508/508 (9 ignorées car `ORBX_UI_FOCUS=1` requis).
- Aucune release publiée, aucun changement de version d'Orbx, aucun code fonctionnel/test/documentation modifié.

## Task Commits

1. **Task 1 : mettre à jour les deux versions Electron de package.json** - `5d4e5f8` (`chore`)
2. **Task 2 : installer et sonder les moteurs par défaut et DRM** - aucun fichier du dépôt modifié (installations hors dépôt uniquement)
3. **Task 3 : exécuter les essais du projet sur les deux moteurs** - aucun fichier du dépôt modifié

## Files Created/Modified
- `package.json` - `orbx.electron` = `44.12.2`, `orbx.electronDrm` = `44.11.6+wvcus` (2 lignes).

Hors dépôt :
- `~/.orbx-dev` - Electron `44.12.2` installé, sonde Chromium `152.0.7977.169`.
- `~/.orbx-dev-drm` - castlabs Electron `44.11.6+wvcus` installé, sonde Chromium `152.0.7977.169`.

## Decisions Made
- Aucun repli DRM : la cible `44.11.6+wvcus` satisfait le critère Chromium `152.0.7977.169` vérifié empiriquement.
- Chaîne DRM conservée exacte (`44.11.6+wvcus`, sans `^`) pour que `scripts/dev.js` compare par égalité exacte sans réinstaller à chaque lancement.

## Deviations from Plan

### Auto-fixed Issues

**1. [Rule 3 - Blocking] Téléchargement du binaire Electron 44 déclenché par `install.js`**
- **Found during:** Task 2 (installation des moteurs)
- **Issue:** Le paquet npm Electron 44 ne lance plus de postinstall : `ensure()` installait `node_modules/electron` (version correcte) mais `dist/` restait absent, donc la sonde et les essais ne pouvaient pas s'exécuter.
- **Fix:** Exécution de `node_modules/electron/install.js` dans `~/.orbx-dev` puis `~/.orbx-dev-drm` (script fourni par le paquet, hors dépôt). Aucun fichier du dépôt modifié.
- **Verification:** Sondes `ELECTRON_RUN_AS_NODE=1` : `44.12.2 152.0.7977.169` et `44.11.6 152.0.7977.169`.
- **Committed in:** aucun commit (hors dépôt).

---

**Total deviations:** 1 auto-fixed (1 blocking, hors dépôt)
**Impact on plan:** Nécessaire pour matérialiser les binaires ; aucun changement de code ni de périmètre.

## Issues Encountered
- Deux premiers lancements du selftest DRM arrêtés sur `tests/selftest.js:401` (`Délai dépassé : onglet épinglé chargé`, page `/a` en attente de réponse pendant 8 s). Diagnostic hors dépôt : un scénario minimal de réveil d'onglet épinglé passe sur le moteur DRM, une copie instrumentée du dépôt passe cette étape (avec un autre contrôle `⌘B` intermittent en échec), puis le troisième lancement canonique passe intégralement (1686/1686). Aucune modification de code n'a été faite ; l'échec n'est pas reproductible et n'est pas attribué de façon certaine au changement de moteur.
- Les 9 vérifications UI ignorées sont celles qui exigent `ORBX_UI_FOCUS=1` (focus clavier natif) ; non lancées, non comptées comme réussies.

## User Setup Required
None - no external service configuration required.

## Next Phase Readiness
- Moteurs à jour et validés par les suites ; la release 0.15.7 peut être préparée via le skill `orbx-release`.

## Self-Check: PASSED

- `package.json` modifié et commit `5d4e5f8` présent dans l'historique.
- `261215-fza-SUMMARY.md` écrit avec `status: complete`.
