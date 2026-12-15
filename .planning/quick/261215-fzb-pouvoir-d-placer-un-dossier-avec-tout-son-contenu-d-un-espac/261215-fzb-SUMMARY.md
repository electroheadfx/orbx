---
phase: quick
plan: 261215-fzb
subsystem: sidebar
tags: [sidebar, spaces, folders, drag-drop, context-menu, undo, toast, tests]

requires: []
provides:
  - "moveToSpace déplace un dossier entier : walk des descendants, forget/destroyView si le profil change, remplaçant actif via mostRecent, push en fin de pinned"
  - "menu dossier « Déplacer vers » vers les autres Espaces, visible seulement en fenêtre partagée avec plusieurs Espaces"
  - "dépôt d'un dossier sur la pastille d'un autre Espace accepté par dropTarget dans shell.js"
  - "toast.folderMoved FR/EN cliquable vers l'Espace cible sans activer l'id du dossier, avec garde de fraîcheur après ⌘Z"
  - "restorePlaces nettoie les descendants d'un dossier qui change d'Espace lors de ⌘Z/⇧⌘Z"
affects: [sidebar, spaces]

actuals:
  tokens: 4924
  tasks: 3
  commits: 3

commits: 3
plan_head_before: 5d4e5f880e23aa9a482cecb54d927ccc3ef3c726
plan_head_after: 81f910592fd80f9a790895a915b2171f0d97f571

tech-stack:
  added: []
  patterns: []

key-files:
  created: []
  modified:
    - src/main/window.js
    - src/shared/locales.js
    - src/renderer/shell.js
    - tests/laterale.js
    - tests/barre.js
    - tests/ui/23-barre-espaces.js

key-decisions:
  - "Le dossier est poussé tel quel en fin de pinned cible : nom, icône, état open et sous-dossiers sont conservés sans transformation"
  - "Un dossier n'existe que dans pinned : la branche dossier refuse tout autre list (jamais Aujourd'hui ni Favoris)"
  - "Le clic d'un toast périmé relit locate(id) et sort si le dossier n'est plus dans l'Espace cible, sans changer d'Espace"
  - "Le menu n'ajoute aucune nouvelle route IPC ni clé de libellé : tabs.moveTo et undo.moveToSpace sont réutilisés"
  - "Aucune vérification d'exécution de l'application : validations statiques seulement, scénarios laissés à l'auteur"

patterns-established: []
requirements-completed: []

duration: 59min
completed: 2026-12-15
status: complete
---

# Quick task 261215-fzb : déplacer un dossier avec tout son contenu d'un Espace à un autre

**Un dossier peut maintenant être glissé sur la pastille d'un autre Espace ou déplacé par « Déplacer vers » : il emporte ses onglets et sous-dossiers avec le même nettoyage qu'un onglet changeant d'Espace, un toast cliquable et un ⌘Z unique.**

## Performance

- **Duration:** ~59 min
- **Started:** 2026-12-15T10:30:18Z
- **Completed:** 2026-12-15T11:29:00Z
- **Tasks:** 3
- **Files modified:** 6

