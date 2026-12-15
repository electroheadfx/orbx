# Quick Task 261215-fzb: Déplacer un dossier d'un Espace à un autre — Research

**Researched:** 2026-12-15
**Domain:** Orbx sidebar state model (Electron main + classic-script renderer), no new dependency
**Confidence:** HIGH — everything below was read in this repo this session

## Summary

Moving a tab between Spaces already exists (`moveToSpace`), and the renderer already routes a
pill drop to it with `{ id, spaceId }` (line 1871). Two things block folders: `dropTarget`
explicitly refuses a folder over a pill (line 1771), and `moveToSpace` is written for a single
tab (`OrbxWindow.forget(id)`, `this.data.tabs[id].homeUrl`, `activeId === id`,
`movedToast` clicking `activate(id)`). The folder node itself is already understood by
`locate`, `placeOf` and `restorePlaces` (`p.node.type === 'folder'` branches), so undo/redo of
the node's position works today; the only gap there is per-descendant cleanup when the Space
changes. The rest is one menu entry (`folderMenuTemplate`), one locale key, and tests.

**Primary recommendation:** branch on `loc.node.type === 'folder'` inside `moveToSpace` (walk
the descendants for `forget`/`destroyView`, push `loc.node` at the end of `target.pinned`,
folder-specific toast, active-tab replacement computed after removal), remove only `drag.folder`
from the dot check in `shell.js`, add a `tabs.moveTo` submenu in `folderMenuTemplate`, extend
`restorePlaces` to clean descendants of a folder whose Space changed, and add `toast.folderMoved`.

## Project Constraints (from CLAUDE.md)

- No framework, no bundler, no transpilation; CommonJS in `src/main/`, classic scripts in
  `src/renderer/`, relative `require` only.
- Main process owns state and policy; renderer only sends `window.orbx` messages.
- French reference strings in `src/shared/locales.js`, English fallback; French comments and
  test names, 2-space indent, single quotes, `[orbx]`-prefixed `console.error`, no `console.log`.
- Tests: the repo uses `npm test` (`scripts/dev.js --selftest`), `node --test`, `npm run test:ui`;
  do not run the app; Vitest is not configured despite the CLAUDE.md note.
- Do not add runtime dependencies or config files.

## Integration Map (existing behavior, verified)

