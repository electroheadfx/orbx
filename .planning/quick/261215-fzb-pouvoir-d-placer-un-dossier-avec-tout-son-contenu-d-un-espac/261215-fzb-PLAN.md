---
phase: quick
plan: 261215-fzb
type: execute
wave: 1
depends_on: []
files_modified:
  - src/main/window.js
  - src/shared/locales.js
  - src/renderer/shell.js
  - tests/laterale.js
  - tests/barre.js
  - tests/ui/23-barre-espaces.js
autonomous: true
must_haves:
  truths:
    - "Glisser l'en-tête d'un dossier sur la pastille d'un autre Espace le déplace avec tous ses enfants (onglets et sous-dossiers) ; le dossier garde son nom, son icône, son état ouvert/replié et ses enfants, arrive en fin de `pinned` de l'Espace cible et disparaît de la source ; il n'atterrit jamais dans Aujourd'hui ni dans les Favoris."
    - "Le menu contextuel d'un dossier propose « Déplacer vers » avec la liste des autres Espaces, visible seulement en fenêtre partagée avec plusieurs Espaces ; les autres entrées du menu (renommer, icône, dupliquer, copier, sous-dossier, coller, replier, transformer en Espace, supprimer) restent inchangées et chaque Espace listé déplace le dossier."
    - "Le déplacement applique aux onglets descendants les règles d'un onglet changeant d'Espace : `OrbxWindow.forget` par descendant, `destroyView` si le profil diffère, remplacement de l'onglet actif par le plus récent restant dans l'Espace source, `layout()` sur toutes les fenêtres partageant les données."
    - "Un toast « Dossier déplacé vers {space} — clique pour y aller » s'affiche ; son clic mène à l'Espace cible sans tenter d'activer l'id du dossier ; après ⌘Z, un clic sur ce toast périmé ne change plus d'Espace."
    - "⌘Z et ⇧⌘Z annulent et refont le déplacement du dossier en une seule action (`undo.moveToSpace`) et restaurent son rang d'origine ; le rejeu nettoie aussi les descendants (forget/destroyView) quand l'Espace change."
    - "Les déplacements d'onglets (`moveToSpace`, `moveManyToSpace`), `checkIds` (sélection limitée aux onglets), les garde-fous incognito/fenêtre vierge/non partagé et les refus (même Espace, Espace inconnu, message mal formé, dossier vers Aujourd'hui/Favoris) sont inchangés."
  artifacts:
    - "src/main/window.js : branche dossier dans `moveToSpace` (walk des descendants, forget/destroyView par descendant, push en fin de `target.pinned`, remplaçant actif via `mostRecent`), `movedToast` adapté au dossier avec garde de fraîcheur, nettoyage des descendants dans `restorePlaces`, entrée `tabs.moveTo` dans `folderMenuTemplate`"
    - "src/shared/locales.js : clé `toast.folderMoved` en français et en anglais"
    - "src/renderer/shell.js : `dropTarget` accepte un dossier sur la pastille d'un autre Espace"
    - "tests/laterale.js : liste exacte du menu dossier mise à jour et bloc de déplacement inter-Espace d'un dossier (menu et cas masqués, glisser via handle, toast et clic, toast périmé, ⌘Z/⇧⌘Z, changement de profil, refus)"
    - "tests/barre.js : étape `undo.moveToSpace` sur un dossier dans la suite annulation/refaire"
    - "tests/ui/23-barre-espaces.js : liste exacte du menu dossier mise à jour avec `tabs.moveTo`"
  key_links:
    - "src/renderer/shell.js `dropTarget` → send('moveToSpace', { id, spaceId }) → routeur `OrbxWindow.handle` case 'moveToSpace' → `moveToSpace` branche dossier"
    - "`folderMenuTemplate` → sous-menu `tabs.moveTo` → `moveToSpace(id, s.id)` avec `spaceLabel(s, this.data, this.space.profileId)`"
    - "`recordPlaces('undo.moveToSpace', before)` ↔ `restorePlaces` : `walk(p.node.children)` pour `forget`/`destroyView` quand l'Espace change"
    - "`moveToSpace` → `OrbxWindow.forget` sur `walk([loc.node])` → `activeBySpace`/vue scindée/lecteur nettoyés dans toutes les fenêtres partageant `data`"
    - "`movedToast` → clé `toast.folderMoved` → `toastClick` → `switchSpace` sans `activate` du dossier, garde `now.space === target`"
---

<objective>
Permettre le déplacement d'un dossier entier (nom, icône, état ouvert/replié, onglets et sous-dossiers) d'un Espace à un autre, par glisser de son en-tête sur la pastille d'un autre Espace et par l'entrée « Déplacer vers » de son menu contextuel, avec le même traitement des onglets descendants qu'un onglet changeant d'Espace, un toast cliquable vers l'Espace cible et une annulation ⌘Z unique.

