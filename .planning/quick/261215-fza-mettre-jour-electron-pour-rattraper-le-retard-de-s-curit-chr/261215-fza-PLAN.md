---
phase: quick
plan: 261215-fza
type: execute
wave: 1
depends_on: []
files_modified:
  - package.json
autonomous: true
must_haves:
  truths:
    - "`package.json` déclare `orbx.electron` à « 44.12.2 » et `orbx.electronDrm` à « 44.11.6+wvcus » ; `version` reste « 0.15.6 » et aucune autre valeur ni aucun autre fichier fonctionnel du dépôt n'est modifié."
    - "Le moteur par défaut installé dans `~/.orbx-dev` est Electron 44.12.2 et son `process.versions.chrome` vaut `152.0.7977.169`."
    - "Le moteur DRM installé dans `~/.orbx-dev-drm` porte la version déclarée dans `package.json` (44.11.6+wvcus, ou en repli documenté la 44.x+wvcus la plus récente qui embarque la cible) et son `process.versions.chrome` vaut `152.0.7977.169`."
    - "Les essais unitaires (`node --test tests/*.test.js`), les deux selftests (`node scripts/dev.js --selftest` et `ORBX_DRM=1 node scripts/dev.js --selftest`), le scénario API des extensions (`node scripts/test-ext.js`) et les essais UI (`npm run test:ui`, si la session le permet) passent sans adaptation du code."
    - "Aucune release n'est publiée ; en cas d'échec d'un essai imputable au changement de moteur, l'exécution s'arrête et le signale sans modifier le code."
  artifacts:
    - "package.json : `orbx.electron` = 44.12.2, `orbx.electronDrm` = 44.11.6+wvcus (version 0.15.6 intacte)"
    - "~/.orbx-dev : Electron 44.12.2 installé (hors dépôt)"
    - "~/.orbx-dev-drm : castlabs Electron 44.11.6+wvcus installé (hors dépôt)"
  key_links:
    - "`package.json` `orbx.electron` ↔ `scripts/dev.js:15-18` : la version déclarée pilote `npm install electron@44.12.2` dans `~/.orbx-dev` par égalité exacte (`installed() !== version`)."
    - "`package.json` `orbx.electronDrm` ↔ `scripts/dev.js:15-18` : la chaîne exacte `44.11.6+wvcus` correspond au `version` du paquet castlabs, sinon réinstallation à chaque lancement."
    - "Sonde `ELECTRON_RUN_AS_NODE=1` sur les binaires de `~/.orbx-dev` et `~/.orbx-dev-drm` ↔ `process.versions.chrome` : preuve empirique de Chromium 152.0.7977.169."
    - "`scripts/dev.js --selftest` et `ORBX_DRM=1 node scripts/dev.js --selftest` ↔ `ensure()` + `supervise()` : chaque moteur exécute la suite E2E réelle."
---

<objective>
Mettre à jour les deux moteurs Electron déclarés dans `package.json` pour rattraper le retard de sécurité Chromium d'Orbx : `orbx.electron` de `44.7.0` à `44.12.2` (Chromium `152.0.7977.130` → `152.0.7977.169` + backports ANGLE/V8/Skia/Dawn/libvpx) et `orbx.electronDrm` de `44.5.1+wvcus` à `44.11.6+wvcus` (dernière release castlabs 44.x, publiée le 3 déc. 2026). Vérifier par sonde que le moteur castlabs embarque bien Chromium `152.0.7977.169` (sinon prendre la 44.x+wvcus la plus récente qui le fait, sans changer de branche majeure), puis installer et exercer les deux moteurs et lancer les essais du projet.

Purpose: Chromium 152.0.7977.130 embarqué par Orbx 0.15.6 est antérieur aux correctifs 152.0.7977.167/.169 visés par l'avis CERT-FR CERTFR-2026-AVI-1329 (dont CVE-2026-110159, PoC public). La branche Electron 44 est supportée jusqu'en mars 2027 ; aucune migration d'API n'est attendue.

Output: `package.json` modifié (seulement les deux valeurs de `orbx`), moteurs `44.12.2` et `44.11.6+wvcus` installés hors dépôt dans `~/.orbx-dev` et `~/.orbx-dev-drm`, sondes `process.versions.chrome` confirmant `152.0.7977.169`, et essais du projet exécutés. Aucun changement de version d'Orbx, de code fonctionnel, ni de release.
</objective>