| Piece | Location | Current behavior |
|---|---|---|
| Folder row drag | `src/renderer/shell.js:123,127-128` | `<div class="row" draggable="true">…` head gets `dataset.id = it.id` and `dataset.folder = '1'` `[VERIFIED: src/renderer/shell.js:127-128]` |
| Drag payload | `src/renderer/shell.js:1638-1640` | `const many = !row.dataset.folder && sel.size > 1 && sel.has(row.dataset.id) ? visibleTabIds().filter((id) => sel.has(id)) : null;` then `drag = { id: row.dataset.id, folder: !!row.dataset.folder, ids: many && many.length > 1 ? many : null };` — a folder drag never carries `ids` `[VERIFIED: src/renderer/shell.js:1638-1640]` |
| Pill drop target | `src/renderer/shell.js:1767-1771` | `if (dot) return drag.folder \|\| dot.dataset.space === S.space.id ? null : { toSpace: dot.dataset.space, into: dot, g: null };` — the `drag.folder` clause is the only blocker `[VERIFIED: src/renderer/shell.js:1771]` |
| Drop dispatch | `src/renderer/shell.js:1871` | `if (t.toSpace) { send('moveToSpace', { ...(drag.ids ? { ids: drag.ids } : { id: drag.id }), spaceId: t.toSpace }); return endDrag(); }` — already sends `{ id: folderId, spaceId }` `[VERIFIED: src/renderer/shell.js:1871]` |
| Pill highlight CSS | `src/renderer/shell.css:775` | `.sp.drop-into { color: var(--accent); transform: scale(1.25); }` already exists `[VERIFIED: src/renderer/shell.css:775]` |
| Pills rendered | `src/renderer/shell.js:313-315` | only when `list.length > 1`; each `<button class="sp…" data-space="…" draggable="true">` `[VERIFIED: src/renderer/shell.js:313-315]` |
| IPC router | `src/main/window.js:4951-4954` | `case 'moveToSpace': … return Array.isArray(a.ids) ? this.moveManyToSpace(a.ids, String(a.spaceId)) : this.moveToSpace(String(a.id), String(a.spaceId));` `[VERIFIED: src/main/window.js:4951-4954]` |
| `moveToSpace` | `src/main/window.js:1972-1990` | tab-only body (see quotes below) `[VERIFIED: src/main/window.js:1972-1990]` |
| `movedToast` | `src/main/window.js:1994-2001` | `this.switchSpace(target.id); this.activate(id);` `[VERIFIED: src/main/window.js:1994-2001]` |
| `activate` folder guard | `src/main/window.js:1543-1545` | `const loc = this.locate(id); if (!loc \|\| loc.node.type === 'folder') return;` — calling it with a folder id is already a no-op `[VERIFIED: src/main/window.js:1543-1545]` |
| `locate` on a folder | `src/main/window.js:726-740` | scans `favs`, `today`, then `findNode(space.pinned, id)` — a folder id is found with `list: 'pinned'`, `space`, `node` `[VERIFIED: src/main/window.js:733-738]` |
| `walk` / `findNode` | `src/main/window.js:157-174` | `walk` yields descendant tab ids recursively; `findNode` finds folders by id `[VERIFIED: src/main/window.js:157-174]` |
| `forget` | `src/main/window.js:670-677` | for every window sharing `data`: `leaveSplit(id)`, delete `activeBySpace[sid] === id`, `media.drop(w, id)` `[VERIFIED: src/main/window.js:670-677]` |
| `destroyView` | `src/main/window.js:1352-1356` | `const rt = live.get(id); if (!rt) return; live.delete(id);…` — safe on any tab id `[VERIFIED: src/main/window.js:1352-1356]` |
| `placeOf` / `restorePlaces` | `src/main/window.js:2241-2301` | folder nodes are recorded (`placeOf` line 2257-2258) and re-inserted as `p.node` (`arr.splice(…, p.list === 'pinned' ? node : p.id)`, line 2287-2288), but folders hit `if (p.node.type === 'folder') continue;` before the cross-space cleanup (line 2289) `[VERIFIED: src/main/window.js:2267-2301]` |
| Folder menu | `src/main/window.js:4552-4571` | no "Déplacer vers"; existing `tabs.folderToSpace` uses `visible: this.shared` `[VERIFIED: src/main/window.js:4567]` |
| Tab menu "Déplacer vers" pattern | `src/main/window.js:4479,4537-4538` | `others.map((s) => ({ label: spaceLabel(s, this.data, this.space.profileId), click: () => this.moveToSpace(id, s.id) }))` `[VERIFIED: src/main/window.js:4479]` |
| Multi-select boundary | `src/main/window.js:2008-2013` | `checkIds` keeps `this.orderedIds().filter((id) => wanted.has(id) && this.data.tabs[id])` — folders excluded `[VERIFIED: src/main/window.js:2008-2013]` |
| Other callers of `moveToSpace` | `src/main/palette.js:150-168`, `window.js:2142-2143` | `palette.moveTab` passes `w.activeId` (always a tab); `moveManyToSpace` passes ids from `checkIds` — both stay tab-only, no regression `[VERIFIED: src/main/palette.js:152-159]` |
| Incognito / blank | `src/main/window.js:367-369` | detached data with one synthetic space, so no second pill and no second Space in menus `[VERIFIED: src/main/window.js:367-369]` |
| `shared` | `src/main/window.js:657-659` | `get shared() { return !this.incognito && !this.blank; }` `[VERIFIED: src/main/window.js:657-659]` |

## Required changes

### 1. `src/main/window.js` — `moveToSpace` (1972-1990)

Current body (verbatim, required to adapt):