Purpose: aujourd'hui seul le déplacement inter-Espace d'onglets existe. `dropTarget` refuse explicitement un dossier sur une pastille, `folderMenuTemplate` n'offre pas « Déplacer vers », et `moveToSpace` est écrite pour un onglet unique : elle ne nettoie ni l'onglet actif, ni les vues scindées, ni le lecteur, ni les vues des onglets enfants, et son toast activerait l'id du dossier.

Output: `moveToSpace` gère `node.type === 'folder'` en parcourant `walk([loc.node])`, `movedToast` affiche `toast.folderMoved` et ne tente pas d'activer un dossier, `restorePlaces` nettoie les descendants d'un dossier changeant d'Espace, `folderMenuTemplate` ajoute « Déplacer vers », `shell.js` accepte le dépôt d'un dossier sur la pastille d'un autre Espace, `locales.js` reçoit `toast.folderMoved` (FR + EN), et les scénarios `tests/laterale.js` et `tests/barre.js` couvrent le comportement.
</objective>

<context>
@.planning/STATE.md
@CLAUDE.md
@.claude/CLAUDE.md
@.planning/quick/261215-fzb-pouvoir-d-placer-un-dossier-avec-tout-son-contenu-d-un-espac/261215-fzb-RESEARCH.md
@src/main/window.js
@src/renderer/shell.js
@src/shared/locales.js
@tests/laterale.js
@tests/barre.js

## État vérifié au moment du plan (HEAD d8ea8c0)

- `src/main/window.js:1972-1990` : `moveToSpace(id, spaceId)` traite `id` comme un onglet (`this.activeId === id`, `nextActiveAfter`, `OrbxWindow.forget(id, this.data)`, `destroyView(id)` conditionnel, `target.pinned.push(loc.node)` ou `target.today.unshift`). Pour un id de dossier, `locate` le trouve déjà (`list: 'pinned'`, `node.type === 'folder'`), mais les descendants ne sont jamais oubliés ni détruits et l'onglet actif n'est pas remplacé.
- `src/main/window.js:1994-2001` : `movedToast(id, target, n = 1)` utilise `toast.tabMoved`/`toast.tabsMoved` et son clic appelle `switchSpace(target.id)` puis `activate(id)` ; le garde-fou actuel se contente de `!this.locate(id)`.
- `src/main/window.js:2241-2309` : `placeOf` enregistre déjà le nœud dossier (`node: loc.node`, `parentId`) et `restorePlaces` réinsère `p.node` pour un dossier, mais `if (p.node.type === 'folder') continue;` (ligne 2289) saute le bloc de nettoyage inter-Espace (`forget`/`destroyView`) réservé aux onglets (lignes 2295-2299).
- `src/main/window.js:4552-4571` : `folderMenuTemplate` n'a pas d'entrée « Déplacer vers » ; `tabsMenuTemplate` (4537-4538) sert de modèle avec `others.map((s) => ({ label: spaceLabel(s, this.data, this.space.profileId), click: () => ... }))`.
- `src/main/window.js:157-174` : `walk(nodes)` parcourt récursivement dossiers et sous-dossiers et rend les ids d'onglets ; `OrbxWindow.forget` (670-677) nettoie vue scindée, `activeBySpace` et lecteur dans toutes les fenêtres partageant `data` ; `OrbxWindow.destroyView` (1352-1356) est sûre sur un id sans vue ; `activate` (1543-1545) revient tôt pour un dossier.
- `src/main/window.js:4951-4954` : la route `moveToSpace` passe `{ id, spaceId }` (sans `ids`) à `moveToSpace` ; `checkIds` (2008-2013) ne garde que `this.data.tabs[id]` et `moveManyToSpace` (2134-2149) reste réservée aux onglets.
- `src/renderer/shell.js:1767-1771` : `dropTarget` refuse un dossier sur une pastille par la clause `drag.folder` dans la branche `dot` ; `drop` (1871) envoie déjà `moveToSpace` avec `{ id: drag.id, spaceId: t.toSpace }` pour un dossier (`drag.ids` est nul pour un dossier, `dragstart` lignes 1638-1640). `.sp.drop-into` existe déjà (`shell.css:775`) et `showTarget` met en évidence `t.into`.
- `src/shared/locales.js:159,173-174,278` (FR) et `1444,1458-1459,1562` (EN) : `tabs.moveTo` et `undo.moveToSpace` existent déjà ; `toast.folderMoved` est absent des deux tables.
- `tests/laterale.js:76` : le stub `w.toast = (text) => ...` jette les arguments suivants et perd donc l'action de clic ; ligne 281 : la liste exacte des libellés du menu dossier doit accueillir `tabs.moveTo`. Les déplacements inter-Espace d'onglets sont testés lignes 448-468.
- `tests/barre.js:154-177` : suite d'actions annulation/refaire avec `snap()` comparant les épinglés et Aujourd'hui des deux Espaces ; `dossier` y survit jusqu'à `undo.deleteFolder` (ligne 176).
- Commentaires, libellés et tests en français ; 2 espaces, guillemets simples, pas de nouvelle dépendance, aucun bundler.

## Couverture de la demande