<context>
@.planning/STATE.md
@.claude/CLAUDE.md
@.planning/quick/261215-fza-mettre-jour-electron-pour-rattraper-le-retard-de-s-curit-chr/261215-fza-RESEARCH.md
@package.json
@scripts/dev.js

## État vérifié au moment du plan (HEAD df5f0eb)

- `package.json:4` : `"version": "0.15.6"` — ne pas y toucher. `package.json:18-21` : `"orbx": { "electron": "44.7.0", "electronDrm": "44.5.1+wvcus" }` — seules ces deux valeurs changent.
- `scripts/dev.js:14-23` : `drm = !!process.env.ORBX_DRM` ; `version = drm ? conf.electronDrm : conf.electron` ; `runtime = ~/.orbx-dev-drm` ou `~/.orbx-dev` (surchargeable par `ORBX_RUNTIME`) ; `spec = electron@<version>` ou `https://github.com/castlabs/electron-releases#v<version>` ; `installed()` compare le `version` du paquet installé à `version` par égalité exacte.
- `scripts/dev.js:30-39` : `ensure()` déclenche `npm install <spec> --no-audit --no-fund` dans `runtime` dès que `installed() !== version`. `scripts/dev.js:122` exporte `{ ensure, npm, runtime, version, root, drm, supervise }`.
- `scripts/dev.js:70-71` : `supervise()` appelle `ensure()` puis lance Electron avec `discret.js` sur macOS hors CI. `scripts/test-ext.js:9` appelle `supervise(['--selftest'], { ...process.env, ORBX_SCENARIO: ... ext-api.js })`. `scripts/test-ui.js:22-23` appelle `ensure()` et installe/emploie `playwright-core` dans `~/.orbx-dev` ; les essais UI utilisent le binaire `~/.orbx-dev/node_modules/electron/dist/Electron.app/Contents/MacOS/Electron` (`tests/ui/harness.js:11-12`).
- État local constaté : `~/.orbx-dev` contient Electron `44.7.0` (sonde actuelle : `44.7.0 152.0.7977.130`) et `playwright-core` 1.64.1 ; `~/.orbx-dev-drm` n'existe pas encore (première installation castlabs à faire, plusieurs centaines de Mo).
- RESEARCH.md (vérifié 2026-12-15) : `electron@44.12.2` existe sur npm (dernière 44.x, Chromium 152.0.7977.169, Node 24.23.0) ; castlabs `v44.11.6+wvcus` est la dernière 44.x (publiée le 2026-12-03, reconstruite sur Electron 44.11.6, Chromium 152.0.7977.169) ; aucune version `44.12.x+wvcus` n'existe. Le `package.json` castlabs au tag porte exactement `44.11.6+wvcus`.
- Aucune version en dur à corriger dans le dépôt : `tests/laterale.js:817` lit `process.versions.*` ; `src/main/extensions.js:597` garde le repli `152.0.0.0` (majeure Chromium 152 inchangée) ; `tests/pe-resources.test.js:51` est une donnée d'essai (`44.5.1+wvcus`) à ne pas modifier. Les mentions `44.7.0` dans la documentation (`.claude/CLAUDE.md`, `docs/*`) sont hors périmètre (« package.json uniquement »).
- Suites unitaires présentes à HEAD : `tests/adblock.test.js`, `tests/extensions.test.js`, `tests/icons.test.js`, `tests/migrate-profile.test.js`, `tests/pe-resources.test.js`.
- Le dépôt n'a pas Vitest : utiliser `node --test`, jamais de mode watch. Ne pas lancer l'application seule (`npm start`, `node scripts/dev.js` sans `--selftest`) : consigne projet « ne pas lancer le serveur ».

## Contrôles et lignes de base

- Contrôle de périmètre (comparaison à HEAD hors les deux valeurs de `orbx`) : passe à HEAD. Le contrôle des versions de `package.json` échoue à HEAD avec `electron=44.7.0`, attendu avant modification.
- Sonde `ELECTRON_RUN_AS_NODE=1` validée sur le moteur actuel : imprime `44.7.0 152.0.7977.130`.

## Couverture des sources