```js
  moveToSpace(id, spaceId) {
    const loc = this.locate(id);
    const target = this.data.spaces.find((s) => s.id === spaceId);
    if (!loc || !target || loc.space === target) return;
    const wasActive = this.activeId === id;
    const next = wasActive ? this.nextActiveAfter(id, this.space) : null;
    const before = this.places([id]);
    OrbxWindow.forget(id, this.data);
    // Changer de profil change de cookies : la page sera rechargée.
    if (loc.space && loc.space.profileId !== target.profileId) OrbxWindow.destroyView(id);
    loc.arr.splice(loc.index, 1);
    if (loc.list === 'pinned') target.pinned.push(loc.node);
    else { target.today.unshift(id); delete this.data.tabs[id].homeUrl; }
    if (wasActive && next) this.activeBySpace[this.space.id] = next;
    this.recordPlaces('undo.moveToSpace', before);
    for (const w of windows.values()) if (w.data === this.data) w.layout();
    this.changed();
    if (!this.replaying) this.movedToast(id, target);
  }
```

Branch on `const isFolder = loc.node.type === 'folder';`:

- Defensive guard: `if (isFolder && loc.list !== 'pinned') return;` — `locate` only finds folders in
  `pinned`, so target list is always `pinned` (never `today`/`favorites`).
- `const ids = isFolder ? [...walk([loc.node])] : [id];` — `walk` recurses through sub-folders
  `[VERIFIED: src/main/window.js:169-174]`.
- `for (const tid of ids) OrbxWindow.forget(tid, this.data);` — cleans split, `activeBySpace` and
  mini-player in all windows sharing `data`.
- `if (loc.space && loc.space.profileId !== target.profileId) for (const tid of ids) OrbxWindow.destroyView(tid);`
- Splice `loc.arr` and `target.pinned.push(loc.node)` — pushes the same object, so name, icon,
  `open` and all children (nested folders + tabs, with `homeUrl`) are preserved. The
  `else { target.today.unshift(id); delete this.data.tabs[id].homeUrl; }` branch must stay
  tab-only (a folder cannot reach it after the guard).
- Active replacement: `const wasActive = isFolder ? !!this.activeId && ids.includes(this.activeId) : this.activeId === id;`.
  For a tab keep `nextActiveAfter` + `if (wasActive && next) this.activeBySpace[this.space.id] = next;`
  unchanged. For a folder compute **after** the splice/forget: `if (wasActive) { const next = this.mostRecent(loc.space); if (next) this.activeBySpace[loc.space.id] = next; else delete this.activeBySpace[loc.space.id]; }`
  (same pattern as `removeTabs`, `src/main/window.js:2599-2605`). Do not compute before removal:
  `nextActiveAfter`/`mostRecent` would still see descendants inside the folder.
- Keep `recordPlaces('undo.moveToSpace', before)`, `layout()` on all sharing windows, `changed()`,
  and `if (!this.replaying) this.movedToast(id, target);`. `placeOf`/`restorePlaces` already
  handle the folder node and nested `parentId`.

### 2. `src/main/window.js` — `movedToast` (1994-2001)

Current body:

```js
  movedToast(id, target, n = 1) {
    if (target === this.space) return;
    this.toast(t(n > 1 ? 'toast.tabsMoved' : 'toast.tabMoved', { space: target.name, n }), null, () => {
      if (!this.data.spaces.includes(target) || !this.locate(id)) return;
      this.switchSpace(target.id);
      this.activate(id);
    });
  }
```

Adapt for folders: detect `const loc = this.locate(id); const folder = !!loc && loc.node.type === 'folder';`,
use `folder ? 'toast.folderMoved' : (n > 1 ? 'toast.tabsMoved' : 'toast.tabMoved')`, and in the
click handler only call `this.activate(id)` when not a folder (though `activate` already returns
early for a folder `[VERIFIED: src/main/window.js:1545]`). Also guard stale toasts after undo:
check `const now = this.locate(id); if (!this.data.spaces.includes(target) || !now || now.space !== target) return;`
so clicking an old folder toast after ⌘Z does not switch to a Space that no longer has it.

### 3. `src/main/window.js` — `restorePlaces` (2267-2301)

Folders already move back/forward as nodes (`p.node` reinserted at `clamp(p.index)` with
`parentId`), but line 2289 `if (p.node.type === 'folder') continue;` skips the cleanup block at
2295-2299 that tabs get:

```js
      const was = from.get(p.id);
      if (was !== undefined && was !== space) {
        OrbxWindow.forget(p.id, d);
        if (was && space && was.profileId !== space.profileId) OrbxWindow.destroyView(p.id);
      }
```