| Demande | Couvert par |
|---|---|
| Glisser l'en-tête d'un dossier sur la pastille d'un autre Espace | T2 (shell.js), T1 (moveToSpace), T3 (handle moveToSpace) |
| Menu dossier « Déplacer vers » (autres Espaces, visible en fenêtre partagée multi-Espaces, autres entrées intactes) | T1 (folderMenuTemplate), T3 |
| Dossier conservé (nom, icône, ouvert/replié, onglets, sous-dossiers), en fin de `pinned` cible, retiré de la source, jamais Aujourd'hui/Favoris | T1, T3 |
| Règles d'un changement d'Espace pour les descendants (forget, destroyView si profil différent, activeBySpace, vue scindée, lecteur, layout partagé) | T1, T3 |
| Toast `toast.folderMoved` cliquable vers l'Espace cible sans activer l'id du dossier | T1, T3 |
| ⌘Z une action via `recordPlaces`, `restorePlaces` gère nœud dossier et changement d'Espace | T1, T3, T3 (barre.js) |
| Garde-fous incognito/fenêtre vierge/non partagé, `checkIds`/multi-sélection inchangés, `moveManyToSpace` et cas onglet sans régression | T1 (garde `isFolder && loc.list !== 'pinned'`, `this.shared`), T2 (pastilles absentes en incognito/une seule pastille), T3 (refus) |
| Locales FR + EN | T1 |
| Tests `tests/laterale.js` et `tests/barre.js` | T3 |

## Contraintes d'exécution

- **Ne pas lancer l'application ni ses harnais** : pas de `npm start`, `npm test`, `node scripts/dev.js --selftest`, `npm run test:ui` (le serveur et l'application sont lancés par l'auteur). Les vérifications automatisées des tâches sont statiques : `node --check`, greps et `git diff` ; c'est l'auteur qui exécutera ensuite `ORBX_SCENARIO=tests/laterale.js node scripts/dev.js --selftest`, `ORBX_SCENARIO=tests/barre.js node scripts/dev.js --selftest` et `npm test`.
- Aucune nouvelle dépendance, aucun fichier de configuration, aucun changement de `package.json`; pas de Vitest.
- Le fichier `src/renderer/shell.js` est un script classique : `node --check` n'y valide que la syntaxe, pas les globales navigateur.
- Ne pas modifier `moveManyToSpace`, `checkIds`, `palette.moveTab` ni les autres entrées de `folderMenuTemplate`.
</context>

<tasks>

<task type="auto">
  <name>Task 1 : déplacer un dossier entre Espaces dans le processus principal (état, toast, ⌘Z, menu)</name>
  <files>src/main/window.js, src/shared/locales.js</files>
  <read_first>src/main/window.js (150-180, 655-685, 1345-1360, 1540-1550, 1625-1650, 1925-2005, 2190-2310, 4460-4580), src/shared/locales.js (150-180, 1435-1465), .planning/quick/261215-fzb-pouvoir-d-placer-un-dossier-avec-tout-son-contenu-d-un-espac/261215-fzb-RESEARCH.md</read_first>
  <action>
Étape 1 — `moveToSpace(id, spaceId)` (src/main/window.js:1972-1990). Après le garde-fou `if (!loc || !target || loc.space === target) return;`, ajouter `const isFolder = loc.node.type === 'folder';`, puis `if (isFolder && loc.list !== 'pinned') return;` (un dossier n'existe que dans `pinned`, jamais dans Aujourd'hui ni les Favoris). Calculer `const ids = isFolder ? [...walk([loc.node])] : [id];`. Adapter `wasActive`: pour un dossier, vérifier que `loc.space === this.space`, que `this.activeId` existe et que `ids.includes(this.activeId)` ; pour un onglet, garder `this.activeId === id`. Ne calculer `next` avec `nextActiveAfter(id, this.space)` que pour un onglet (`wasActive && !isFolder ? ... : null`). Garder `const before = this.places([id]);`. Remplacer l'appel unique `OrbxWindow.forget(id, this.data)` par une boucle `for (const tid of ids) OrbxWindow.forget(tid, this.data);`. Dans le bloc de changement de profil (`loc.space && loc.space.profileId !== target.profileId`), remplacer `OrbxWindow.destroyView(id)` par une boucle `for (const tid of ids) OrbxWindow.destroyView(tid);`. Après `loc.arr.splice(loc.index, 1)`, traiter le dossier en premier : `if (isFolder) target.pinned.push(loc.node);` puis garder les branches onglet existantes (`else if (loc.list === 'pinned') target.pinned.push(loc.node); else { target.today.unshift(id); delete this.data.tabs[id].homeUrl; }`). Pour le remplaçant actif : si `isFolder` et `wasActive`, après la suppression, appeler `const rep = this.mostRecent(loc.space);` puis poser `this.activeBySpace[loc.space.id] = rep;` si `rep` est non nul, sinon supprimer `this.activeBySpace[loc.space.id]` (même motif que `removeTabs`, window.js:2599-2605) ; pour un onglet, garder `if (wasActive && next) this.activeBySpace[this.space.id] = next;`. Conserver à l'identique `this.recordPlaces('undo.moveToSpace', before);`, la boucle `layout()` sur les fenêtres partageant `this.data`, `this.changed();` et `if (!this.replaying) this.movedToast(id, target);`. Le nœud dossier est poussé tel quel : nom, icône, champ `open`, enfants et `homeUrl` des onglets descendants sont préservés.