| Source | Élément | Couvert par |
|--------|---------|-------------|
| Tâche | `orbx.electron` 44.7.0 → 44.12.2 et `orbx.electronDrm` 44.5.1+wvcus → 44.11.6+wvcus dans `package.json` uniquement | T1 |
| Tâche | Vérifier que castlabs v44.11.6+wvcus embarque Chromium 152.0.7977.169 (sinon 44.x+wvcus la plus récente qui le fait, sans changer de branche majeure) | T2 |
| Tâche | Ne pas toucher à la version 0.15.6, au code fonctionnel, ni publier de release | T1, T3 |
| Tâche | Vérifier les deux moteurs (`--selftest` ×2 et contrôle de `process.versions.chrome`) | T2, T3 |
| Tâche | Lancer `node --test tests/*.test.js`, selftest, `node scripts/test-ext.js`, `npm run test:ui` si la session le permet | T3 |
| Tâche | Si un essai casse à cause du moteur, arrêter et signaler sans adapter le code | T3 |
| RESEARCH | Versions cibles vérifiées (npm registry, releases.electronjs.org, castlabs) ; aucun choix de version en dur | T1, T2 |
| RESEARCH | Pièges : égalité exacte DRM, sonde après installation, timeouts longs, pas de Vitest | T1-T3 |

## Contraintes d'exécution

- **Périmètre strict** : `package.json` uniquement (deux valeurs de `orbx`). Ne pas modifier la version `0.15.6`, le code fonctionnel, les tests, la documentation, ni publier de release (la 0.15.7 passée par le skill `orbx-release` viendra ensuite).
- **Chaîne DRM exacte** : `44.11.6+wvcus`, sans `^` ni préfixe, sinon `ensure()` réinstalle le moteur à chaque lancement.
- **Installer puis sonder** : `ensure()` ne vérifie que `node_modules/electron/package.json`, pas le binaire `dist/` ; toujours confirmer `process.versions.chrome` après installation.
- **Commandes longues** : les téléchargements des moteurs (~centaines de Mo) et les essais `--selftest`/`test:ui` dépassent couramment les 2 min par défaut ; utiliser un timeout long ou l'exécution en arrière-plan.
- **Arrêt sur régression moteur** : si un essai casse à cause du changement de moteur, s'arrêter et signaler sans adapter le code.
- **Essais UI** : si la session ne permet pas de les exécuter (affichage, focus, permissions), le consigner comme non exécuté sans le présenter comme réussi.
- Commit en français, ex. `chore: passer à Electron 44.12.2 et castlabs 44.11.6+wvcus`, avec seulement `package.json` modifié (hors artefacts `.planning`).

## Couverture API — aucune intégration d'API externe

La tâche ne touche que `package.json` et fait installer deux moteurs Electron déjà employés par le projet depuis leurs sources officielles via `scripts/dev.js` ; aucun SDK, service réseau ou webhook n'est intégré. Détecteur `api-coverage` exécuté sur la portée : `detected: false`.

## Assumption-delta — aucun changement

Seuls deux numéros de version changent ; aucune hypothèse d'identité ou de modèle n'évolue. Le détecteur `assumption-delta` est sans objet pour une tâche quick (`skipped: phase_unresolved`).
</context>

<tasks>

<task type="auto">
  <name>Task 1 : mettre à jour les deux versions Electron de package.json</name>
  <files>package.json</files>
  <read_first>package.json, scripts/dev.js, .planning/quick/261215-fza-mettre-jour-electron-pour-rattraper-le-retard-de-s-curit-chr/261215-fza-RESEARCH.md</read_first>
  <action>
Dans `package.json`, remplacer uniquement la valeur de `orbx.electron` (`"44.7.0"`) par `"44.12.2"` et la valeur de `orbx.electronDrm` (`"44.5.1+wvcus"`) par `"44.11.6+wvcus"`. Ne changer aucune autre clé : `version` reste `"0.15.6"`, les scripts, le reste de `orbx`, l'indentation et l'ordre des clés sont conservés. Ne pas ajouter de `^` ni de préfixe à la chaîne DRM : `scripts/dev.js:21-23` compare le `version` du paquet installé à cette chaîne par égalité exacte et réinstallerait le moteur à chaque lancement sinon. Aucun autre fichier du dépôt n'est modifié.
  </action>
  <verify>
    <automated>node -e "const p=require('./package.json'); if (p.orbx.electron !== '44.12.2') throw new Error('electron=' + p.orbx.electron); if (p.orbx.electronDrm !== '44.11.6+wvcus') throw new Error('electronDrm=' + p.orbx.electronDrm); if (p.version !== '0.15.6') throw new Error('version=' + p.version); if (Object.keys(p.orbx).join(',') !== 'electron,electronDrm') throw new Error('cles orbx=' + Object.keys(p.orbx)); console.log('versions ok')"</automated>
    <automated>node -e "const cp=require('child_process'); const h=JSON.parse(cp.execFileSync('git',['show','HEAD:package.json'],{encoding:'utf8'})); const p=require('./package.json'); const s=(o)=>{const c=JSON.parse(JSON.stringify(o)); delete c.orbx.electron; delete c.orbx.electronDrm; return JSON.stringify(c);}; if (s(h) !== s(p)) throw new Error('package.json modifie hors des deux versions'); console.log('perimetre ok')"</automated>
  </verify>
  <done>`package.json` porte `orbx.electron` = `44.12.2` et `orbx.electronDrm` = `44.11.6+wvcus` ; `version` vaut toujours `0.15.6` ; le reste de `package.json` est identique à HEAD (hors ces deux valeurs) et aucun autre fichier du dépôt n'a été touché.</done>