For undo/redo of a folder across Spaces to leave no stale `activeBySpace`, split membership or
view behind (especially across profiles), run that block for each descendant before the
`continue`: compute `was = from.get(p.id)` (already filled for every `p` in the loop at
2270-2275, since `p.node.type === 'folder'` passes `todo`), and when `was !== undefined && was !== space`,
loop `for (const tid of walk(p.node.children))` calling `OrbxWindow.forget(tid, d)` and, if
`was.profileId !== space.profileId`, `OrbxWindow.destroyView(tid)`. Then `continue` as today.
This makes undo (`restorePlaces(before)`) and redo (`restorePlaces(after)`) symmetric with the
move-time cleanup.

### 4. `src/main/window.js` — `folderMenuTemplate` (4552-4571)

Add a "Déplacer vers" submenu modelled on `tabsMenuTemplate` (4537-4538) without altering the
other entries:

```js
const others = this.data.spaces.filter((s) => s !== this.space);
// in the returned template, e.g. just after tabs.folderToSpace:
{ label: t('tabs.moveTo'), visible: this.shared && others.length > 0,
  submenu: others.map((s) => ({ label: spaceLabel(s, this.data, this.space.profileId), click: () => this.moveToSpace(id, s.id) })) },
```

- Reuses existing keys `tabs.moveTo` (`'tabs.moveTo': 'Déplacer vers'` `[VERIFIED: src/shared/locales.js:159]`,
  EN line 1444) and `undo.moveToSpace` (`[VERIFIED: src/shared/locales.js:278]`, EN line 1562).
- `spaceLabel(..., this.space.profileId)` appends the profile name when several profiles exist
  (same as tab menu line 4479).
- Visible only in a shared window with at least two Spaces (`this.shared` line 657-659).
- Placement is a choice; recommended between `tabs.folderToSpace` and the final separator +
  `tabs.deleteFolder`. Whatever position is chosen, update the exact-order test at
  `tests/laterale.js:281`.

### 5. `src/renderer/shell.js` — `dropTarget` (1771)

Only remove the `drag.folder ||` clause:

```js
if (dot) return dot.dataset.space === S.space.id ? null : { toSpace: dot.dataset.space, into: dot, g: null };
```

Keep every other folder guard intact: `overPage` (1781), `gridTarget` (1693), `listTarget`
today refusal (1729), `dropPulse` only for `into` folder (1873), `copying` (1848), tear-off
(1664). `showTarget` already toggles `drop-into` on `t.into` (the pill), and `.sp.drop-into`
styling exists (shell.css:775), so no CSS work. Same-Space pill remains a no-op (`null`).
Incognito/blank have only one pill (`list.length > 1` check, shell.js:313), so the dot path
cannot fire there.

### 6. `src/shared/locales.js`

Add one key in both tables, next to the tab-move toasts:

- FR (after line 174): `'toast.folderMoved': 'Dossier déplacé vers {space} — clique pour y aller',`
- EN (after line 1459): `'toast.folderMoved': 'Folder moved to {space}! Click to go there.',`

Reuse `tabs.moveTo` and `undo.moveToSpace`; no other locale needed.

## Pitfalls

1. **Folder not in `today`/`favorites`.** `move()` already refuses a folder outside
   `pinned`/`folder` (`if (isFolder && to !== 'pinned' && to !== 'folder') return;`
   `[VERIFIED: src/main/window.js:1954]`); keep `moveToSpace` pushing folders only to `target.pinned`.
2. **`forget(id)` with the folder id is a silent no-op** (no tab has that id) — loop over
   `walk([loc.node])`; forgetting the descendants also clears `activeBySpace`, splits and the
   mini-player (`media.drop`) in every shared window.
3. **`wasActive` for a folder.** `this.activeId === id` is never true for a folder; check whether
   the current active tab is a descendant, and pick the replacement after removal
   (`mostRecent(loc.space)`), not with `nextActiveAfter` before removal (which can return a
   sibling inside the folder).
4. **`movedToast` click and stale toast.** `activate(folderId)` is already a no-op in `activate`,
   but staying in the target Space after ⌘Z would still be wrong; check `now.space === target`.