## Accomplishments
- `src/main/window.js` : `moveToSpace` reconnaît un nœud dossier (`walk([loc.node])`), refuse tout ce qui n'est pas dans `pinned`, oublie chaque descendant via `OrbxWindow.forget`, détruit leurs vues si le profil diffère, pousse le nœud intact en fin de `target.pinned`, et remplace un descendant actif par `mostRecent(loc.space)` (ou supprime `activeBySpace` si aucun onglet ne reste) ; `layout()` et `changed()` couvrent toutes les fenêtres partageant les données.
- `src/main/window.js` : `movedToast` choisit `toast.folderMoved`, son clic relit `locate(id)`, ignore un toast périmé (`now.space !== target`) et n'appelle `activate` que pour un onglet.
- `src/main/window.js` : `restorePlaces` nettoie les descendants d'un dossier dont l'Espace change (`walk(p.node.children)`, `forget` puis `destroyView` si le profil diffère) au rejeu ⌘Z/⇧⌘Z.
- `src/main/window.js` : `folderMenuTemplate` ajoute `tabs.moveTo` avec un sous-menu des autres Espaces (`spaceLabel`), visible seulement si `this.shared` et plusieurs Espaces ; les autres entrées restent inchangées.
- `src/shared/locales.js` : `toast.folderMoved` en français (« Dossier déplacé vers {space} — clique pour y aller ») et en anglais.
- `src/renderer/shell.js` : `dropTarget` accepte un dossier au-dessus de la pastille d'un autre Espace ; la pastille de l'Espace courant reste un refus ; les autres garde-fous (Aujourd'hui, Favoris, copie, page) sont intacts.
- `tests/laterale.js` : stub `w.toast` conservant l'action de clic, liste exacte du menu dossier avec `tabs.moveTo`, sous-menu et cas non qualifiants (`shared` faux, un seul Espace via Proxy), puis bloc complet : déplacement par le menu, ordre/état/nom/icône/enfants/`homeUrl`, toast et clic avec espion sur `activate`, toast périmé après ⌘Z, ⌘Z/⇧⌘Z, remplacement de l'onglet actif et sortie de vue scindée, changement de profil avec destruction des vues puis undo/redo, refus (même Espace, Espace inconnu, message mal formé, Aujourd'hui/Favoris, `checkIds` limité aux onglets).
- `tests/barre.js` : étape `['undo.moveToSpace', () => w.moveToSpace(dossier, other.id)]` insérée avant `undo.deleteFolder` dans la suite annulation/refaire.
- `tests/ui/23-barre-espaces.js` : liste exacte du menu dossier mise à jour avec `tabs.moveTo`.

## Task Commits

1. **Task 1 : déplacer un dossier entre Espaces dans le processus principal (état, toast, ⌘Z, menu)** - `7f0a5db` (`feat`)
2. **Task 2 : accepter le dépôt d'un dossier sur la pastille d'un autre Espace** - `7b817b3` (`feat`)
3. **Task 3 : couvrir le déplacement d'un dossier dans les scénarios de la barre latérale** - `81f9105` (`test`)

## Files Created/Modified
- `src/main/window.js` - branche dossier de `moveToSpace`, `movedToast` adapté et garde de fraîcheur, nettoyage dans `restorePlaces`, entrée `tabs.moveTo` dans `folderMenuTemplate`
- `src/shared/locales.js` - clé `toast.folderMoved` FR et EN
- `src/renderer/shell.js` - `dropTarget` accepte un dossier sur la pastille d'un autre Espace
- `tests/laterale.js` - menu, déplacement, toast, toast périmé, undo/redo, profil, refus
- `tests/barre.js` - étape `undo.moveToSpace` de dossier
- `tests/ui/23-barre-espaces.js` - liste attendue du menu dossier avec `tabs.moveTo`

## Decisions Made
- Le nœud dossier est déplacé tel quel, sans reconstruction : icône, nom, état `open` et hiérarchie (sous-dossiers compris) survivent au déplacement et au rejeu.
- `wasActive` pour un dossier vérifie que l'Espace source est l'Espace affiché et que `activeId` fait partie des descendants ; le remplaçant est calculé après retrait par `mostRecent(loc.space)`.
- La garde du toast périmé compare l'Espace courant du nœud relu (`now.space !== target`) et vérifie que la cible existe toujours ; un clic périmé est inerte.
- Le menu réutilise les clés existantes et ne s'affiche ni en fenêtre non partagée ni avec un seul Espace ; aucune nouvelle route IPC.
- Aucune dépendance, aucun fichier de configuration, `package.json` inchangé.

## Deviations from Plan

None - plan executed exactly as written.

## Verification

- Validations statiques exécutées et réussies : `node --check` sur `src/main/window.js`, `src/shared/locales.js`, `src/renderer/shell.js`, `tests/laterale.js`, `tests/barre.js`, `tests/ui/23-barre-espaces.js`.
- Tous les greps de vérification des tâches 1 à 3 passent (`walk([loc.node])`, `walk(p.node.children)`, `isFolder && loc.list !== 'pinned'`, `mostRecent(loc.space)`, `now.space !== target`, `toast.folderMoved` FR/EN, `visible: this.shared && others.length > 0`, listes exactes du menu, `lat-dossier-move`, `w.toastClick()`, `visible === false`, `mob.icon === '🚀'`, `mob.open === false`, `sub.open === true`, `activated.includes(mob.id)`, `w.moveToSpace(dossier, other.id)`).
- Revue du diff : `moveManyToSpace`, `checkIds`, `palette.moveTab` et les autres entrées de `folderMenuTemplate` ne sont pas modifiés.
- Non exécuté conformément au plan (application et harnais lancés par l'auteur) : `ORBX_SCENARIO=tests/laterale.js node scripts/dev.js --selftest`, `ORBX_SCENARIO=tests/barre.js node scripts/dev.js --selftest`, `npm test`.

## Next Phase Readiness
- Le déplacement inter-Espace d'un dossier est prêt à être vérifié par les scénarios et manuellement (glisser l'en-tête sur une pastille, « Déplacer vers », clic du toast, ⌘Z / ⇧⌘Z).

## Self-Check: PASSED

- Commits `7f0a5db`, `7b817b3` et `81f9105` présents dans l'historique de `dev`.
- `261215-fzb-SUMMARY.md` écrit avec `status: complete`.