</task>

<task type="auto">
  <name>Task 2 : installer et sonder les moteurs par défaut et DRM</name>
  <files>~/.orbx-dev/node_modules/electron, ~/.orbx-dev-drm/node_modules/electron (hors dépôt) ; package.json (repli DRM uniquement)</files>
  <precondition>La tâche 1 est terminée : `package.json` déclare `orbx.electron` = `44.12.2` et `orbx.electronDrm` = `44.11.6+wvcus`. Le réseau atteint le registre npm et GitHub (`github.com/castlabs/electron-releases`).</precondition>
  <read_first>package.json, scripts/dev.js, .planning/quick/261215-fza-mettre-jour-electron-pour-rattraper-le-retard-de-s-curit-chr/261215-fza-RESEARCH.md</read_first>
  <action>
Étape 1 — Installer le moteur par défaut : exécuter `node -e "require('./scripts/dev').ensure()"` avec un timeout long (~centaines de Mo téléchargés dans `~/.orbx-dev`). `ensure()` lit `orbx.electron` dans `package.json` et installe `electron@44.12.2` dans `~/.orbx-dev`.

Étape 2 — Sonder le moteur par défaut : exécuter `ELECTRON_RUN_AS_NODE=1 "$HOME/.orbx-dev/node_modules/electron/dist/Electron.app/Contents/MacOS/Electron" -e "console.log(process.versions.electron, process.versions.chrome)"`. Attendu : `44.12.2 152.0.7977.169`. Si le binaire manque ou si `process.versions.chrome` diffère, s'arrêter et signaler (installation incomplète ou version inattendue) ; ne pas adapter le code.

Étape 3 — Installer le moteur DRM : exécuter `ORBX_DRM=1 node -e "require('./scripts/dev').ensure()"` avec un timeout long ou en arrière-plan. Ceci crée `~/.orbx-dev-drm`, résout le tag GitHub castlabs `v44.11.6+wvcus` via npm et télécharge l'archive macOS arm64 (~centaines de Mo). Un échec réseau à cette étape n'est pas un échec d'essai : le signaler et réessayer.

Étape 4 — Sonder le moteur DRM : exécuter `ELECTRON_RUN_AS_NODE=1 "$HOME/.orbx-dev-drm/node_modules/electron/dist/Electron.app/Contents/MacOS/Electron" -e "console.log(process.versions.electron, process.versions.chrome)"`. Critère : `process.versions.chrome` vaut `152.0.7977.169`. Le champ `process.versions.electron` reflète 44.11.6 (éventuellement suffixé `+wvcus` selon le build castlabs).

Étape 5 — Repli conditionnel, uniquement si l'étape 4 ne rend pas `152.0.7977.169` : lister les releases castlabs 44.x (`https://api.github.com/repos/castlabs/electron-releases/releases` ou tags `v44.*+wvcus`), retenir la `44.x+wvcus` la plus récente dont l'Electron sous-jacent embarque Chromium `152.0.7977.169` (les notes castlabs pointent vers la release Electron ; v44.11.6+wvcus est construite sur Electron 44.11.6, Chromium 152.0.7977.169), remplacer `orbx.electronDrm` dans `package.json` par cette version exacte sans changer de branche majeure, réinstaller via `ORBX_DRM=1 node -e "require('./scripts/dev').ensure()"` et re-sonder jusqu'à obtenir `152.0.7977.169`. Ne pas toucher `orbx.electron` ni la majeure 44.