Étape 2 — `movedToast(id, target, n = 1)` (window.js:1994-2001). Remplacer le garde de tête par `if (!target || target === this.space) return;`. Déterminer le type après déplacement : `const here = this.locate(id); const isFolder = !!here && here.node.type === 'folder';`, puis choisir la clé `isFolder ? 'toast.folderMoved' : (n > 1 ? 'toast.tabsMoved' : 'toast.tabMoved')` (variables `{ space: target.name, n }` inchangées). Dans le rappel de clic, recalculer `const now = this.locate(id);` et sortir si `!this.data.spaces.includes(target) || !now || now.space !== target` (un toast périmé après ⌘Z ne doit plus changer d'Espace) ; ensuite `this.switchSpace(target.id);` puis n'appeler `this.activate(id)` que si `now.node.type !== 'folder'` (le dossier mène à l'Espace cible sans tentative d'activation de son id).

Étape 3 — `restorePlaces(places)` (window.js:2267-2301). Remplacer `if (p.node.type === 'folder') continue;` par un bloc qui récupère `const was = from.get(p.id);` (déjà renseigné dans la boucle de retrait) et, si `was !== undefined && was !== space`, parcourt `for (const tid of walk(p.node.children))` pour appeler `OrbxWindow.forget(tid, d);` puis, si `was && space && was.profileId !== space.profileId`, `OrbxWindow.destroyView(tid);`, avant de `continue;`. La réinsertion du nœud dossier (`p.node` via `arr.splice(..., p.list === 'pinned' ? node : p.id)`) et toute la branche onglet restent inchangées. Commentaire français court expliquant que le retour/aller d'un dossier d'un Espace à l'autre doit nettoyer ses descendants comme au déplacement.

Étape 4 — `folderMenuTemplate(id, pasteable)` (window.js:4552-4571). Calculer `const others = this.data.spaces.filter((s) => s !== this.space);` puis insérer, juste après l'entrée `tabs.folderToSpace` et avant le séparateur qui suit, une entrée `{ label: t('tabs.moveTo'), visible: this.shared && others.length > 0, submenu: others.map((s) => ({ label: spaceLabel(s, this.data, this.space.profileId), click: () => this.moveToSpace(id, s.id) })) }`. Ne toucher ni aux autres entrées ni à l'ordre des séparateurs. Réutiliser les clés existantes `tabs.moveTo` et `undo.moveToSpace` ; aucune nouvelle clé de libellé de menu.

Étape 5 — `src/shared/locales.js`. Ajouter près de `toast.tabMoved` la clé française `'toast.folderMoved': 'Dossier déplacé vers {space} — clique pour y aller',` (après la ligne 174) et, près du pendant anglais (ligne 1459), `'toast.folderMoved': 'Folder moved to {space}! Click to go there.',`. Aucune autre clé.

Écrire les commentaires français nécessaires dans le style dense du fichier (pourquoi un dossier ne va que dans `pinned`, pourquoi la boucle sur les descendants, pourquoi la garde sur le toast périmé, pourquoi le nettoyage au rejeu).
  </action>
  <verify>
    <automated>node --check src/main/window.js && node --check src/shared/locales.js</automated>
    <automated>grep -Fq "walk([loc.node])" src/main/window.js && grep -Fq "walk(p.node.children)" src/main/window.js && grep -Fq "if (isFolder && loc.list !== 'pinned') return;" src/main/window.js && grep -Fq "this.mostRecent(loc.space)" src/main/window.js && grep -Fq "now.space !== target" src/main/window.js && grep -Fq "'toast.folderMoved'" src/main/window.js</automated>
    <automated>grep -Fq "'toast.folderMoved': 'Dossier déplacé vers {space} — clique pour y aller'," src/shared/locales.js && grep -Fq "'toast.folderMoved': 'Folder moved to {space}! Click to go there.'," src/shared/locales.js</automated>
    <automated>test "$(grep -Fc "label: t('tabs.moveTo')" src/main/window.js)" -ge 3 && grep -Fq "visible: this.shared && others.length > 0" src/main/window.js</automated>
  </verify>
  <done>`moveToSpace` déplace un dossier (`walk([loc.node])`) en oubliant et, si le profil diffère, en détruisant chaque descendant, pousse le nœud intact en fin de `target.pinned`, remplace l'onglet actif par `mostRecent(loc.space)` quand un descendant était actif, et laisse le cas onglet inchangé. `movedToast` affiche `toast.folderMoved` pour un dossier, ne réactive pas l'id du dossier et ignore un toast devenu périmé. `restorePlaces` nettoie les descendants d'un dossier dont l'Espace change. `folderMenuTemplate` propose « Déplacer vers » avec les autres Espaces uniquement si `this.shared` et plusieurs Espaces, sans modifier les autres entrées. `toast.folderMoved` existe en français et en anglais. `node --check` passe sur les deux fichiers et les greps de vérification réussissent.</done>
</task>

<task type="auto">
  <name>Task 2 : accepter le dépôt d'un dossier sur la pastille d'un autre Espace</name>
  <files>src/renderer/shell.js</files>
  <read_first>src/renderer/shell.js (1630-1645, 1750-1780, 1824-1885), src/renderer/shell.css (autour de 775), .planning/quick/261215-fzb-pouvoir-d-placer-un-dossier-avec-tout-son-contenu-d-un-espac/261215-fzb-RESEARCH.md</read_first>
  <action>
Dans `src/renderer/shell.js`, fonction `dropTarget(e)` (vers la ligne 1771), retirer la garde `drag.folder` de la branche `dot` : la pastille d'un Espace doit rester un refus (`null`) seulement pour l'Espace courant (`dot.dataset.space === S.space.id`), sinon rendre `{ toSpace: dot.dataset.space, into: dot, g: null }`. Mettre à jour le commentaire français au-dessus (vers 1769) pour mentionner « onglet ou dossier ». Ne modifier aucun autre garde-fou : `overPage` exclut déjà les dossiers, `gridTarget` et `listTarget` gardent leurs refus des dossiers (dont Aujourd'hui), `copying` exclut les dossiers, `dragstart` pose `folder: !!row.dataset.folder` et `ids` nul pour un dossier, `drop` envoie déjà `{ id: drag.id, spaceId: t.toSpace }` ; `showTarget` et `.sp.drop-into` mettent la pastille en évidence sans changement CSS.

Attention au libellé exact de la branche `dot` attendu par la vérification. Aucune modification de `shell.css` ni de `shell.html`.
  </action>
  <verify>
    <automated>node --check src/renderer/shell.js</automated>
    <automated>grep -Fq "if (dot) return dot.dataset.space === S.space.id ? null : { toSpace: dot.dataset.space, into: dot, g: null };" src/renderer/shell.js</automated>
    <automated>! grep -Fq "drag.folder || dot.dataset.space" src/renderer/shell.js</automated>
    <automated># préservation (baseline à HEAD : 1 occurrence de chaque) : ces garde-fous restent inchangés
test "$(grep -Fc "if (drag.folder && zone.to === 'today') return null;" src/renderer/shell.js)" -eq 1 && test "$(grep -Fc "const overPage = (e) => !!drag && !drag.settling && !drag.folder && !drag.space" src/renderer/shell.js)" -eq 1</automated>
  </verify>
  <done>Un dossier glissé au-dessus de la pastille d'un autre Espace produit `{ toSpace, into: dot, g: null }`, la pastille reçoit `drop-into`, et le lâcher envoie `moveToSpace` avec l'id du dossier ; la pastille de l'Espace courant reste un refus (`null`) ; les autres refus de dossiers et le CSS sont inchangés ; `node --check` passe.</done>
</task>

<task type="auto">
  <name>Task 3 : couvrir le déplacement d'un dossier dans les scénarios de la barre latérale</name>
  <files>tests/laterale.js, tests/barre.js, tests/ui/23-barre-espaces.js</files>
  <read_first>tests/laterale.js (70-145, 275-290, 448-470), tests/barre.js (135-205), tests/ui/23-barre-espaces.js (130-145), tests/finitions.js (540-560), tests/finitions2.js (308-325, 390-400), src/main/window.js (1972-2001, 2267-2301, 4100-4150, 4552-4575)</read_first>
  <action>
Dans `tests/laterale.js` :

1. Ligne 76, remplacer le stub par `w.toast = (text, ...rest) => { toasts.push(text); return toast0.call(w, text, ...rest); };` pour conserver l'action de clic (`w.toastClick()`).

2. Ligne 281, mettre à jour la liste exacte attendue du menu dossier en insérant `'tabs.moveTo'` entre `'tabs.folderToSpace'` et `'tabs.deleteFolder'`. Juste après cette vérification, contrôler que `pick(tpl, 'tabs.moveTo').submenu` propose l'autre Espace (`${other.icon} ${other.name}`, soit `📦 Voisin`) et pas l'Espace courant (`${space.icon} ${space.name}`). Contrôler aussi les cas non qualifiants avec le motif Proxy de `tests/finitions2.js:398` : avec `shared` faux (`new Proxy(w, { get: (o, k) => (k === 'shared' ? false : o[k]) })`) et avec un seul Espace (`new Proxy(w, { get: (o, k) => (k === 'data' ? { ...o.data, spaces: [o.space] } : o[k]) })`), l'article `tabs.moveTo` de `folderMenuTemplate(folder.id)` existe avec `visible === false`.

3. Après le bloc des déplacements inter-Espace d'onglets (lignes 448-468), ajouter un bloc « dossier déplacé vers un autre Espace » :
   - `wipe(); w.switchSpace(space.id);` puis créer des onglets avec `make('XYZW', space)` : trois seront placés dans le dossier via `w.move({ id, to: 'folder', folderId })` (le premier directement dans le dossier, les deux suivants dans un sous-dossier), le quatrième restera dans Aujourd'hui comme onglet témoin `stay`. Construire un dossier `mob` d'id `'lat-dossier-move'`, nom `'Déplaçable'`, icône `'🚀'`, `open: false`, contenant un sous-dossier `sub` d'id `'lat-sous-move'`, nom `'Sous'`, `open: true` ; pousser `mob` dans `space.pinned` (index 0 après `wipe()`), puis déplacer les onglets dedans. Vider `w.undoStack` et `w.redoStack`, relever `const shapeAvant = tree([mob])` et `const idx0 = space.pinned.indexOf(mob)`, vider `toasts`.
   - Visibilité du menu (cas qualifiants et non qualifiants) : `pick(w.folderMenuTemplate(mob.id), 'tabs.moveTo').submenu` contient l'article de l'Espace cible (`📦 Voisin`) et pas l'Espace courant (`${space.icon} ${space.name}`) ; via les deux mêmes Proxy, l'article `tabs.moveTo` a `visible === false` quand `shared` est faux et quand un seul Espace est proposé.
   - Actionner l'article `📦 Voisin` de `pick(w.folderMenuTemplate(mob.id), 'tabs.moveTo').submenu` (`click()`) : il déplace le dossier. Vérifier alors : `other.pinned[other.pinned.length - 1] === mob`, `!space.pinned.includes(mob)`, `tree(other.pinned) === shapeAvant` (nom, sous-dossier et onglets enfants préservés) complété par `mob.icon === '🚀' && mob.open === false && sub.open === true` (icône et état ouvert/replié du dossier et du sous-dossier explicitement contrôlés, car `tree()` n'encode ni l'un ni l'autre), `d.tabs` des enfants toujours présents avec leur `homeUrl`, `w.pendingLabel('undo') === 'undo.moveToSpace'`, `toasts.length === 1`, `toasts[0] === T('toast.folderMoved', { space: other.name })`, `w.spaceId === space.id`.
   - `w.toastClick()` avec un espion sur `w.activate` : poser `const act0 = w.activate; const activated = []; w.activate = (id) => { activated.push(id); };`, appeler `w.toastClick()`, restaurer `w.activate = act0;`, puis vérifier `w.spaceId === other.id && !activated.includes(mob.id)` (le clic mène à l'Espace cible sans tenter d'activer l'id du dossier ; `w.activeId !== mob.id` serait tautologique puisque `activeId` ne résout que des ids présents dans `data.tabs`, et `switchSpace` n'appelle pas `activate`). Puis remettre la fenêtre dans l'Espace source avant la suite : `w.switchSpace(space.id);` et vérifier `w.spaceId === space.id` (sans ce retour, `movedToast` verrait `target === this.space` et supprimerait le toast du prochain déplacement ; le toast périmé se contrôlerait depuis le mauvais Espace).
   - ⌘Z/⇧⌘Z : `w.replay('undo')` remet `mob` à `idx0` dans `space.pinned` et le retire de `other.pinned` ; `w.replay('redo')` le redéplace ; `w.replay('undo')` le remet. La fenêtre reste sur `space.id` et `mob` finit dans `space.pinned`.
   - Toast périmé : vider `toasts`, rejouer le déplacement par `w.handle('moveToSpace', { id: mob.id, spaceId: other.id })` (chemin du glisser) — la fenêtre est sur `space.id`, le toast sort —, constater le toast (`toasts.length === 1 && toasts[0] === T('toast.folderMoved', { space: other.name })`), puis `w.replay('undo')` avant `w.toastClick()` : `w.spaceId` reste `space.id`. Vérifier après ce `undo` que `space.pinned.includes(mob) && !other.pinned.includes(mob)` (le dossier est de retour dans l'Espace source).
   - Nettoyage actif/vue scindée : la fenêtre est sur `space.id` et `mob` est dans `space.pinned`. Avec `stay` (onglet témoin) et un onglet enfant `f1` du dossier vivants (`w.activate(stay); w.activate(f1);`), créer `w.splitWith(stay, f1, true)` puis déplacer le dossier par `w.handle('moveToSpace', { id: mob.id, spaceId: other.id })` ; vérifier que `w.activeId === stay` (l'onglet `stay` est choisi par `mostRecent`), que `!w.groupOf(f1)` et que `(space.splits || []).some((g) => g.includes(f1))` est faux ; annuler avec `w.replay('undo')` (le dossier revient dans `space.pinned`, la fenêtre reste sur `space.id`).
   - Changement de profil : sauvegarder `const prof0 = other.profileId;`, pousser `{ id: 'lat-move-pro', name: 'Bureau' }` dans `d.profiles`, créer `d.favs['lat-move-pro'] = []`, affecter `other.profileId = 'lat-move-pro'` ; s'assurer que deux descendants ont une vue vivante (`w.activate(f1)` et `w.activate(f2)`) puis déplacer le dossier vers `other.id` (`w.handle('moveToSpace', { id: mob.id, spaceId: other.id })`). Vérifier que `win.live.has(f1)` et `win.live.has(f2)` sont faux, que `d.tabs` et l'arbre du dossier restent intacts, puis que `w.replay('undo')` et `w.replay('redo')` fonctionnent encore. Restaurer ensuite `other.profileId = prof0`, retirer le profil de `d.profiles` et supprimer `d.favs['lat-move-pro']` ; le `redo` a laissé `mob` dans `other.pinned`.
   - Remise en état avant les refus : `w.replay('undo')` ramène `mob` dans `space.pinned` depuis `other`, puis `w.switchSpace(space.id);` ; vérifier `w.spaceId === space.id && space.pinned.includes(mob) && !other.pinned.includes(mob)`.
   - Refus : `w.handle('moveToSpace', { id: mob.id, spaceId: space.id })` (même Espace, le dossier est bien dans `space.pinned`), `{ id: mob.id, spaceId: 'inconnu' }`, message mal formé `w.handle('moveToSpace', 'n’importe quoi')`, puis `w.handle('move', { id: mob.id, to: 'today' })` et `to: 'favorites'` : le dossier reste dans `space.pinned`, absent de `space.today` et des favoris. Vérifier aussi que `w.checkIds([mob.id, f1])` reste limité aux onglets (`[f1]`).
   - Finir par `wipe(); w.switchSpace(space.id); toasts.length = 0;` pour rendre l'état aux sections suivantes.

Dans `tests/barre.js` : dans `actions` (lignes 154-177), insérer juste avant `['undo.deleteFolder', ...]` une étape `['undo.moveToSpace', () => w.moveToSpace(dossier, other.id)]`. À cet endroit `dossier` est un dossier sans onglet descendant (il contient au plus un sous-dossier vide) encore présent dans `space.pinned`, ce qui garde `deleteFolder(dossier)` sans boîte de dialogue ; `deleteFolder(dossier)` (qui passe par `locate`) le supprime ensuite depuis `other`, et la boucle état par état vérifie déplacement, annulation et rétablissement. Contrôler que les libellés `seen` et les états `snap()` restent cohérents sans changer les autres actions.

Dans `tests/ui/23-barre-espaces.js` : ligne 139, insérer `'tabs.moveTo'` entre `'tabs.folderToSpace'` et `'tabs.deleteFolder'` dans la liste exacte `attendu` du menu d'un dossier (ce test a plusieurs Espaces, l'entrée est visible et `vu` ne filtre pas `visible`).

Les descriptions de vérification restent en français, dans le style des assertions existantes (`check('…', condition, détail)`), sans dépendance ni harnais supplémentaire.
  </action>
  <verify>
    <automated>node --check tests/laterale.js && node --check tests/barre.js && node --check tests/ui/23-barre-espaces.js</automated>
    <automated>grep -Fq "w.toast = (text, ...rest) => { toasts.push(text); return toast0.call(w, text, ...rest); };" tests/laterale.js</automated>
    <automated>grep -Fq "'tabs.folderToSpace', 'tabs.moveTo', 'tabs.deleteFolder'" tests/laterale.js && grep -Fq "'tabs.folderToSpace', 'tabs.moveTo', 'tabs.deleteFolder'" tests/ui/23-barre-espaces.js</automated>
    <automated>grep -Fq "lat-dossier-move" tests/laterale.js && grep -Fq "toast.folderMoved" tests/laterale.js && grep -Fq "w.toastClick()" tests/laterale.js && grep -Fq "visible === false" tests/laterale.js</automated>
    <automated>grep -Fq "mob.icon === '🚀'" tests/laterale.js && grep -Fq "mob.open === false" tests/laterale.js && grep -Fq "sub.open === true" tests/laterale.js && grep -Fq "activated.includes(mob.id)" tests/laterale.js</automated>
    <automated>grep -Fq "w.moveToSpace(dossier, other.id)" tests/barre.js</automated>
  </verify>
  <done>`tests/laterale.js` couvre le déplacement réussi d'un dossier riche (menu, ordre en fin de `pinned` cible, source vidée, nom/icône/`open` et enfants avec `homeUrl` conservés, icône et `open` contrôlés explicitement), le toast et son clic avec un espion sur `w.activate` vérifiant qu'aucun appel n'a lieu avec l'id du dossier, le toast périmé après ⌘Z (fenêtre revenue dans l'Espace source avant le contrôle), ⌘Z/⇧⌘Z, le remplacement de l'onglet actif et la sortie de vue scindée, la destruction des vues au changement de profil puis l'undo/redo, les refus (même Espace, Espace inconnu, message mal formé, Aujourd'hui/Favoris) et la limite de `checkIds` aux onglets ; la liste exacte du menu dossier inclut `tabs.moveTo`, son sous-menu est contrôlé et les cas non qualifiants (`shared` faux, un seul Espace) vérifient `visible === false`. `tests/barre.js` ajoute une étape `undo.moveToSpace` de dossier à la suite annulation/refaire et `tests/ui/23-barre-espaces.js` met à jour la liste exacte du menu dossier. `node --check` passe sur les trois fichiers et les greps réussissent.</done>
</task>

</tasks>

<threat_model>
## Trust Boundaries

| Boundary | Description |
|----------|-------------|
| renderer (coque `orbx://`) → processus principal | Message IPC `moveToSpace` portant `{ id, spaceId }` pour un dossier ou un onglet ; la coque est déjà une page Orbx de confiance, mais les valeurs restent non fiables |
| Espace d'un profil → Espace d'un autre profil | Le déplacement change la session Chromium propriétaire des onglets descendants ; une vue réutilisée verrait les cookies du mauvais profil |
| fenêtre partagée ↔ autres fenêtres partageant `data` | `forget`/`layout()` doivent toucher toutes les fenêtres qui partagent le même état |

## STRIDE Threat Register

| Threat ID | Category | Component | Severity | Disposition | Mitigation Plan |
|-----------|----------|-----------|----------|-------------|-----------------|
| T-fzb-01 | Tampering | `OrbxWindow.handle` case `moveToSpace` → `moveToSpace` | medium | mitigate | Aucune nouvelle route IPC : `moveToSpace` relit `locate(id)` et l'Espace cible, refuse même Espace/inconnu, et le garde `isFolder && loc.list !== 'pinned'` interdit toute destination hors épinglés ; `checkIds` et `moveManyToSpace` restent limités aux onglets ; le menu n'est visible que si `this.shared` et plusieurs Espaces. |
| T-fzb-02 | Information disclosure | `moveToSpace`/`restorePlaces` lors d'un changement de profil | high | mitigate | Pour chaque id de `walk([loc.node])` et de `walk(p.node.children)`, `OrbxWindow.destroyView` est appelé quand `profileId` diffère, afin qu'aucune WebContentsView de l'ancien profil ne serve le nouvel Espace (cookies/session) ; le déplacement et son rejeu appliquent la même règle. |
| T-fzb-03 | Tampering | toast périmé après ⌘Z (`movedToast`) | low | mitigate | Le clic relit `locate(id)` et sort si le dossier n'est plus dans l'Espace cible (`now.space !== target`), sans changer d'Espace ni activer d'id de dossier. |
| T-fzb-SC | Tampering | Installations npm/pip/cargo | low | accept | Aucune installation ni modification de `package.json` ; seuls des fichiers du dépôt sont modifiés. |
</threat_model>

<verification>
- Validations statiques (exécutables sans lancer l'application) : `node --check` sur `src/main/window.js`, `src/shared/locales.js`, `src/renderer/shell.js`, `tests/laterale.js`, `tests/barre.js` ; greps des tâches 1 à 3 ; revue du diff `git diff -- src/main/window.js src/shared/locales.js src/renderer/shell.js tests/laterale.js tests/barre.js`.
- Sur le diff : `moveManyToSpace`, `checkIds`, `palette.moveTab` et les autres entrées de `folderMenuTemplate` ne doivent pas être modifiés ; aucune nouvelle dépendance ni fichier de configuration.
- Scénarios laissés à l'auteur (ne pas les lancer depuis l'exécution) : `ORBX_SCENARIO=tests/laterale.js node scripts/dev.js --selftest`, `ORBX_SCENARIO=tests/barre.js node scripts/dev.js --selftest`, puis `npm test`.
- Vérification manuelle attendue côté produit : glisser l'en-tête d'un dossier sur la pastille d'un autre Espace, cliquer « Déplacer vers » dans le menu du dossier, cliquer le toast, puis ⌘Z / ⇧⌘Z.
</verification>

<success_criteria>
- Un dossier glissé sur la pastille d'un autre Espace (ou choisi via « Déplacer vers ») arrive en fin de `pinned` de l'Espace cible, disparaît de la source, conserve nom, icône, `open`, onglets et sous-dossiers, et reste absent d'Aujourd'hui et des Favoris.
- Les onglets descendants sont oubliés (`forget`) et, si le profil diffère, leurs vues sont détruites ; l'onglet actif d'un descendant est remplacé dans l'Espace source ; toutes les fenêtres partageant les données sont re-layoutées.
- Le toast `toast.folderMoved` existe en FR et EN, son clic mène à l'Espace cible sans activer l'id du dossier, et un toast périmé après ⌘Z est inerte.
- ⌘Z/⇧⌘Z annulent/refont le déplacement en une action `undo.moveToSpace` et restaurent le dossier à son rang d'origine avec le nettoyage des descendants au rejeu.
- Le menu dossier expose « Déplacer vers » avec les autres Espaces seulement en fenêtre partagée multi-Espaces, sans altérer les autres entrées ; `tests/laterale.js` et `tests/barre.js` couvrent le parcours et passent `node --check` ; aucune régression des déplacements d'onglets, de `checkIds` ni des garde-fous incognito/fenêtre vierge.
</success_criteria>

<output>
Créer `.planning/quick/261215-fzb-pouvoir-d-placer-un-dossier-avec-tout-son-contenu-d-un-espac/261215-fzb-SUMMARY.md` quand c'est terminé.
</output>
