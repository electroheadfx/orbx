# Recherche — Mise à jour Electron 44.7.0 → 44.12.2 et castlabs 44.5.1+wvcus → 44.11.6+wvcus

**Date :** 2026-12-15
**Mode :** quick-batch (item 261215-fza)
**Domaine :** versions du moteur Electron/Chromium, chaîne d'installation `~/.orbx-dev*`
**Confiance :** HIGH

## Résumé

La mise à jour se limite à deux chaînes dans `package.json`. Vérifié ce jour : `electron@44.12.2` existe sur npm (dernière 44.x) et embarque **Chromium 152.0.7977.169** (Node 24.23.0, V8 15.2.124.45, publié le 2026-12-08). La dernière release castlabs 44.x est **`v44.11.6+wvcus`** (publiée le 2026-12-03), reconstruite sur Electron 44.11.6, qui embarque lui aussi **Chromium 152.0.7977.169** (Node 24.22.3) : le critère demandé est donc satisfait par la version cible, sans repli. Aucune version en dur dans `src/`, `tests/` ou `scripts/` : tout passe par `process.versions.*` ou par `package.json`.

**Recommandation :** modifier `orbx.electron` → `"44.12.2"` et `orbx.electronDrm` → `"44.11.6+wvcus"` dans `package.json` (rien d'autre), laisser `scripts/dev.js` installer les deux moteurs, sonder `process.versions.chrome` de chaque binaire, puis lancer `node --test tests/*.test.js`, selftest normal et DRM, `node scripts/test-ext.js`, et `npm run test:ui` si la session le permet.

## Versions vérifiées

| Moteur | Cible (`package.json`) | Existence | Chromium | Node / V8 | Publication |
|--------|------------------------|-----------|----------|-----------|-------------|
| Défaut | `44.12.2` | oui, dernière 44.x sur npm | `152.0.7977.169` | 24.23.0 / 15.2.124.45 | 2026-12-08 |
| DRM (castlabs) | `44.11.6+wvcus` | oui, dernière 44.x castlabs | `152.0.7977.169` (via Electron 44.11.6) | 24.22.3 / 15.2.124.45 | 2026-12-03 |

- Références `[VERIFIED: releases.electronjs.org]` : `44.7.0` → Chromium `152.0.7977.130` (2026-10-07) ; `44.11.6` → Chromium `152.0.7977.169` (2026-11-24) ; `44.12.2` → Chromium `152.0.7977.169` (2026-12-08). La 44.10.1 avait déjà `152.0.7977.169`.
- `[VERIFIED: npm registry]` : `npm view electron@44.12.2 version` renvoie `44.12.2` ; la liste des 44.x s'arrête à `44.12.2`.
- `[VERIFIED: github.com/castlabs/electron-releases]` : release `v44.11.6+wvcus`, publiée `2026-12-03T16:19:34Z`, corps « Release of [electron 44.11.6](https://github.com/electron/electron/releases/tag/v44.11.6) with support for Google Widevine. » ; tags 44.x : `v44.11.6+wvcus` (dernier), `v44.10.1+wvcus`, `v44.9.3+wvcus`, `v44.5.1+wvcus` — **aucune 44.12.x+wvcus**.
- Le `package.json` castlabs au tag `v44.11.6+wvcus` porte exactement `"version": "44.11.6+wvcus"` et `checksums.json` liste `electron-v44.11.6+wvcus-darwin-arm64.zip` (build macOS arm64 disponible).
- Confirmation définitive attendue à l'exécution : sonde `process.versions.chrome` du binaire castlabs installé (voir plus bas). Le lien « release notes castlabs → Electron 44.11.6 → Chromium 152.0.7977.169 » est la preuve documentaire ; la sonde est la preuve empirique.
- Contexte fourni par la tâche (non revérifié ici) : avis CERT-FR CERTFR-2026-AVI-1329, CVE-2026-110159, EOL Electron 44 en mars 2027, aucune migration d'API attendue.

## Intégration avec le codebase

### `package.json` — seule modification

`package.json:18-21` (verbatim) `[VERIFIED: package.json:18-21]` :

```json
  "orbx": {
    "electron": "44.7.0",
    "electronDrm": "44.5.1+wvcus"
  }
```

Remplacer uniquement les deux valeurs ; `version` reste `0.15.6`.

### `scripts/dev.js` — résolution et installation des moteurs

`scripts/dev.js:14-23` (verbatim) `[VERIFIED: scripts/dev.js:14-23]` :

```js
const drm = !!process.env.ORBX_DRM;
const conf = require('../package.json').orbx;
const version = drm ? conf.electronDrm : conf.electron;
const runtime = process.env.ORBX_RUNTIME || path.join(os.homedir(), drm ? '.orbx-dev-drm' : '.orbx-dev');
const spec = drm ? `https://github.com/castlabs/electron-releases#v${version}` : `electron@${version}`;
const pkg = path.join(runtime, 'node_modules', 'electron', 'package.json');

function installed() {
  try { return JSON.parse(fs.readFileSync(pkg, 'utf8')).version; } catch { return null; }
}
```

`scripts/dev.js:30-38` (verbatim) `[VERIFIED: scripts/dev.js:30-38]` :

```js
function ensure() {
  if (installed() !== version) {
    console.log(`Installation d'Electron ${version} dans ${runtime}…`);
    fs.mkdirSync(runtime, { recursive: true });
    const manifest = path.join(runtime, 'package.json');
    if (!fs.existsSync(manifest)) fs.writeFileSync(manifest, '{"name":"orbx-runtime","private":true}\n');
    npm(['install', spec, '--no-audit', '--no-fund'], runtime);
  }
  return path.join(runtime, 'node_modules', 'electron', 'cli.js');
}
```

- La comparaison est une **égalité de chaîne exacte** : `orbx.electronDrm` doit rester `44.11.6+wvcus` (le `package.json` castlabs porte cette version exacte), pas `^44.11.6` ni `44.11.6` — sinon réinstallation à chaque lancement.
- L'installation se déclenche seule au premier `ensure()` : `npm install electron@44.12.2` dans `~/.orbx-dev`, `npm install https://github.com/castlabs/electron-releases#v44.11.6+wvcus` dans `~/.orbx-dev-drm`.
- État local constaté `[VERIFIED: sonde locale, 2026-12-15]` : `~/.orbx-dev` est en `44.7.0` (`electron 44.7.0 chrome 152.0.7977.130`) avec `playwright-core` 1.64.1 ; `~/.orbx-dev-drm` **n'existe pas encore**. `~/.orbx-dev/package.json` déclare `"electron":"^44.7.0"` (sera réécrit en `^44.12.2` par npm, hors dépôt).

### Tests et scripts — aucun choix de version en dur

- `tests/laterale.js:817` (verbatim) `[VERIFIED: tests/laterale.js:817]` — l'essai « Copier les infos » s'appuie sur les versions dynamiques :
  ```js
  await until(async () => (await clipboard.readText()).startsWith(`Orbx ${app.getVersion()}\nElectron ${process.versions.electron}\nChromium ${process.versions.chrome}\n${process.platform}`), 'infos copiées');
  ```
- `src/main/extensions.js:597` (verbatim) `[VERIFIED: src/main/extensions.js:597]` — repli `'152.0.0.0'` toujours valable (majeure Chromium inchangée, 152) :
  ```js
  const chrome = (process.versions && process.versions.chrome) || '152.0.0.0';
  ```
- `tests/pe-resources.test.js:51` (verbatim) `[VERIFIED: tests/pe-resources.test.js:51]` — simple donnée d'essai, inchangée :
  ```js
  assert.deepStrictEqual(pe.versionParts('44.5.1+wvcus'), [44, 5, 1, 0]);
  ```
- `tests/ui/harness.js:11-12` (verbatim) `[VERIFIED: tests/ui/harness.js:11-12]` — les essais UI prennent le binaire de `~/.orbx-dev` :
  ```js
  const runtime = process.env.ORBX_RUNTIME || path.join(os.homedir(), '.orbx-dev');
  const electronBin = path.join(runtime, 'node_modules', 'electron', 'dist', 'Electron.app', 'Contents', 'MacOS', 'Electron');
  ```
- `scripts/test-ui.js:22-23` `[VERIFIED: scripts/test-ui.js:22-23]` appelle `ensure()` puis `ensurePlaywright()` ; `scripts/test-ext.js:9` `[VERIFIED: scripts/test-ext.js:9]` passe par `supervise(['--selftest'], ...)`, qui appelle `ensure()` (`scripts/dev.js:70-71`).
- Autres consommateurs dynamiques : `src/main/commands.js:349`, `src/main/main.js:269` et `:517` (`process.versions.chrome` / `electron`).
- Les mentions `44.7.0` restantes (`.claude/CLAUDE.md`, `docs/extensions.md:315`, `docs/etude-extensions-et-distribution.md:3`, `docs/suivi/ameliorations.md`) sont **hors périmètre** (« package.json uniquement ») : ne pas les modifier.

## Commandes de vérification attendues

1. Éditer `package.json` (2 valeurs).
2. Installer et sonder le moteur par défaut :
   ```bash
   node -e "require('./scripts/dev').ensure()"
   ELECTRON_RUN_AS_NODE=1 ~/.orbx-dev/node_modules/electron/dist/Electron.app/Contents/MacOS/Electron -e "console.log(process.versions.electron, process.versions.chrome)"
   ```
   Attendu : `44.12.2 152.0.7977.169`. Sonde validée sur le moteur actuel (elle imprime `electron 44.7.0 chrome 152.0.7977.130`).
3. Installer et sonder le moteur DRM :
   ```bash
   ORBX_DRM=1 node -e "require('./scripts/dev').ensure()"
   ELECTRON_RUN_AS_NODE=1 ~/.orbx-dev-drm/node_modules/electron/dist/Electron.app/Contents/MacOS/Electron -e "console.log(process.versions.electron, process.versions.chrome)"
   ```
   Attendu : Chromium `152.0.7977.169` (champ Electron reflétant 44.11.6 / 44.11.6+wvcus).
4. `node --test tests/*.test.js` — 5 suites : `adblock`, `extensions`, `icons`, `migrate-profile`, `pe-resources`.
5. `node scripts/dev.js --selftest` (moteur par défaut) puis `ORBX_DRM=1 node scripts/dev.js --selftest` (moteur DRM).
6. `node scripts/test-ext.js` — scénario API des extensions (moteur par défaut).
7. `npm run test:ui` — si la session le permet (Playwright est déjà dans `~/.orbx-dev`).

## Pièges et points d'attention

- **Premier téléchargement DRM** : `~/.orbx-dev-drm` est absent → npm clone le tag GitHub castlabs puis télécharge l'archive Electron (~plusieurs centaines de Mo). Prévoir un délai long (timeout de commande ou arrière-plan) ; un échec réseau à cette étape n'est pas un échec d'essai. Le moteur par défaut aussi se retélécharge (44.7.0 → 44.12.2).
- **`ensure()` ne vérifie que `node_modules/electron/package.json`**, pas l'intégrité du binaire `dist/` : toujours confirmer par la sonde `process.versions.chrome` après installation (garde contre un postinstall interrompu ou un cache périmé).
- **Chaîne de version DRM exacte** : `44.11.6+wvcus`, sans `^` (voir plus haut).
- **Périmètre strict** : ne pas toucher à la version `0.15.6`, au code fonctionnel, aux docs, ni publier de release (la release 0.15.7 passera par le skill `orbx-release`). Ne pas « corriger » la donnée d'essai `44.5.1+wvcus` de `tests/pe-resources.test.js`.
- **Contrôle de version explicite** : `--selftest` n'affiche pas `process.versions.chrome` de lui-même ; les sondes `ELECTRON_RUN_AS_NODE` sont nécessaires pour satisfaire l'exigence de contrôle des deux moteurs.
- **Tests** : pas de Vitest dans le dépôt (consigne `CLAUDE.md` obsolète) ; utiliser `node --test`, jamais de mode watch. Les essais `--selftest` et `test:ui` dépassent couramment les 2 min par défaut : timeout long ou exécution en arrière-plan. Ne pas lancer l'application seule (`npm start` / `node scripts/dev.js` sans `--selftest`) — consigne `CLAUDE.md` « ne pas lancer le serveur ».
- **Essais UI** : sur macOS hors CI, `tests/discret.js` masque les fenêtres ; d'autres sessions peuvent lancer des essais UI qui prennent le focus. Si la session ne peut pas les exécuter (affichage, permissions), le consigner comme non exécuté.
- **Si un essai casse à cause du changement de moteur** : s'arrêter et signaler, ne pas adapter le code (consigne de la tâche).
- Commit attendu : style français du dépôt, ex. `chore: passer à Electron 44.12.2 et castlabs 44.11.6+wvcus` (ou `fix(quick): …`), avec seulement `package.json` modifié (hors artefacts `.planning`).

## Environnement local constaté

| Élément | État |
|---------|------|
| Node / npm | v24.15.0 / 11.12.1 `[VERIFIED: commande locale]` |
| `~/.orbx-dev` | Electron 44.7.0 installé, `playwright-core` 1.64.1, 334 Mo |
| `~/.orbx-dev-drm` | absent (installation DRM à faire) |
| Espace disque | 380 GiB libres |
| Branche / état git | `dev`, propre (seul `.planning/quick-batches/` non suivi) |

## Sources

- npm registry : `npm view electron@44.12.2` (vérifié 2026-12-15).
- releases.electronjs.org : `releases.json` et pages `/release/v44.11.6`, `/release/v44.12.2` (données officielles Electron : Chromium, Node, V8, date).
- github.com/castlabs/electron-releases : API releases (tag `v44.11.6+wvcus`, date, corps), `package.json` et `checksums.json` au tag.
- Sonde locale `ELECTRON_RUN_AS_NODE=1` sur le moteur 44.7.0 installé.
- Fichiers du dépôt lus : `package.json:18-21`, `scripts/dev.js:14-23,30-38,70-71`, `tests/laterale.js:817`, `src/main/extensions.js:597`, `tests/pe-resources.test.js:51`, `tests/ui/harness.js:11-12`, `scripts/test-ui.js:22-23`, `scripts/test-ext.js:9`.