Étape 6 — Confirmer que les versions installées correspondent aux chaînes déclarées : `~/.orbx-dev/node_modules/electron/package.json` et `~/.orbx-dev-drm/node_modules/electron/package.json` portent respectivement `orbx.electron` et `orbx.electronDrm` ; vérifier que `git status` ne montre aucun fichier du dépôt autre que `package.json` (hors `.planning/`).
  </action>
  <verify>
    <automated>node -e "const fs=require('fs'), path=require('path'), os=require('os'); const c=require('./package.json').orbx; const read=(d)=>JSON.parse(fs.readFileSync(path.join(os.homedir(), d, 'node_modules', 'electron', 'package.json'), 'utf8')).version; if (read('.orbx-dev') !== c.electron) throw new Error('defaut=' + read('.orbx-dev')); if (read('.orbx-dev-drm') !== c.electronDrm) throw new Error('drm=' + read('.orbx-dev-drm')); console.log('installes:', c.electron, c.electronDrm)"</automated>
    <automated>ELECTRON_RUN_AS_NODE=1 "$HOME/.orbx-dev/node_modules/electron/dist/Electron.app/Contents/MacOS/Electron" -e "if (process.versions.chrome !== '152.0.7977.169') { console.error('chrome defaut=' + process.versions.chrome); process.exit(1); } console.log('defaut', process.versions.electron, process.versions.chrome)"</automated>
    <automated>ELECTRON_RUN_AS_NODE=1 "$HOME/.orbx-dev-drm/node_modules/electron/dist/Electron.app/Contents/MacOS/Electron" -e "if (process.versions.chrome !== '152.0.7977.169') { console.error('chrome DRM=' + process.versions.chrome); process.exit(1); } console.log('DRM', process.versions.electron, process.versions.chrome)"</automated>
  </verify>
  <done>Le moteur par défaut installé dans `~/.orbx-dev` correspond à la version déclarée et sa sonde rend `process.versions.chrome === '152.0.7977.169'` ; le moteur castlabs installé dans `~/.orbx-dev-drm` correspond à la version déclarée (44.11.6+wvcus, ou repli documenté 44.x+wvcus) et sa sonde rend `process.versions.chrome === '152.0.7977.169'` ; aucun fichier du dépôt n'est modifié par cette tâche, sauf le repli DRM dans `package.json` s'il a été nécessaire.</done>
</task>

<task type="auto">
  <name>Task 3 : exécuter les essais du projet sur les deux moteurs</name>
  <files>aucun fichier du dépôt modifié — exécution des essais uniquement</files>
  <precondition>La tâche 2 est terminée : les sondes des deux moteurs rendent `process.versions.chrome === '152.0.7977.169'`.</precondition>
  <read_first>scripts/dev.js, scripts/test-ext.js, scripts/test-ui.js, .planning/quick/261215-fza-mettre-jour-electron-pour-rattraper-le-retard-de-s-curit-chr/261215-fza-RESEARCH.md</read_first>
  <action>
Étape 1 — Essais unitaires : `node --test tests/*.test.js` (adblock, extensions, icons, migrate-profile, pe-resources). Jamais de mode watch.

Étape 2 — Selftest moteur par défaut : `node scripts/dev.js --selftest` avec un timeout long ou en arrière-plan (suite E2E complète, plusieurs minutes).

Étape 3 — Selftest moteur DRM : `ORBX_DRM=1 node scripts/dev.js --selftest` avec un timeout long (même suite sur le moteur castlabs).

Étape 4 — Scénario API des extensions : `node scripts/test-ext.js` (lance `tests/ext-api.js` via `supervise`, moteur par défaut).