5. **Undo/redo cleanup.** `restorePlaces` currently skips folder descendants (line 2289), so
   splitting/active/view cleanup is one-sided across undo/redo; add the descendant cleanup block.
6. **Menu exact-order test.** `tests/laterale.js:281` asserts the full folder-menu label list;
   add `'tabs.moveTo'` at the chosen position. `tests/finitions.js:78,385` only use `.includes`.
7. **Toast test stub.** `tests/laterale.js:76` wraps `w.toast = (text) => { toasts.push(text); return toast0.call(w, text); };`
   and drops the click callback; to exercise `w.toastClick()` there, forward `...rest` (as
   `tests/finitions.js:37` does).
8. **Profile-change test setup.** Follow `tests/finitions2.js:315-318`: push
   `{ id: 'lat-pro', name: 'Bureau' }` into `d.profiles`, create `d.favs[pro.id] = []`, set
   `other.profileId = pro.id`, then restore/remove both afterwards.
9. **`checkIds` / `moveManyToSpace` untouched.** Folders are never selectable (`many` is null for
   folder drag; `checkIds` keeps only `d.tabs[id]`); do not extend either.
10. **`palette.moveTab`** calls `moveToSpace(w.activeId, …)`; `activeId` is always a tab, so the
    new folder branch cannot alter palette behavior.

## Test plan (targeted)

In `tests/laterale.js`, right after the existing inter-Space moves (lines 462-468, after
`wipe()`):
- Build a folder in `space.pinned` with name, icon, `open: false`, a tab and a nested sub-folder
  with a tab (tabs from `make()`).
- `w.handle('moveToSpace', { id: folder.id, spaceId: other.id })`: folder is last in
  `other.pinned` (`other.pinned[other.pinned.length - 1] === folder`), absent from `space.pinned`,
  name/icon/open/children/tree unchanged, child tabs still in `d.tabs` with their `homeUrl`,
  `w.pendingLabel('undo') === 'undo.moveToSpace'`, toast text equals
  `T('toast.folderMoved', { space: other.name })`; `w.toastClick()` lands in `other.id` and does
  not set `w.activeId` to the folder id.
- ⌘Z (`w.replay('undo')`) puts the folder back at its original index in `space.pinned`; ⇧⌘Z
  (`redo`) re-moves it.
- Refusals: same-Space pill target, unknown `spaceId`, malformed message leave state unchanged;
  `w.handle('move', { id: folder.id, to: 'today' })` and `to: 'favorites'` leave it pinned.
- Profile change: with a child tab live (`win.live.has(child)`), move to a different-profile
  Space and assert `!win.live.has(child)` while children/data are intact; undo/redo again.
- Optional cleanup check: split a child tab with another tab (`w.splitWith`), move the folder,
  assert the split group is gone and the former active tab was replaced.
- Optional UI coverage: `tests/ui/04-glisser.js` or `06-espaces.js` with `ctx.glisser` from the
  folder head to the other pill, asserting the folder in the target Space (renderer change is
  one line, `dropTarget`).

In `tests/barre.js`, the multi-selection menu label list (line 96) is unchanged. Optionally add
one `['undo.moveToSpace', () => w.moveToSpace(folderId, other.id)]` entry to the undo-suite
`actions` array (lines 154-177, using a folder still present before the final `deleteFolder`) so
the state-by-state undo/redo loop covers a folder move; keep it before the `deleteFolder` step
because that action removes `dossier`.

## Verification

- No package is installed or changed; package legitimacy audit is N/A.
- After implementation: `npm test` (or `ORBX_SCENARIO=tests/laterale.js node scripts/dev.js --selftest`,
  `ORBX_SCENARIO=tests/barre.js …`) and `node --test` if any pure logic changes; UI tests only if
  the drag path is also covered there.

## Assumptions Log

| # | Claim | Section | Risk if Wrong |
|---|-------|---------|---------------|
| A1 | HTML5 folder drag onto a pill behaves like the existing tab drag once `dropTarget` returns the target (`showTarget`, `drop` handler) | 5 | If not, the UI drag needs a renderer check; `moveToSpace` and menu path still work |
| A2 | Choosing to place "Déplacer vers" after `tabs.folderToSpace` is acceptable UX | 4 | Only menu order changes; tests assert the new order either way |