Étape 5 — Essais UI : `npm run test:ui` si la session le permet (affichage et permissions disponibles ; les fenêtres sont discrètes hors CI via `tests/discret.js` ; d'autres sessions peuvent prendre le focus). Si la session ne permet pas de les exécuter, consigner précisément dans le résumé qu'ils n'ont pas été lancés, sans les compter comme réussis.

Étape 6 — En cas d'échec d'un essai : déterminer s'il est imputable au changement de moteur ; dans ce cas, s'arrêter et signaler l'échec avec sa sortie sans adapter le code, les tests, ni `package.json` au-delà des versions déjà prévues. Ne pas lancer l'application seule (`npm start` ou `node scripts/dev.js` sans `--selftest`).
  </action>
  <verify>
    <automated>node --test tests/*.test.js</automated>
    <automated>node scripts/dev.js --selftest</automated>
    <automated>ORBX_DRM=1 node scripts/dev.js --selftest</automated>
    <automated>node scripts/test-ext.js</automated>
    <automated>npm run test:ui</automated>
  </verify>
  <done>Les essais unitaires, les deux selftests (moteur par défaut et DRM), le scénario API des extensions et les essais UI (ou leur non-exécution consignée si la session l'empêche) sont passés ; aucun code, test ou version d'Orbx n'a été modifié pour les faire passer ; aucun échec n'est resté sans signalement.</done>
</task>

</tasks>

<threat_model>
## Trust Boundaries

| Boundary | Description |
|----------|-------------|
| npm registry / GitHub castlabs → moteurs locaux | Deux moteurs natifs exécutés par les essais sont téléchargés depuis des sources externes (`electron@44.12.2`, `castlabs/electron-releases#v44.11.6+wvcus`) vers `~/.orbx-dev` et `~/.orbx-dev-drm`. |
| `package.json` → `scripts/dev.js` | Les chaînes de version déclarées pilotent l'installation et la comparaison exacte du moteur. |

## STRIDE Threat Register

| Threat ID | Category | Component | Severity | Disposition | Mitigation Plan |
|-----------|----------|-----------|----------|-------------|-----------------|
| T-fza-01 | Tampering | `package.json` (`orbx.electron`, `orbx.electronDrm`) → installation via `scripts/dev.js` | high | mitigate | Versions exactes épinglées sans `^` ; sources officielles vérifiées dans RESEARCH.md (npm `electron@44.12.2`, tag GitHub `v44.11.6+wvcus`) ; aucune nouvelle dépendance ni lockfile ; sonde `process.versions.chrome` = `152.0.7977.169` sur chaque binaire après installation. |
| T-fza-02 | Tampering | Périmètre du dépôt | medium | mitigate | Contrôle que `package.json` est le seul fichier modifié et que seules les deux valeurs de `orbx` changent ; `version` reste `0.15.6` ; aucune release publiée ; arrêt sur tout échec d'essai sans adapter le code. |
| T-fza-03 | Spoofing / Information disclosure | Moteur DRM castlabs (`~/.orbx-dev-drm`) | low | accept | Même dépôt et mécanisme déjà employés pour le moteur DRM précédent ; le tag exact et le numéro de version du paquet sont contrôlés par `dev.js` et par la sonde Chromium. |
| T-fza-SC | Tampering | Installations npm (`electron@44.12.2`, `castlabs/electron-releases#v44.11.6+wvcus`) | high | mitigate | Moteurs déjà employés par le projet (pas de paquet nouveau), existence et provenance vérifiées dans RESEARCH.md, pins exacts, aucun autre paquet installé ; aucun checkpoint humain requis (aucune version `[ASSUMED]`/`[SUS]`). |
</threat_model>

<verification>
- `package.json` : contrôle `node -e` des valeurs (`orbx.electron` = `44.12.2`, `orbx.electronDrm` = `44.11.6+wvcus`, `version` = `0.15.6`) et de l'invariance du reste du fichier face à HEAD.
- Moteur par défaut : sonde `ELECTRON_RUN_AS_NODE=1` sur `~/.orbx-dev` → `process.versions.chrome === '152.0.7977.169'`.
- Moteur DRM : sonde `ELECTRON_RUN_AS_NODE=1` sur `~/.orbx-dev-drm` → `process.versions.chrome === '152.0.7977.169'`.
- Version installée dans chaque runtime égale à la chaîne déclarée dans `package.json`.
- Essais : `node --test tests/*.test.js`, `node scripts/dev.js --selftest`, `ORBX_DRM=1 node scripts/dev.js --selftest`, `node scripts/test-ext.js`, `npm run test:ui` (si la session le permet ; sinon consigner la non-exécution).
- Périmètre : `git status --short` / `git diff --name-only` ne montre que `package.json` hors `.planning/` ; aucune version Orbx, aucun code fonctionnel, aucun test, aucune release modifiés.
</verification>

<success_criteria>
- `package.json` déclare `orbx.electron` = `44.12.2` et `orbx.electronDrm` = `44.11.6+wvcus` (ou repli DRM documenté), avec `version` = `0.15.6` inchangée.
- Les deux moteurs installés hors dépôt répondent `process.versions.chrome === '152.0.7977.169'`.
- Les essais unitaires, les deux selftests, `scripts/test-ext.js` et les essais UI (ou leur non-exécution consignée) sont passés sans adaptation du code.
- Aucune release n'est publiée ; aucun code fonctionnel, test ou documentation n'est modifié ; tout échec imputable au changement de moteur a été signalé sans contournement.
</success_criteria>

<output>
Créer `.planning/quick/261215-fza-mettre-jour-electron-pour-rattraper-le-retard-de-s-curit-chr/261215-fza-SUMMARY.md` quand c'est terminé.
</output>
