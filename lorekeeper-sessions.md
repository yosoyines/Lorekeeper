# Lorekeeper — Session Log

The running history, split out of `lorekeeper-master-spec.md` on 9 October 2026. That file had reached 220 KB, a third of it this table, with rows up to 5,700 characters — which is why document previews fell back to raw markdown and it became painful to read.

**Nothing here is current behaviour.** The spec describes how the app works now; this describes how it got there. Read it when you need to know *why* a decision was made, or what a past session already tried.

## About the numbering

Sessions 1 to 36 are kept under the labels they were written with, including the lettered ones (22b to 22d, 35b to 35o). Those letters were a mistake — each was a separate session and deserved its own number — but 169 references across the spec point at these labels, and some plain references like "session 35" mean the whole run rather than that one sitting. Renumbering would have silently changed what those sentences pointed at.

So: the past keeps its labels, and **from session 37 onwards the numbering is plain — no letters, one number per session.**

Two rows cover more than one session each and could not be split, because they were written as a single summary: **35h-k** (four sessions) and **35l-m** (two). Counting those, this log covers about 53 sessions in 49 entries.

---

## Session 1

**Jun 17**

Core app: worlds/characters/lorebooks/collections/personas, auto-save to disk, image relpath system, batch import with badges, dashboard, character templates, backup/restore, basic tools, markdown preview, drag-reorder, sidebar collapse, quick find

## Session 2

**Jun 18**

Collections top-level page, TagSelector (659 tags + 21 CW), tag templates, world tag suggestions, personality/plot/nationality/color/diff tools, site checklist, custom HSL color picker

## Session 3

**Jun 18**

Claude integration, lorebook entry templates, help page (13 sections), Settings page, auto-fill folder/filename on creation

## Session 4

**Jun 18**

Fixed all Babel syntax errors; extracted ScanBadge/ScanTagChips; batch import tag chips

## Session 5

**Jun 18**

Sidebar Export -> Backup; world topbar Export ZIP (platform-ready stripped JSONs); `exportPlatformZip` IPC handler

## Session 6

**Jun 18**

Export to Markdown for characters/lorebooks/collections (CharExportTab, LoreExportPanel, CollExportPanel); Edit/Export tab bars

## Session 7

**Jun 19**

Persona + Template Export MD buttons

## Session 8

**Jun 19**

EsperTool, HockeyTool, SwimTool added to Tools panel

## Session 9

**Jun 19**

WesternZodiacTool, ChineseZodiacTool; RelationshipsPage (SVG map, draggable nodes, labeled edges) added to right panel Map tab

## Session 10

**Jun 19**

Relationship map fixes: collection-aware character filter, draggable edit popup, correct Tabler 2.44 icons, esper ranks changed to F-S letters

## Session 11

**Jun 19**

LorePage full-page (replaces inline LoreboookEditor): char-detail layout with Chapters/Settings/Export tabs; world lorebooks tab -> card grid; `openLore`/`openChar` navigation helpers

## Session 12

**Jun 19**

CollPage full-page (replaces inline collection detail): char-detail layout with Edit/Export tabs; world collections tab -> card grid; `openColl` helper; navigation pattern now unified across all four content types

## Session 13

**Jun 19**

UI consistency pass: TemplatesPage/TemplateEditor CSS classes, PersonaDetailPage tab bar chrome, World Info tab CSS classes, portrait cards bumped to 200px, world/collection banners aligned to 80px, filter buttons cleaned of emoji+counts

## Session 14

**Jun 19**

Settings and World Info tabs made full-width (removed max-width caps); font size fix — now applied globally via App-level effect setting `document.documentElement.style.fontSize` directly (previous version set an unused CSS variable); Notes field added to World Info tab

## Session 15

**Jun 19**

Performance fix for Notes/text-field lag: `update()` switched from `JSON.parse(JSON.stringify())` to `structuredClone()`; `main.js` `saveData` switched from sync to async write with compact (non-pretty-printed) JSON; spec fully reviewed and cleaned up — removed duplicate/out-of-order entries, added Relationship Map section, added Babel Gotchas reference section, added Performance Notes section

## Session 16

**Jun 19**

**Data-loss incident and recovery.** A race condition (autosave firing before initial load resolved) overwrote the real 30MB+ data file with the empty default shape. Recovered characters via independent Companions/Lorebooks/Collections auto-save files; notes and app-only fields (schedule status etc.) were not recoverable. Built three-layer data safety architecture: (1) `dataLoaded` guard blocks autosave until load completes, (2) `main.js` shrink-refuse check rejects any write under 50% of the existing file's size and redirects it to a `.SUSPICIOUS.json` file instead, (3) rolling `lastgood.json` backup on every successful write. Added independent standalone `.md` notes backup per world + global scratchpad (`Notes\` folder), wired from both the right-panel Notes tab and World Info tab, with a "Notes Backups" panel on Batch Import. Also fixed a separate pre-existing bug surfaced during this incident: the inline Site Checklist IIFE inside `DashboardPage` called `useState` after a conditional early-return, violating React's Rules of Hooks and crashing the Dashboard whenever the checklist's item count changed between zero and nonzero — extracted to its own `SiteChecklistPanel` component. Fixed Site Checklist to also flag posted/public items that have never been synced (previously required `site_last_synced_at` to already exist, so never-synced items could never be flagged no matter how many edits). Fixed Schedule tab's status dropdown to auto-stamp `posted_dates` when set to Posted (previously only the Dashboard banner button did this). Discovered and fixed `parseTimestamp()` bug: Saucepan's timestamp format is unparseable by native `Date()`, silently breaking every "local newer" comparison involving a site-imported timestamp. Fixed batch import to preserve the platform image UUID from site exports (was being discarded in favor of local file paths), derive `posted_dates` from the site's `posted_at`/`updated_at` instead of leaving it empty, and use the site's real `updated_at` instead of overwriting it with import time. Added force-import overrides (per-item "Import anyway" button + global "Force import all" toggle) for restoring from a Saucepan companion backup export. Re-fixed four UI width regressions that had silently reverted across project re-uploads (Settings, World Info, Template editor, Persona "New" button) — root cause identified as chat-session fixes not yet being re-synced to project knowledge between turns.

## Session 17

**Jun 19**

Fixed dead "add in Settings" link in the Claude panel's no-API-key nudge (was a no-op `onClick={()=>{}}` stub; threaded `setPage` through `RightPanel` -> `ClaudePanel`). Fixed `export-file` IPC handler in `main.js`, which was hardcoded to always show a "JSON" filter in the save dialog regardless of the actual file being exported — affected every Export MD button in the app (characters, lorebooks, collections, personas, templates); now picks the filter from the file's real extension and defaults the save dialog to `I:\Lorekeeper\`. Updated `.gitignore` to include the new `Templates\` and `Notes\` auto-save folders and the safety-net backup files. Rewrote the GitHub section of this spec with an explicit, repeatable, verified command sequence (status check -> explicit `git add` of named files, never `git add .` -> commit -> push -> status verify -> optional tag), plus a "how to tell if project knowledge is stale" troubleshooting note, directly in response to the repeated-regression problem from session 16.

## Session 18

**Jun 19**

**Export field-accuracy pass, found by diffing real Lorekeeper-vs-Saucepan exports of the same items.** Fixed `exportChar`'s incomplete strip list (was missing `posted_dates`/`companion_folder`/`site_last_synced_at`/`lorebook_entry_text`/`lorebook_entry_title`/`voice_catalog_id` — only `exportWorldPlatformZip` had the complete list). Fixed `exportColl`'s field-name bug: Lorekeeper's `definition` field was never renamed to the platform's `description` field, meaning every collection export before this fix had no description on the site's side. Fixed `exportLore`'s stale `collaboration_type`: now derived fresh from `access_level` at export time instead of passed through a potentially-contradictory stored value. Added export warnings to `exportLore` (missing image UUID, no tags, Open definition protection) matching the existing character warning pattern, which lorebooks never had before. Fixed Site Checklist to catch brand-new public lorebooks/collections that have never been synced (previously gated on `has_been_public`, which only becomes true *after* a first successful export, creating a chicken-and-egg gap for first-time exports). Added an app-only `status` field (Draft/Ready) for lorebooks, shown in Quick Info and excluded from export, to give new lorebooks a way to signal "still in progress" since `access_level` only distinguishes private/public. Added drag-and-drop chapter reordering to `LoreChaptersTab` (was click-to-select only). Fixed the lorebook MD export Preview button, which had been silently broken since session 11: `LorePage` was passing a hardcoded `loreMdPreview={false}` and a no-op `setLoreMdPreview={()=>{}}` into `LoreExportPanel` instead of real state, so clicking Preview updated nothing. Added a "Last updated" row to the character Quick Info sidebar. Added a shared `WorldFilterDropdown` component and migrated Characters/Lorebooks/Collections/Templates list pages to use it instead of one-button-per-world inline rows, which would have broken visually as the world count grows; Characters also got a matching funnel-style status filter dropdown (Draft/Ready/Posted).

## Session 19

**Jun 20**

**Integrity check session — found genuine new bugs, not sync regressions.** Fixed the top-level Characters nav page bypassing `openChar` entirely (raw `setSelectedChar(c)=>{...}` call that never set `selectedWorld`, causing the right-panel Notes tab to show the wrong/global notes when opening a character from that specific page — see Navigation helpers note). Fixed the sidebar `height:100vh` fix from session 18 silently breaking again at any font size other than "Normal," because `vh` doesn't reliably co-scale with the `zoom`-based font feature — switched to `height:100%` (see new CSS Gotchas section). Fixed a completely missing required `anthropic-version` header on every Claude API call — every request failed regardless of API key validity, easy to misdiagnose as a key problem. Fixed the sidebar collapse/expand button becoming unreachable (zero remaining width at 52px collapsed) by stacking logo + toggle vertically when collapsed instead of horizontally. Renamed "Batch Import" to "Import/Export," removed the sidebar footer entirely (was contributing to the header-scroll bug) and moved its Import/Backup buttons into a new "Quick Import / Backup" card at the top of that page. Added editable Image ID (UUID) fields for lorebooks (was read-only and only rendered if a UUID already existed — impossible to ever set one) and collections (had no field at all, anywhere). Fixed lorebook_templates being silently dropped from per-world backups (flat top-level array, missing from the per-world backup's custom export object) on both the export and restore sides. Fixed `.export-panel`'s leftover `max-width:600px` making the Export tab look half-width on Characters/Lorebooks/Collections. Added a topbar visual separator between page-action buttons and the Notes panel toggle (Delete was sitting flush against it). Cleaned up the Plot tool: world dropdown now only lists worlds with custom archetypes set up, and removed `WorldPlotEditor`'s always-visible full-archetype-list clutter under the roll buttons.

## Session 20

**Jun 20**

**Theme System.** Built `generateTheme(accentHex)` + `applyTheme(themeVars)`, deriving a full dark+light theme pair from one accent color by reusing the existing `hexToHsl`/`hslToHex` color utilities (same math the Color tool already used for harmony palettes). Feasible specifically because — unlike font-size — the app's color system already runs through ~11 consistent CSS custom properties, so swapping them at the root genuinely re-themes everything with no per-component rewrite. Built `ThemeGenerator` UI component in Settings → Appearance: accent hex input, Dark/Light toggle, live mock preview panel before committing, Apply (disabled when preview matches saved state) and Reset to default. Added an App-level `useEffect` (same pattern as the font-size `zoom` effect) that applies the saved theme from `data.settings.theme` on load and whenever it changes, so it persists across restarts. Added `theme` to the Settings data model. Updated What's Next to mark "Global themes" done, distinguishing it from the still-unbuilt Colorblind mode (a related but separate problem — hue remapping for specific colorblindness types, not accent-color choice).

## Session 21

**Jun 22**

**Lorebook/collection backup-restore panels; portrait profile_pic sync; collection character navigation fix.** Added `LoreItemRestoreCard` component to lorebook Export tab and `CollItemRestoreCard` to collection Export tab — paste-area + drag-drop JSON zone + validation + Restore Data button. Validation is deliberately minimal: lorebooks only check `name` (string) and `content` (array); collections only check `name` (string). `selected_chapter_index` is never validated in restore (Saucepan's import validator requires it, but older backup exports may not include it — see session 22b for the full correction; restore just ignores its presence or absence). `lorebooks` is never validated on collections (collections have `companions`, not `lorebooks` — a wrong field check in a previous implementation was the root cause of the "lorebooks: Invalid input: expected array" error). Restore merges platform fields only; preserves `world_id`, `lorebook_filename`/`collection_filename`, `selected_chapter_index`, `image_relpath`, and all other app-only data. Added bidirectional UUID sync between the sidebar "Profile Pic / Portrait 1 ID" field and the portrait slot named exactly `profile_pic`: typing in either writes to both `charData.image.id` and `portrait.image.id`. Sync is name-based (`p.name === 'profile_pic'`), not position-based. Portrait display shows each slot's own stored UUID with no override — `profile_pic` displays `p.image.id`, not `charData.image.id` (overriding the display with `charData.image.id` caused a visible bug where a different portrait that happened to be at index 0 would show the wrong UUID). This means if existing data has `charData.image.id` inconsistent with `profile_pic.image.id` (due to the old position-0 sync that contaminated index-0 portrait UUIDs in earlier sessions), the user sees the real stored values and can fix them via a site re-import (Update from JSON). Fixed `CollSettingsTab` causing a full-app crash: it referenced `openChar` as a free variable (not a prop), causing a `ReferenceError` the moment any collection was opened — `openChar` is defined in App scope, not in `CollSettingsTab`'s component scope. Fixed by threading `openChar` through `CollPage` → `CollSettingsTab` → `CollectionCharPicker`. Previously `CollectionCharPicker` in both `CollPage` and `CollSettingsTab` was hardcoded to `setSelectedChar={()=>{}}` (no-op), so clicking a character in a collection's member list did nothing. Now navigates via `openChar`. Also fixed a Babel crash (`function(){}` inside a JSX attribute causes the parser to fail for the entire file); replaced with a direct prop reference.

## Session 22

**Jun 23**

**Lorebook/collection backup-restore validation fix; portrait profile_pic sync (name-based); collection character navigation; data safety improvements; portrait import overhaul; release cycle fix.** Validation errors fixed: `validateLore` checks only `name`+`content`, never `selected_chapter_index`; `validateColl` checks only `name`, never `lorebooks`. Both `LoreItemRestoreCard` and `CollItemRestoreCard` use minimal correct validators. Portrait profile_pic sync is now name-based (`p.name === 'profile_pic'`), not position-based — sidebar ↔ profile_pic portrait are bidirectional on edit; display shows stored UUID, no overrides. Position-based sync (portraits[0] ↔ image.id) removed entirely after it contaminated portrait UUIDs. `CollPage` and `CollSettingsTab` now receive `openChar` as a prop (was referencing it as a free variable → ReferenceError crash). `CollectionCharPicker` now navigates to characters. `function(){}` in JSX attributes crashes Babel; replaced with arrow function. Data safety: `load-data` now auto-recovers from lastgood if data.json < 50% of lastgood size; `save-data` checks against lastgood size too (closes hole where data.json was already cleared before the write); new IPC `restore-lastgood` + `get-lastgood-info`; UI shows lastgood date/size with one-click restore button; amber banner if auto-recovery happened on startup. Portrait import (batch): replaced broken index-based forEach (caused all images to be assigned to wrong portrait slots) with two-pass name-based matching: Pass 1 exact normalized name match (`normName` collapses spaces/underscores/parens), Pass 2 pushes unmatched files as extras. `profile_pic` portrait auto-gets description "Profile picture" on import. `image.relPath` is set from `profile_pic` portrait relPath on import so character cards show images without manual Set Portrait. On startup, portrait link repair migration runs automatically: re-matches relPaths by normalized name, removes no-UUID spurious duplicates, fixes `image.relPath`. `profile_pic` description and `image.id` are also auto-filled via `useEffect` when a character is opened. Gallery portrait picker added to sidebar: grid icon next to Set Portrait shows portrait thumbnails to pick sidebar image from. `getNextCycleWorld` fix: when a world has no future scheduled chars, check `posted_dates` for recent posts (within 7 days); if recently posted, skip and continue to next world. Previously, a world that just posted would immediately show as "needs scheduling" since its scheduled date had passed.

## Session 22b

**Jun 23**

**`selected_chapter_index` correction — not app-only, required by Saucepan on import.** The spec previously stated `selected_chapter_index` is app-only and must be stripped from platform exports. This was wrong: the Baccarat lorebook exported from Saucepan includes `selected_chapter_index: 0`, and Saucepan's import validation requires it. It was removed from all three export paths in session 21/22; this caused Saucepan to reject lorebook imports with "selected_chapter_index: Invalid input: expected number, received undefined". Fixed: `selected_chapter_index: l.selected_chapter_index \|\|0` is now included in `exportLore`, `LoreItemRestoreCard.handleLoreBackup`, and the batch/world ZIP export path. The `validateLore` restore validator correctly does NOT require it (for backward compat with old exports), but the export always includes it. The export strip list in `exportChar` is unaffected — `selected_chapter_index` only exists on lorebooks, not characters.

## Session 22c

**Jun 23**

**`lorebooks` field correction — required by Saucepan on collection import.** Same pattern as `selected_chapter_index` for lorebooks: Saucepan's collection import validator requires a `lorebooks` field (array). Lorekeeper's collection data model uses `companions` for character IDs; `lorebooks` is a separate platform field (lorebooks directly attached to a collection, as opposed to lorebooks from companions). The export was silently omitting it, causing Saucepan to reject collection imports with "lorebooks: Invalid input: expected array, received undefined". Fixed: `lorebooks: c.lorebooks||[]` added to all three collection export paths — `exportColl`, `CollItemRestoreCard.handleCollBackup`, and the world ZIP export path. For collections that don't have a `lorebooks` field stored in Lorekeeper, this defaults to `[]`. **General lesson documented:** Saucepan's import validator requires fields that Lorekeeper's internal model doesn't always store. Both `selected_chapter_index` (lorebooks) and `lorebooks` (collections) must always be included in exports, defaulting to safe empty values. The export strip logic should default-include required platform fields rather than silently omitting them.

## Session 22d

**Jun 23**

**Sidebar polish and FOUC fix.** Sidebar icon alignment in collapsed state: `.sidebar.collapsed .nav-item` and `.sidebar.collapsed .world-item` now have `justify-content: center; padding: 8px 0` so all icons are centered in the 52px strip. Collapse/expand button placed side by side with logo in collapsed state (was stacking vertically). The `collapse-btn` CSS now has `display: flex; align-items: center; justify-content: center; line-height: 1` to control its own height. Dedicated `.sidebar.collapsed .sidebar-header` CSS rule: `padding: 0; justify-content: center; gap: 4px`. Sidebar header fixed height: `height: 56px; padding: 0 12px` on base `.sidebar-header` so expanded and collapsed states have identical header heights — previously `padding: 16px 12px 12px` in expanded vs `height: 52px` in collapsed created a visible 4px jump. "Navigate" and "Worlds" section labels are now always in DOM (not conditionally rendered) with `.sidebar.collapsed .nav-section { visibility: hidden }` — previously their removal caused nav items to shift vertically when toggling. FOUC fix: `body { opacity: 0 }` initially; `useEffect` adds `body.app-ready` class (triggering `opacity: 1; transition: opacity 0.15s ease`) after `dataLoaded` is true — prevents the flash of default browser styles during Babel transpilation. `<html>` tag gets `style="background:#0f0e13;color:#f2f0ff;"` so the native window background is correct before any CSS applies (Electron `backgroundColor: '#0f0e13'` was already set on BrowserWindow).

## Session 23

**Jun 24**

**Portrait multi-add; image display from top; view full image lightbox; export relPath fix; Babel 500KB fix; lorebook world ordering.** `import-images` IPC now accepts `{ defaultPath }` opts — file dialog opens directly in the character's `Companions\Name\` folder. Each selected image is copied to the companion folder via `copyImageToFolder` and stored as `relPath` (not base64 in JSON), keeping the data file lean. `object-position: top` added to all portrait/card image CSS rules (`.char-portrait img`, `.char-portrait-lg img`, `.gallery-item img`, portrait grid inline styles) so heads are no longer cropped. `LightboxModal` component added: `position: fixed` overlay, `ResolvedImg` (handles relPath via IPC like all other app images), Escape key close, × button. Rendered at App-component level (not inside CharDetailPage/WorldDetailPage) to avoid stacking-context clipping. `setLightboxSrc` threaded down as a prop to `CharDetailPage` (zoom button in portrait card control row) and `WorldDetailPage` (`onViewFull` prop on `GalleryItem`). `ImgFromPath` accepts `onClick` prop. `exportChar` now strips `relPath` from portrait objects (was only stripping `data`; `relPath` is app-local and must not reach Saucepan). **Babel 500KB fix:** file was 508KB, causing the "code generator has deoptimised the styling" error that silently broke click handlers app-wide; fixed by extracting 6 pure-data arrays (LITERARY_ARCHETYPES, NATIONALITIES, MBTI_TYPES, JUNGIAN_ARCHETYPES, ATTACHMENT_STYLES, GLOBAL_PLOT_ARCHETYPES — no JSX, no hooks) into a `<script type="text/javascript">` block before the Babel block; Babel script reduced 508 → 482KB. **Linked lorebooks world ordering:** character's own world now appears first in the lorebook picker, then other worlds alphabetically, "No World" last; world emoji shown in section headers. Pill labels unchanged (lorebook name · world name).

## Session 24

**Jun 24**

**Plot archetype fix; relationship map world-switch + position persistence; colorblind mode.** Plot archetype tool: `lastRoll` state tracks which roll button was last clicked; `primary` class applied only to that button instead of always highlighting Roll (any). Relationship map: (1) world-switch bug — `initialWorld` prop was ignored after mount; added `useEffect` to sync it to `worldId` so switching worlds in the sidebar now updates the map immediately. (2) position persistence — `posRef` mirrors positions state (avoids stale closure); `onSvgMouseUp` writes `data.map_positions[worldId]` with all current positions; init `useEffect` loads saved positions first, falling back to auto-grid only for new characters; `map_positions:{}` added to `initData()`. Colorblind mode: Settings → Appearance replaces ComingSoon placeholder with three-button picker (Off / Red-Green / Blue-Yellow); App-level `useEffect` adds/removes `html.cb-rg` or `html.cb-by` CSS class; Red-Green overrides `--red:#fb923c` and `--green:#60a5fa`; Blue-Yellow overrides `--amber:#f87171`, `--teal:#e879a9`, `--green:#60a5fa`; help page note updated.

## Session 25

**Jun 24**

**Import/Export page reorganisation; character tab reduction.** Import/Export page ("Batch Import") rebuilt into three side-by-side cards — **Backup** (export full ZIP + per-world dropdown+button, replacing individual per-world buttons that would overflow with many worlds), **Restore** (from backup ZIP with explicit note that full backup replaces all / world backup merges; from last-good auto-save), **Import** (single item JSON + batch scan + how-it-works). Duplicate "Backup everything" button removed (was identical to "Export full backup"). All action buttons now use standard `btn` style (no `primary` colouring). Backup/restore state inlined from old `BackupRestorePanel` component which is no longer rendered. Character detail page tab count reduced from 13 to 11: **Example Dialogue** tab removed — textarea moved into Formatting tab below Advanced Prompt. **Export** tab removed — `CharExportTab` (Update from JSON / Export JSON / Export Markdown) moved into Settings tab above Delete Character button.

## Session 26

**Jun 24**

**Image tools (Format Converter, Paste & Save, Crop); data array recovery; Babel size management.** Added three image tools to the right panel Tools section. Format Converter: load any image → select output format (JPEG/PNG/WebP) + quality slider → convert via canvas `toBlob()` → save via new `save-image` IPC (binary save with dialog). Paste & Save: paste from clipboard via `paste-image` IPC (`clipboard.readImage()` in main process) or drag-and-drop → preview with dimensions → set filename → save as PNG. Crop: interactive canvas crop with corner handles, aspect ratio presets (1:1/3:4/16:9/4:1/Free), rule-of-thirds grid; `applyCrop` loads a fresh clean `Image()` from stored `imgSrc` base64 to avoid drawing the overlay; all style objects inside `&&` conditionals pre-defined as variables (Babel deoptimisation fix). Added `save-image` IPC to main.js + `saveImage` to preload.js; added `clipboard` to electron imports + `paste-image` IPC. Data array recovery: extraction script bug caused 9 arrays (SAUCEPAN_TAGS 61KB, PLOT_DESCRIPTIONS, WESTERN_SIGNS, CHINESE_SIGNS, HOCKEY_POSITIONS, SWIM_EVENTS, MACROS, NAMES_MASC, NAMES_FEM) to be removed from Babel but silently fail to append to the plain JS block — recovered from test environment file. Fixed two comment+const merge bugs (HOCKEY_HANDEDNESS, SWIM_ROLES) left by extraction. Plain JS block now 110KB (15 arrays total); Babel block 425KB.

## Session 27

**Jun 24**

**Image Prompt Generator; map generator cancelled.** Added `ImagePromptTool` to right panel Tools section (Img Prompt pill). Receives `currentChar` prop threaded from App → RightPanel → ToolsPanel → tool. Shows current character name/description auto-populated; art style dropdown (10 options); mood/lighting dropdown (8 options); optional extra notes textarea. Calls `claude-sonnet-4-6` via Anthropic API; builds prompt as `parts.join(nl)` array to avoid multiline JS string literals (Babel restriction). Copy button with 2-second confirmation flash. Map generator removed from What's Next → Won't do (design too open-ended).

## Session 28

**Jun 24**

**CharDetailPage inline style cleanup.** All 49 Babel-risky inline styles (inside `&&`/ternary JSX) eliminated from CharDetailPage, LorebookEntryTab, and LoreItemRestoreCard. Added 57 CSS utility classes (`.cd-col12`, `.cd-portrait-card`, `.cd-lorebook-row.linked`, `.cd-flag-label`, `.cd-restore-drop`, etc.) to the style block. Added `CS` pre-defined style object (32 entries) before CharDetailPage for complex one-off styles. Tab bar, portrait grid, lorebook linked state, flags checkboxes, scenario drag handles, settings/schedule tab wrappers, banner preview, gallery picker — all now use CSS classes. LorebookEntryTab and LoreItemRestoreCard cleaned to use `CS.*` references and new classes. 117 remaining inline styles in component are in always-rendered JSX (no Babel risk). Babel: 430KB.

## Session 29

**Jun 26**

**Import from backup (merge); delete confirmations; CS object restore; bug fixes.** Built `planMerge` + `applyMerge` + `MergePreviewModal` — the full "Import & merge from backup" flow on the Import/Export page. Preview modal shows adds/updates/conflicts before committing; per-item Keep Local / Take Backup for conflicts; workspace fields merged silently. Removed destructive "Restore from backup zip" — merge is now the primary restore path; lastgood restore remains for emergencies. Fixed `bt.getTime is not a function` in `planMerge` (`parseTimestamp` returns a number, not a Date). Fixed `world is not defined` in `main.js` `exportBackup` — `const world` was block-scoped to first `if(worldId)` block but referenced in second; hoisted to module-level `let`. Delete world confirmation modal added — warning covers all cascading deletes (characters, lorebooks, collections, lorebook_templates, gallery); `deleteWorld` helper defined in App scope and passed as prop to Modal component (direct inline callback in JSX caused Babel syntax error). CS style object was missing from the file (lost during data array recovery session) — restored before CharDetailPage. Delete lorebook and delete collection converted from `window.confirm` to app modal — `deleteLore` and `deleteColl` helpers added to App; `setModal` threaded through LorePage → LoreSettingsTab and CollPage → CollSettingsTab. Test environment icon generated (lime green book with T badge) as SVG + PNG 512/256 + ICO. Babel: 444KB.

## Session 30

**Jun 26**

**World order drag-to-reorder; help page update; export filename standardisation; bug fixes.** Removed right-click context menu (Pin to top) from sidebar worlds. Added `world_order: []` to initData; `sortedWorlds(data)` module-level helper replaces all 12 pinned sorts throughout app. Migration effect on first load: builds `world_order` from pinned-first → alpha. Sidebar world drag-to-reorder implemented with `setPointerCapture` on grip icon — multiple approaches tried (HTML5 DnD does not work in sidebar container); final approach: `onPointerDown`/`onPointerMove`/`onPointerUp` with `elementFromPoint` + `data-sw-idx` attributes. Bug: refs and migration effect were placed inside `CharDetailPage` instead of `App` (wrong anchor — `scenarioDragIdx` lives in CharDetailPage); fixed by moving to App. Bug: `const sortedWorlds=sortedWorlds(data)` self-reference in BatchImportPage from general replacement; fixed to `swWorlds`. Help page updated: 11-tab character section, image tools section added, Import/Export section updated for 3-card layout and merge flow, Backup & Restore → Data Safety, GitHub backup section removed, drag-to-reorder tip in Worlds section. Export filename standardisation: all exports now follow `{name}-{type}.{ext}` — character.json/.md, lorebook.json/.md, collection.json/.md, persona.md. Removed -companion, -sheet, -backup suffixes. Babel: 446KB.

## Session 31

**Jul 30**

**Multi-provider AI; Windows installer; dashboard rework queue; the 190 MB data file; voice catalogue.** Multi-provider AI via shared `callAI()` (Anthropic/OpenAI/Google/OpenRouter), per-provider keys in Settings, "Claude" tab renamed **Assistant**; fixed Image Prompt Generator never sending its API key. NSIS installer via `electron-builder`, `DATA_DIR` next to the exe using `process.execPath` (**not** `app.getPath('exe')` — kills the process pre-ready), all 8 folders created on first run; documented Ine's silent Electron-download failure and its manual workaround. **Performance:** diagnosed typing lag as a ~190 MB data file being `structuredClone`d on every keystroke; root cause was portraits stored as base64 from two bugs — `handlePortrait` never calling `copyImageToFolder`, and the Add-portraits handler passing an object where preload takes positional args. Extended Audit base64 to characters/portraits/banners, migration now **links** existing folder files rather than writing duplicates, with a per-item dropdown to choose the file or write a new one (auto-guessing from unclaimed files was rejected — portrait numbering has gaps). Batched migration into one `update()`. **Dashboard:** "Drafts in progress" → **In progress** (now includes `ready`, real status badges, show-all toggle); new **Rework** queue of posted characters with a 7-point depth checklist, cleared by exporting (`reworked_at`). **Release cycle:** after several failed date-window and head-tracking approaches, settled on matching characters to cycle slots by **world name** (`worldIdToName` + `cycleNames.indexOf`) to bypass systemic world-ID mismatches; added Skip button (`cycle_skipped`). **Collections:** local-only `is_community` flag + collection image UUID field; companions in a community collection now inherit its banner automatically via `resolveBannerId()` at export time. Banner UUID input added (the banner had never been exportable — nothing ever set `.id`). **Back navigation:** `navStack` replaces inferring from `selectedWorld`, so Back returns where you actually came from. **Naming:** auto-save and export both use `companion.json` (Saucepan's name). **Export hygiene:** all four character export paths now strip an identical 12-field list; `reworked_at`, `voice_catalog_id`, `posted_dates`, `site_last_synced_at` and `lorebook_entry_*` had been leaking from two of them. Added `SAUCEPAN_VOICES` (33 voices, plain-JS block) + voice picker, wired into the rework checklist. Bug fixes: `sortedWorlds` self-reference in BatchImportPage, `dataLoaded`/refs in the wrong component scope, `updateLoreFromJSON` parameter shadowed by an inner `const existing`, TagSelector needing 3–4 clicks (fixed with `onMouseDown`+`preventDefault`), collection image cache returning the deleted image, temperature field clamping. **Local LLM support:** added LM Studio as a fifth provider (OpenAI-compatible, no auth) with a Test connection button; discovered the CSP exists in *two* places — `main.js` header and an `index.html` `<meta>` tag — and both must allow `http://localhost` or the fetch is blocked with the old policy quoted. Measured the Assistant prompt at 27,327 tokens against an 8192 local window and built a three-tier context scope selector with **per-chapter** lorebook inclusion (lorebook-level was tried first and was useless — one lorebook is 10–14k on its own), live token estimates per chapter and in total, and injection of the world's template as a HOUSE FORMAT block so output comes back pre-shaped. Babel: 484 KB.

## Session 32

**Jul 31**

**Base64 migration actually completed (134 MB -> 7 MB); audit blind spot; shrink-guard escape hatch; banner scheduling fix; shutdown flush.** The session-31 migration had never run to completion, and the audit was reporting the data file as clean when it was not. Two separate causes. **(1) Audit blind spot:** `checkItem` returned early on anything holding a relpath, so an item with a working local file *and* a stale base64 blob still in the JSON was bucketed `relpath_ok`. 49 of 50 blobs were invisible to the tool meant to find them. Added a fourth `leftover_data` bucket plus a one-click clear (no file write needed, only nulling the stale field). **(2) Shrink guard:** clearing those blobs is a ~95% shrink, so Layer 2 refused the write and dropped it in `SUSPICIOUS.json` while the real file stayed bloated — the UI showed it applied and it was gone on restart. Added `saveDataAllowShrink`, which snapshots to `lorekeeper-data.preshrink-{ISO}.json` and **resets `lastgood`**; without that reset the next ordinary autosave would itself be refused against a stale 134 MB baseline. Also fixed the picker gap: only companions ever had their folder scanned, so lorebooks/collections/worlds/personas always fell through to "write a new file" even with a matching image sitting in the folder — added `listFolderImages` IPC. Migrate button now states what it will actually do (`Link 1 image to existing file` vs `Write N images out from base64`) instead of always saying "Migrate". **Dashboard banner:** was matching the scheduled day exactly, so missing that one day left a companion at `ready` forever; now fires for any `ready` char scheduled on or before today, with no overdue/warning treatment — a passed date is normal, since scheduling happens on the site and posts run regardless of whether Lorekeeper was open. Mark-posted now stamps the **scheduled** date into `posted_dates` rather than the click date, which also fed cycle head detection. **Shutdown flush (Layer 5):** no `before-quit` handler or `beforeunload` flush existed anywhere; closing the window killed the debounced save timer and any in-flight write. Main now intercepts `close`, waits for a renderer flush handshake and for `saveInFlight`, with an 8s timeout. Found while investigating a companion stuck at `ready`; **not** established as the cause of that (the record had no `posted_dates` key at all, and under the old banner logic there was no banner to click that day) — logged as an independent defect. **Process note:** two rounds of changes this session were made on assumptions that were not checked with Ine first (banner wording, and a timing story invented to link the flush bug to the stuck companion). Confirm intent before changing behaviour, and do not build causal narratives past the evidence. **Post-cleanup image regression (same session).** Clearing the leftover base64 blanked world and collection images app-wide — display only, no data lost. Nine sites were reading base64 fields with no `*_relpath` fallback, plus two rendering banners via CSS `url()`, which cannot resolve a relpath at all. All routed through `ImgFromPath`; Site Checklist warnings and thumbnails fixed too. See Image System for the full list and the lesson. **Measurement note:** Windows PowerShell 5.1 `Get-Content -Raw` decodes as CP1252, inflating the Babel byte count by ~3 KB on this file (1,978 non-ASCII bytes from Japanese world names, arrows, em-dashes). Always pass `-Encoding UTF8`, or the ceiling looks closer than it is. Babel: 493.5 KB of ~500 at the point the feature work stopped; then reduced to **439.3 KB** by moving 77 non-JSX/non-hook declarations (34.1 KB) to the plain JS block and deleting 20.1 KB of never-rendered components (`LoreboookEditor`, `CollEditPanel`, `BackupRestorePanel`, `SchedulePage` — two of which held free `setModal` references that would have thrown if ever mounted). Name-set diff before/after confirms only those four were removed. See Babel Block Budget.

## Session 33

**Aug 13**

**Portrait revert bug, spell check, Ctrl+F, Img UUID tool, LM Studio model switching, image-prompt fixes.** **Portrait revert (took three attempts — read this before touching the load migration).** Setting a character's main portrait reverted on every app restart, for some characters and not others. The load-time migration recomputed `char.image.relPath` from a portrait named `profile_pic`, or failing that the *first* portrait, and overwrote whenever it differed. First fix narrowed it to "only when the current path is not among the portraits" — still wrong, because **the main image does not have to be a portrait at all**: Set Portrait imports a standalone file, so `image.relPath` outside the gallery is a normal state. Chris Mori proved it: `image.relPath` was `chris1.png` with a single portrait named `chris2`, so the narrowed condition still fired and still fell back. The fallback is now gone entirely — the migration only follows renames (path matches a portrait's file under name normalisation), and otherwise leaves the value alone. A genuinely missing main image now shows blank rather than being silently replaced, which is the right trade. **Diagnosis note:** the decisive evidence was dumping the character's `image` and `portraits` from the data file *while the app was closed*, which separated "save path is wrong" from "load path is wrong". Do that first next time instead of reasoning about which branch might fire. **profile_pic UUID is one-way.** A portrait named exactly `profile_pic` mirrors `char.image.id`; the profile pic field is the source, the slot follows. The reverse write (editing the slot's UUID pushed back up to the profile pic) was removed, and a load-time sync makes existing data converge. **Spell check** — Electron flags misspellings by default but ships no context menu, so right-clicking a red-underlined word did nothing. Added a `context-menu` handler with `dictionarySuggestions`, `replaceMisspelling`, add-to-dictionary, and the usual edit actions. **Ctrl+F** — a `FindBar` component taking a `[{tab,label,text}]` field list, wired into characters (description, card, formatting, each intro), lorebooks (short description, each chapter) and collections (definition, lorebook display). Custom rather than Electron's `findInPage`, which cannot see inside textarea values — where all this content lives. **Img UUID tool** — extracts the UUID from any of Saucepan's three image copy formats, deduplicated. **Also:** the `Quick find… (Ctrl+K)` placeholder advertised a shortcut that was never bound; label removed. Import/Export full-backup footgun, export parity, Help audit, and `CHAR_CHECKS` unification all landed this session too — documented in their own sections above. Babel: 439.3 -> 458.4 KB (~42 KB headroom).

## Session 34

**Aug 19**

**Saucepan tag database audit and migration.** Ine's tag reference had drifted to 540 entries against the site's current 658. Source was a 51-page PDF export (`All Tags`) rather than a screenshot — the screenshot originally supplied was 455px wide for an 8000px page and genuinely unreadable at any zoom, and was correctly declined rather than transcribed by guesswork; the PDF has real embedded text. **Parsing was not trivial.** A first pass using plain sequential text extraction corrupted 22 entries — one tag's name/description bleeding into the next — because the PDF's text run order doesn't always follow visual order when a description is short enough to share a line with the relative-time label. Switched to `pdfplumber`'s `layout=True` mode, which preserves column position as whitespace, and parsed by treating only name+date lines and category headers as hard boundaries, stripping the relative-time phrase out of content wherever it lands rather than trusting it as a line-terminator. Verified via three independent signals: per-category counts against the page's own declared totals (exact 658/658 across all 15 categories), a scan for emoji leaking into a description (only ever appears at the start of a real name), and duplicate-name detection. **Result:** 297 unchanged, 204 same-id with description/category updates, 35 genuine renames, 118 new tags, 0 removed (three that looked deleted were renames with heavily reworded descriptions: `scenario`→`premise`, `regency_era`→`regency`, `plus_sized_bot`→`plus_sized`). One entry, `mythological`, has no match anywhere in the new 658 and was deliberately left in `SAUCEPAN_TAGS` unchanged rather than deleted on a guess — flagged for Ine to check directly on the site. **Two automated fuzzy-matches were caught and corrected by hand before writing anything:** `mythological`→`perfectionist` was pure word-overlap coincidence (myths/folklore vs. a personality trait) and `feral`→`sentient_fictional_creature` picked the wrong candidate — the real match, `sentient_animal`, scored lower only because the matching was greedy nearest-neighbour per source tag rather than a true one-to-one assignment. A full manual read of all candidate pairings, not just the two that got fixed, is what caught these; the lesson is that automated similarity scoring on data destined for a live migration needs a human pass on every pairing, not just the low-confidence ones. **Also caught:** three POV tags (`first_person_pov` etc.) generated garbled ids (`1️⃣_first_person_pov`) because the icon-stripping logic treated a digit inside a keycap emoji sequence (U+0031 U+FE0F U+20E3) as real content — `isalnum()` is true for that digit. Fixed by stripping until the first ASCII letter instead of the first alphanumeric character; all three turned out to be reworded-description-only, not real renames, once fixed. **Migration:** `TAG_RENAME_MAP` (35 entries) plus `migrateTagArray()` in the plain JS block, called once per load against `characters[].tags`, `worlds[].tags`, `lorebooks[].tags`, and `collections[].tags` — idempotent, so it's a no-op scan after the first run. **`CW_TAGS` is no longer hand-maintained** — verified byte-for-byte identical to "every tag whose category is Content Warnings" before being replaced with a live derivation from `SAUCEPAN_TAGS`, so it can't drift again and automatically picked up the two new CW tags (Medical Trauma, Scat). `IMG_SKIP_TAGS`'s one stale reference (`scenario`) updated to `premise`. Full before/after detail for every tag is in `tag_audit.md`, delivered as a standalone reference file rather than pasted into the spec, since the spec tracks architecture and this is data. All growth landed in the plain JS block (SAUCEPAN_TAGS is pure data, no JSX/hooks) — Babel unchanged at 469.8 KB.

## Session 35

**Aug 31**

**Git backup sync; disk failure recovery; test environment retired.** Session opened with an `I:` drive failure. Notes, templates, ComfyUI workflows and LM Studio presets were all on it; the drive recovered after a reseat, but the gap it exposed was real and none of Layers 1–5 addressed it, since every one of them writes to the same disk as the data it protects. **Audit of what actually has an independent backup found two things worth recording.** `Worlds\` and `Personas\` are created at startup by `main.js` line 16 but **nothing ever wrote to them automatically**. `Worlds\` is genuinely empty. `Personas\` held five `.md` files, but those were manual "Export MD" saves from June — formatted documents that cannot be reimported, and three months stale. Fixed later in the session with `savePersonaFile` (see Auto-Save to Disk). And `companion.json` is a *Saucepan export*, not a local backup: `saveCompanionJson` strips `world_id`, `status`, `schedule_dates`, `posted_dates`, `collections`, `linked_lorebooks`, `companion_folder`, `site_last_synced_at`, `export_filename`, `lorebook_entry_text`, `lorebook_entry_title`, `voice_catalog_id`, `reworked_at` and portrait `relPath` before writing. So the session-16 recovery restored character *content* but not which world each belonged to, which collections they were in, or their schedule state — that had to be rebuilt by hand. The whole organisational layer (worlds, personas, gallery, schedule, `schedule_notes`, `release_cycle`, `cycle_head_world_id`, `cycle_skipped`, `lorebook_templates`, `map_positions`, `world_order`, `relationships`, `settings`) still lives only in `lorekeeper-data.json`. **Built Git Backup Sync** — private `lorekeeper-data` repo, robocopy mirror into `I:\LorekeeperBackup`, commit and push. Images excluded so the whole corpus is ~16 MB packed and can be pushed after every session, unlike the full ZIP which is gigabytes and therefore only run occasionally. Runs automatically on app close (hooked into the Layer 5 flush handshake, spawned detached so `git push` can't delay quitting) plus a Sync now button. Added `writePrettyData()` emitting a key-sorted pretty copy, because git can't diff `saveData`'s single-line output — one note edit went from a fresh 16 MB blob to a two-line diff. Extended to ComfyUI (`user\default` + `__manager\snapshots`, which is the node reinstall manifest) and LM Studio (`config-presets` only). **`credentials\` excluded in both the script and `.gitignore`** — git history is permanent, so a key committed once is recoverable forever. Model and image exclusion is layered — path scope, extension filter, `/MAX:5242880` size cap, `.gitignore` — because a wrong path here fails silently by mirroring tens of GB rather than erroring. First run leaked one `.avif`: the script's extension list didn't match `IMAGE_EXTS` in `main.js`, which includes it. Fixed and extended with `tif`/`tiff`/`mov`. Two setup traps worth remembering: the source repo's `.gitignore` excludes exactly the folders this repo exists to hold (copying it over yields a repo that syncs nothing), and `I:\Lorekeeper` is already the source working tree so the backup repo must live elsewhere. **Test environment at `I:\Test` deleted** — build considered stable. Untested builds now hit live data, mitigated by syncing before installing a new build. Babel: 471.8 -> 475.3 KB (~25 KB headroom — tighter than the 439 KB of session 32, worth reclaiming before the next feature).

## Session 35b

**Sep 2**

**Portrait site flags; sync pull guard; HelpPage Babel reclaim; world tags and custom character tags removed.** Continuation of session 35. **Portrait flags (`very_sus` / `gallery_only` / `caption`)** — found by diffing Lorekeeper's `companion.json` against Saucepan's export for the same character: the Extra Spicy flag existed in both and disagreed. Locally-added portraits were hardcoded `very_sus:false` with no UI, so exporting un-blurred an image that was spicy on the site. Added chips on the Portraits tab and badges on the Gallery tab. See Portrait Fields. **Export leak found while checking whether `temperature_offset_percentage` exports (it does, in all paths):** `CharDetailPage.updChar` carried its own inline copy of `saveCompanionJson`'s logic that stripped only `data`, leaking local `relPath` into the export-shaped file, and read `companion_profile_banner_image` directly instead of calling `resolveBannerId`, so inherited world banners were written as `undefined`. Both fixed to match the shared function. **Lesson: duplicated export logic drifts.** The inline copy had silently fallen behind the canonical one; a first pass wrongly dismissed the `relPath` leak as a stale file because only the shared function was checked. **Sync pull guard** built — see What's Next A, including the `EnableDelayedExpansion` trap. **Babel reclaim 478.2 -> 456.4 KB** via the HelpPage restructure; an automated scan first confirmed zero movable declarations and zero unreferenced components remained, so restructuring was the only lever left. See Babel Block Budget. **World tags removed** (unused field) from the editor, world card previews and the AI context builder; description kept. **Custom character tags removed** — gated inside `addCustom` rather than at the call site so the Enter key cannot bypass it. Rationale: Saucepan silently drops tags it does not recognise, so a typo'd custom tag looked applied in Lorekeeper and vanished on the site. **Character completeness confirmed as-is** — `advanced_prompt` and `voice_catalog_id` stay required; the required/recommended split is explicitly not wanted.

## Session 35c

**Sep 2**

**Two full audits (app, then spec), and the export-drift bug class closed by hand.** Ran a read-only audit of the code, then of the spec against the code. The app audit found the character export shape reconstructed in **four** places, lorebook in **two**, collection in **two**, each with a hand-maintained strip list, all drifted. Cross-checking the strip lists **as sets** rather than reading them found three more copies the audit itself missed — a fifth lorebook copy in `handleLoreBackup`, and `export_filename` left unstripped in `saveCompanionJson` and `updChar`. **Fixed:** `setCol` never renamed `definition`->`description` (the exact bug `exportColl`'s comment documents having fixed in session 18) so every auto-saved collection file had been shipping without its description text; `exportChar` and the ZIP character loop leaked portrait `relPath` — the two paths that actually reach Saucepan were the two still broken two sessions after the fix was written; `updLore` and `handleLoreBackup` were five fields behind `exportLore` and omitted the derived `collaboration_type` and `selected_chapter_index` entirely; `export_filename` added to all three ZIP strip lists. Also fixed the character banner preview gating visibility on `.data` alone, which hid a valid banner once the base64 migration cleared it. All strip lists now collapse to one field set per type (character 13, lorebook 8, collection 8). **Spec audit findings corrected:** tag count 540->659; the hardcoded 21-item CW tag list replaced with a note that it is derived live and currently 31 (it had drifted twice); character strip list 11/12->13 fields in all four places it appears; `initData` sample regenerated from real code (`relationships` is deliberately absent and reached through a defensive fallback; `schedule[]` and `map_positions{}` were missing); world `tags[]`/`fandom_tags[]` marked vestigial; Settings page's stale single-provider "Claude API" bullet replaced with a pointer to the AI Integration section; Tools table 14->18 rows; IPC table gained `saveImage`, `pasteImage`, `getLastgoodInfo`, `restoreLastgood`; `icon.svg`, installer version and plain-block size corrected. **Method note worth keeping:** the audit was told to produce a report and make no changes. That was the right call — it surfaced far more than could have been safely auto-fixed, and the set-comparison cross-check that caught the extra three copies only happened because a human read the report first. `.gitignore` block regenerated from the real file and `assets/` documented as deliberately tracked (icons are needed for the installer build). **Still open at the time:** consolidation of the export builders — done in 35d, which found a fourth collection copy that this session's set-comparison had missed.

## Session 35d

**Sep 2**

**Export shapes consolidated into three shared builders.** `buildCompanionExport`, `buildLoreExport`, `buildCollExport` in the plain-JS block; 12 call sites converted, zero inline strip lists left in the Babel block. Consolidation immediately found a fourth collection copy (`handleCollBackup`) that both the code audit and the set-comparison cross-check had missed — its strip list was shorter and differently ordered, so it matched no grep pattern, and it destructured without `definition`, meaning every collection backup file shipped **both** `definition` and `description`. See Export Shape Builders for the full history and the three-step account of how copies were found. Babel 457.4 -> 451.9 KB as a side effect, since the builders live outside the compiled block (~48 KB headroom). **Not yet verified against real export output** — compile-clean and runs without crashing, but no export was available to test against; the outstanding checks are listed in that section. Remaining known duplication: `ResolvedImg` and `ImgFromPath` are near-identical image components and are the next consolidation candidate.

## Session 35e

**Sep 2**

**`ResolvedImg` merged into `ImgFromPath`.** The two were near-identical — same state, same effect, same `data:`-or-path branch, same placeholder — differing only in that one supported `onDims` and the other `onClick`. Flagged by the session-35c app audit as the remaining duplication of the same kind that let the export strip lists drift across four sessions, so it was merged before it could diverge rather than after. `ImgFromPath` now takes both props; all 28 call sites use it; `ResolvedImg` deleted. Babel unchanged at 451.9 KB (the merged component is slightly larger, the deleted one slightly more so). **Also corrected the "Standalone / Public Version" heading**, which read as though no packaged build existed — the NSIS installer has worked since session 27. Renamed to "Shareable / Public Version" and the distinction stated explicitly: mechanically distributable, not yet safely so, because full restore is still a total replace.

## Session 35f

**Sep 2**

**Release cycle Skip fixed — two bugs, one compounding the other.** Tamsin (Events) was posted and Next up jumped to Moncton Stars instead of Swim Team. Diagnosed from `cycle_skipped` in the backup repo's pretty JSON, which held three permanently-skipped worlds — an unplanned but useful application of the session-35 backup system. **Bug 1:** `cycle_skipped` was written by the Skip button and cleared nowhere; the read site's comment said "skipped this cycle" but no cycle-completion reset existed, so every Skip was permanent and invisible. Skip is one-shot by design — removing a world permanently is what the x button is for. **Bug 2, the compounding one:** `advanceCycleHeadInDraft` computed the next due world as `headIdx + 1` with no regard for skips, so after skipping a world, posting the world *after* it did not match and the head never advanced at all. The skip broke the mechanism meant to move past it, which is why this accumulated across three worlds instead of self-correcting. **Fix:** the walk now steps over skipped worlds to find what is genuinely due, and spends each skip it passes at that moment (plus the posted world's own skip, if it had one). Out-of-order posts are still ignored. **Verified by simulation across seven scenarios** rather than by reading — which caught a case that would otherwise have shipped: posting a world you had previously skipped left its own skip in place, so Next up would keep stepping over it. UI now shows skipped worlds struck through with an amber chip to un-skip, plus a Clear all. **In progress panel sorted** — it had no sort at all, so order was underlying array order (creation/import) and the collapsed top-5 showed the five oldest rather than the five most actionable. Now drafts first by fewest missing fields, ready ones last, ties by name; reuses `progressMissing` so the sort can never disagree with the gap chips it renders. **Known and unfixed:** the cycle head is tracked twice — `cycle_head_world_id` advances on posting and is recalculated on load with a 45-day cutoff, while `getNextCycleWorld` derives its own head from posted dates with no cutoff and never reads that field. They can disagree. Not the cause of this bug, but the same shape of latent problem; worth unifying.

## Session 35g

**Sep 15**

**Assistant house rules; token estimator; Roll tool; backup portability recorded as a blocker.** **House rules** — the Assistant's base instruction was two sentences, so local models were violating standing rules nobody had told them. A real Mistral Nemo 12B rework of Yuri Yamato narrated `{{user}}` repeatedly, dropped the example-dialogue rewrite it was asked for, appended "please use the provided character sheet", and replaced specific prose ("makes a room with forty people in it feel like a booth with two") with generic register ("reigns as the number one host", "beneath his polished exterior lies"). Seven rules now ship with every request, phrased as concrete prohibitions with named banned phrases — small models follow "do not write *reigns as*" far better than "avoid purple prose". Plus a user-editable extra-instructions box appended after them. **Token estimator** — `estimateTokens` in the plain-JS block, calibrated against a real BPE tokenizer (gpt-tokenizer, used here for calibration only, not shipped: BPE merge ranks are ~1 MB and this is a single-file app). **chars/4 is unusable for cards**: measured at 2600 tokens of dense card markdown it reads 1953, a 25% UNDERcount, so a card at its cap looks like it has 650 tokens spare; on plain prose it overcounts by 23%. The shipped form models what BPE does — short words cost one token, long words split per 4 chars, punctuation runs collapse — and holds within 3.8% across dense-markdown, prose and mixed at card length, erring consistently HIGH, the safe direction for a cap. Verified by extracting the function back out of `index.html` and re-running it against the tokenizer. Wired to a meter on the Character Card field (2600 green / 2900 amber / red) and to the Assistant's context readout, which also gained a configurable context-window setting replacing a hardcoded 7000 threshold that assumed 8k forever. **Roll tool** — random pick from a comma or newline separated list, with recent-picks history because on a short list the same result twice reads as the button not working. **Backup sync portability recorded as an unresolved blocker** — see Git Backup Sync > Portability. A configurable-path version was built and then **deliberately reverted**: making the path configurable without first deciding whether the backend is pluggable (git vs Drive vs rclone vs nothing) would half-solve it and leave an awkward shape to build on. Also corrected an earlier wrong claim that `lorekeeper-sync.bat` lived outside both repos — it is tracked in the data repo, though not in the source repo beside the code that calls it, which is its own drift risk.

## Session 35h–k

**Sep 29 – Oct 1**
*Several sessions, recorded together.*


**Timeline tab; find-and-replace; text highlighting; banner focus; Saucepan crop fields recovered; 45 tags added; crop-tool and posting fixes.** **Timeline** — per-world tab with parallel strands so two couples' histories can be read side by side. `when` (free text, displayed) is deliberately separate from `sort` (optional, orders); one field cannot serve real dates, season/game labels and invented chronologies at once. Events link to characters and lorebook chapters and copy out as markdown for a chapter. **Find-and-replace** on all three Ctrl+F bars. Field descriptors gained a `write` instruction so one implementation serves character, lorebook and collection; scenario text keys are resolved per scenario (`message`/`text`/`content`/`body`/plain string) because writing to the wrong key silently creates a duplicate field. No undo — the bar says so. **Custom character tags removed** and gated inside `addCustom` so Enter cannot bypass it. **Highlighting** — see Text Highlighting. **Banner focus and Saucepan crop** — see Image Cropping. The crop discovery began as "Saucepan doesn't store it, I suspect it does it online"; the test exports showed nine crop fields that Lorekeeper was silently discarding on every import. **45 new tags** (659 → 704) added with **real IDs taken from test exports, not derived from display names** — the IDs confirmed why guessing would have failed: `events_gatherings` drops the ampersand, `step_child` converts the hyphen, `ftm`/`mtf`/`cyoa` lowercase acronyms. A wrong ID passes Lorekeeper's own check and is then silently dropped by the site. **Crop tool** gained zoom-out, Fit, and blur/solid/transparent fill; the first version scaled the stage uniformly and was caught by simulation exporting 4:1 banners at 3.33:1. **Posting consolidated** — three routes marked a character posted, each doing a different subset; the incomplete-fields modal skipped the posted date and cycle advance entirely. Now one function, and private becomes public while unlisted is left alone. **Release-cycle head unified** onto `cycle_head_world_id` after an out-of-order post made Next up appear to restart; three different definitions of the head existed and only the incremental one was right. **World edit fields** fixed: `selectedWorld` was a stale snapshot, so every keystroke reset the caret; now derived live, and text fields buffer locally because `update` deep-clones the whole data file per keystroke. **In progress panel** split into Drafts and Ready. **`ImageMigrationPanel` trimmed** to Rescan only (17.6 → 3.4 KB), keeping the one function that repairs missing `image_relpath` and dropping the completed base64 migration machinery. Babel 456.4 → 485.9 KB; see Babel Block Budget, reclaim needed.

## Session 35l–m

**Oct 2–5**
*Several sessions, recorded together.*


**Timeline strand input, portrait-picker path, collection ordering.** `window.prompt` was used for Add/Rename strand and is silently ignored in Electron, so the button did nothing — replaced with an inline input. **The portrait picker was building a path through the data file**: `getDataPath` returns `lorekeeper-data.json`, and `Companions\<folder>` was being appended to it, so the path never existed, no `defaultPath` reached the dialog, and it opened wherever Windows last was. Added `get-data-dir` / `getDataDir`. **Three speculative patches were made against a Windows folder-memory quirk that was not occurring** before logging the resolved path revealed the real cause in one round — see Electron Gotchas. `dontAddToRecent` was kept as independently useful; the placeholder-filename workaround was removed as built on a wrong diagnosis. **Collection picker** now puts the character's own world first, then sidebar order; it previously walked `data.worlds` unsorted so the newest world always sank to the bottom.

## Session 35n

**Oct 5**

**Babel ceiling solved by splitting the block; collection export unblocked; MdField buffering; crop canvas scaling.** The compiler began emitting the 500 KB deoptimisation note at 490 KB — the point at which click handlers silently stop working. An automated scan found **zero** movable declarations and zero dead components, so trimming was exhausted. **Splitting the single Babel block into two solved it outright**: Babel transforms each script separately, so two blocks of ~250 KB and ~241 KB are both far under. See Babel Block Budget. **`lorebook_display` was invalid on every collection Lorekeeper created** — new collections were written with `false` (a boolean) and imports defaulted to `''`, while Saucepan expects `companion_lorebooks|custom_lorebooks|none`, so every collection export was rejected with "Invalid option". Coerced on export so existing records are repaired on the way out. **MdField now buffers typing**, committing on a pause instead of deep-cloning the whole ~30 MB data file per keystroke; the card and full-description fields had become close to unusable. **Crop canvas** had `width:100%` with no height, so horizontal and vertical display scales diverged — worst when zoomed out, which is exactly when the handles stopped responding. **Highlight stripping confirmed against three real exports**, including one of a character whose card had a highlighted line: no markers in any of them. Markers seen after a round trip are the local copy, since Saucepan assigns a new id on upload and re-importing adds a duplicate rather than replacing.

## Session 35o

**Oct 8**

**Token estimator recalibrated against Saucepan's own numbers.** Ine supplied six companion exports alongside screenshots of the site's Tokens and Temperature panel, giving twelve real text-to-token pairs (`card` and `example_dialogue` for Dylan, Naka, Nagakura, Sebastien, Rob, Don Pedro). The estimator — previously accurate to `gpt-tokenizer`/cl100k — undercounted the site on **all twelve**, by 4.5% to 6.7%. The cause is that Saucepan reports a blend across the four models it serves, not cl100k, and that blend sits above cl100k. Fixed with a single constant, `SAUCEPAN_CAL = 1.072`, set at the top of the measured ratio range rather than the mean so the meter keeps erring HIGH: never under, at most 2.5% over, mean absolute error 0.98%. **Three- and seven-parameter refits were built and rejected** — both beat one constant in-sample and both lost under leave-one-out cross-validation (2.36% and 2.16% worst against 1.74%), and the seven-parameter fit produced a negative newline weight, which is nonsense and proved it was fitting noise. Twelve data points support one parameter. Verified by extracting the function back out of the shipped `index.html` and re-running it, not by re-typing it. Side effect worth knowing: every card now reads ~6% higher, so Nagakura newly crosses the 2600 line at 2743; the caps are unchanged, they just finally measure what the site measures. `estimateTokens` is in the plain-JS block, so the Babel budget is untouched (250.9 KB / 241.8 KB).

## Session 36

**Oct 8**

**Stage 3: cloud backup, and the portability blocker closed.** Backup paths move from hardcoded `I:\` constants to **Settings → Backup** (four fields), resolved by `resolveSyncPaths()` with a three-step fallback: module cache, then the data file's settings, then the legacy constants *only if that install is actually present on this machine*. A fresh install resolves `null` and does nothing — including **not** writing the ~21 MB pretty-printed data copy on every close, which a packaged build previously did forever for nothing. The scheduled run cannot read Settings, so `main.js` generates **`sync-paths.cmd`** (at startup, on any Settings change, and before every Sync now) which the `.bat` calls; `LK_*` env vars on the spawn override it so Sync now is never stale. That file is UTF-8 with no BOM and opens with `chcp 65001` — Ine's Drive contains a folder named `Inés`, and written any other way `é` is read in the OEM codepage, the path silently becomes wrong, and the backup goes nowhere while reporting success. **Cloud destination** is a plain folder a Drive/OneDrive/Dropbox client already watches, so there are **no credentials anywhere** — the original Stage 3 ask was OAuth fields for four providers, and none are needed; a token in the data file would have been pushed to the backup repo and lived in git history permanently. Drive's `G:` is a virtual mount that does not exist until Drive FS starts and a logon run can beat it, so a mount guard tests the drive **root** and reports failure rather than creating a local folder nothing uploads. `.git` is excluded from the folder mirror (syncing live pack files corrupts repos); history travels as a weekly `git bundle --all`, written after the mirror since `/MIR` would delete it. **Two bugs found while reading the shipped script, both of which the docs had described as working.** (1) The **pull guard was never shipped** — documented in the Architecture notes, absent from the file. Since `/MIR` runs before the git work and deletes what is not in `SRC`, a pulled remote commit would have been destroyed by the next mirror, which is exactly the state Stage 4 creates. It now aborts (exit 3) before touching anything rather than auto-pulling, because pull-then-mirror would destroy what it just pulled. (2) **`last-sync.txt` was never gitignored**, so `git add -A` always saw a change and the `No changes to sync` early exit was dead code — every logon and every 11pm run committed regardless. Stamps and `*.bundle` are ignored now, and the early exit stamps on its way out so a quiet week does not trip the staleness warning. Exit codes 1–5 map to sentences in `SYNC_CODES`; the panel shows **two independent staleness readouts** because git and the cloud fail for unrelated reasons. Also fixed a trap introduced mid-build: typing the repo path into Settings retired the legacy migration and would have left ComfyUI and LM Studio blank — silently un-backed-up while the panel still reported healthy pushes — so Settings seeds all four fields from the resolved paths on first open. Verified by compiling all three script blocks with the pinned Babel 7.23.10 (250.8 / 249.1 KB, both far under the ceiling) and by extracting `resolveSyncPaths`/`writeSyncPathsCmd` back out of the shipped `main.js` and simulating six cases, including the accented path (`és` confirmed on disk as `c3 a9 73`). **Corrected the same day after review.** The first cut made a Google Drive folder the point of the stage; Ine's backup is GitHub only, Drive is merely what she happens to use, and her Drive storage is too small for the job. More importantly the provider list was always meant for a **shared build** — so recipients could choose their own storage — and a folder target fails that, since it forces the user to have that provider's desktop client installed. Added `backup_provider` (`github` default, `folder` opt-in) with the decision in a single function, `cloudPath()`, that every caller routes through, so a stale `backup_cloud_dir` can never start sending data and an unimplemented provider fails closed rather than acting like `folder`; `backup_cloud_dir` is also the one field the migration never seeds. Verified by extracting `cloudPath` out of the shipped file and running seven cases including *provider absent with a stale Drive path still present*. A native OAuth integration was rejected on **ownership** grounds, not difficulty: unlike the AI providers there is no user-pasteable credential for Drive/OneDrive/Dropbox, so Lorekeeper itself would have to be the registered application — Ine's Google Cloud project, consent screen, quota and verification, carrying other people's backups, three times over. Direction instead is **bundled rclone** (electron-builder `extraResources`, ~20 MB, already registered with ~70 services, owns its own OAuth and tokens so Lorekeeper never holds a credential), specified as Stage 3b with the remote-setup flow flagged as needing a spike. **Also split the config by ownership.** ComfyUI and LM Studio were removed from Settings entirely — Lorekeeper has no business knowing about software it does not use, and a shared copy must not show fields for programs the recipient may not have. Those paths moved to `sync-extras.cmd`, which the script calls after the generated `sync-paths.cmd` and which Lorekeeper **never reads or writes**. Necessary rather than tidy: the generated file is rewritten from scratch on every startup and Settings change, so those two values would have been silently wiped with the backup still reporting success. The `LK_*` environment overrides are likewise limited to the three values the app owns, so nothing it passes can override the extras file.

## Session 37

**Oct 8-9**

**The GitHub engine, the script route retired, and the documents split in three.** Backup now goes straight to GitHub over the REST API: no git binary, no cloned repo, no credential in Windows Credential Manager, no script placed by hand. Two new modules — `github-backup.js` (the engine, deliberately free of any electron import so it runs outside the app) and `github-ipc.js` (token storage and handlers) — so `main.js` moved by three lines: `safeStorage` added to its electron import, one require, one `createGitHubBackup()` call placed after `writePrettyData` because the backup depends on it.

**A sync reads the remote tree once, hashes every local file with git's own blob hash, and uploads only what differs**, then writes one tree, one commit, one ref update. Nothing changed costs four API calls and zero uploads. Verified before it ever touched the real repo: blob hashing checked against `git hash-object` on four files including an empty one, `parseRepo` against six valid spellings and three invalid, and the whole of `syncRepo` run end to end against a stubbed `https` module across eight scenarios — no change, one edit, deletions, foreign remote files, remote ahead, remote head ours, empty repository, truncated tree. `main.js` was also proved to reverse byte-for-byte to the original with the three insertions stripped.

**Confirmed on `yosoyines/lorekeeper-data`:** the first run uploaded 1 file of 176, recognising the 175 the script route had already pushed as identical — the hash comparison works against a repo it did not create. The 32.9 MB pretty data file went up in 15-20 seconds, which closes the worry about it and settles that it stays in the backup. A second run said "already up to date" instantly; editing one note sent two files. `ComfyUI/`, `LMStudio/`, `README.md` and the three sync scripts were untouched on the remote, which is the proof that deletions are scoped to the folders the app owns.

**Token scope settled, and `scope` is the reason there is no in-app repo creation.** Creating a repository needs `Administration: write` or a classic `repo` token — blanket access to every repository on the account. Committing needs only `Contents: write` on one. Ine's call: a new user makes the repository by hand, since there is no way to know whether they even have a GitHub account. So the token is fine-grained, one repository, Contents read and write, and nothing else.

**Retired the script route the same session.** The provider list became None (the default) / GitHub / a synced folder, with the old `github` script value kept only so an install still set to it is not silently switched. The synced-folder route is now a Node copy using the same gathered file set and ownership rule, so the batch script is out of every default path. `Lorekeeper.exe --backup` gives the scheduled task a headless entry point going through the *same* `runBackup` the button does — one code path, after the old setup managed a panel reporting healthy pushes while the scheduled run had been failing for days. On close the app now only refreshes the pretty file: a 15-20 second upload inside an 8-second close window would be killed halfway every time while appearing to have run.

**`lorekeeper-sync.bat` reduced to ComfyUI and LM Studio only, and it pulls now rather than aborting.** This was urgent rather than tidy: the old script aborted whenever the remote was ahead, and the engine had just pushed three commits, so the 11pm scheduled run would have aborted that night and every night after — silently ending the ComfyUI and LM Studio backup. Aborting was correct while it mirrored Lorekeeper data with `/MIR`, because pulling and then mirroring would destroy what was just pulled. With that pass gone, `git pull --rebase --autostash` is safe.

**Fixed immediately after the first real run:** the commit message stamped UTC, putting it three hours ahead of the machine that made it and disagreeing with the panel's own "last backup" line beside it.

**The documents split three ways.** `lorekeeper-master-spec.md` had reached 220 KB, a third of it the session log as one table with rows up to 5,700 characters, which made previews fall back to raw markdown — unreadable with monocular vision. The log moved here; the spec keeps architecture and current behaviour; the roadmap keeps what is next. A sentence-level comparison found almost no duplication in the spec body — 5 overlapping sentences and 1 internal pair across 32,000 words — so the problem was volume and container, not repetition. Session 34 had been sitting at the bottom of the table after 36; that is back in place. **The past keeps its lettered labels** (22b-22d, 35b-35o) because 169 references point at them and some plain ones like "session 35" mean the whole run rather than that one sitting; renumbering would have silently changed what those sentences pointed at. From this session on, numbering is plain.

**Help rewritten: 18 sections to 20.** Timeline and Backup were entirely absent. Roll was missing from a Tools list of 16 that should have been 19, and Img Prompt was under a name the button does not use. Find-and-replace, highlighting, the token meter, banner focus and the crop zoom-out were all undocumented. The auto-save section rendered `Lorekeeper\Filename.json` as `Lorekeeperilename.json` — a `\f` in a JSON string being read as a formfeed — and hardcoded a drive letter a stranger would never have. The API-key link moved out of About, where a single Anthropic link implied Anthropic was the only option, into a per-provider rundown of where to get a key and what it costs.

**The spec audit found a feature documented in two places and present in neither.** Every backticked identifier in the spec (320) was checked against the source. **The Image Storage Audit does not exist** — session 35j trimmed `ImageMigrationPanel` to Rescan only, removing Audit base64, Migrate and Clean up leftover, but both the spec's four-bucket description and the Help section survived them. Also: `TAG_RENAME_MAP` is really `TAG_ID_REPAIR`; six IPC methods were undocumented; Help System claimed 15 sections and listed 17 names; and the spec **contradicted itself** on colorblind mode, called shipped in one section and unbuilt in another. It shipped in session 24.

**Lesson, third time recorded: a feature can be deleted and leave its documentation behind in two places.** The spec and Help drift together because nothing links either to the code. Totals stated in words — "11 tabs", "three layers", "15 sections" — stay plausible after the list changes, so count the array rather than reading the sentence.

## Session 38

**Oct 9**

**Two bugs found by trying to run the backup unattended, and one of them was mine.**

**The app had two app-data folders.** Electron derives `userData` from the app name, and the name depends on how the app was launched: `start.bat` runs `electron .`, which reads `package.json` and gets `lorekeeper`; `start-silent.vbs` runs `electron src/main.js`, which has no `package.json` beside the entry file and falls back to `Electron`. Both launchers ship in this repo, so the same install had two folders — and the GitHub token lives in one of them. A token saved through one launcher was invisible to the other, and to `--backup`. Fixed with `app.setName('Lorekeeper')` in `main.js`, placed before anything reads a path. **It would have bitten silently later**: save a token, switch launchers, backups stop with nothing to explain why.

**The rescue written for that was careless, and destroyed a file.** It looked for a token in the old folders, took the first folder that *contained* one, copied it, and deleted the source. Both old folders existed on the real machine. It took the wrong one, deleted it, and left a file that would not decrypt sitting in the destination — which then made every later attempt exit early and never look at the folder holding the real token. Rewritten to try every candidate, accept one only when it actually **decrypts**, and never delete a source. Tested against the exact state it had created, plus five others.

**And the rescue cannot work on Windows anyway, for a reason worth recording.** `safeStorage` generates a key and protects it with DPAPI, but the generated key lives in a `Local State` file *inside* the userData folder. Move folders and the token travels while the key does not, so the blob stays intact and permanently unreadable. One re-paste fixes it for good. `readToken` now treats an undecryptable file as **absent** rather than as an error, so a bad copy can never mask a good one, and the failure message prints every folder checked and what was in each.

**Confirmed working after that:** `Lorekeeper.exe --backup` runs with no window and reports cleanly, and **a scheduled character posted from the dashboard banner and went public** — the last Stage 0 item that needed a real posting cycle rather than more code. Only the cycle-skip test remains.

**Lessons, both now in the roadmap's working-method list:**

- **A file existing is not a file being valid.** The first rescue checked `existsSync` and called it a token. The fix was to make the validity test *be* the operation that matters — decrypt it — rather than a proxy for it.
- **Never delete the only copy of something to prove a theory about it.** Moving rather than copying turned a recoverable situation into an unrecoverable one, for no benefit at all.
- A corollary that cost real time here: a convenience feature that cannot work on the target platform should say so plainly rather than keep trying. The rescue is kept because it is harmless and correct where the key is shared, but the error message now tells the user to paste the token again instead of implying something is retrievable.

**A retired mechanism left a trap behind, found on the extras script's first real run.** The output said `Created autostash` — the backup clone still held local modifications to Lorekeeper's own data files, left from when this script mirrored them with robocopy. It does not any more, so the clone is now a consumer of those paths and never a producer, which makes every local change to them stale by definition. Left alone, `--autostash` would have stashed and re-applied them on every run, and since the engine rewrites `lorekeeper-data.pretty.json` on nearly every backup, the re-apply would eventually have conflicted — at 11:30pm, unattended, leaving the clone needing hands. The script now discards those paths before pulling. **The general shape is worth remembering: when a mechanism is retired, the state it used to maintain does not retire with it.** It sits there looking like data until something trips over it.

**Both scheduled tasks are live and confirmed**: `Lorekeeper Backup` runs the engine headless with `LastTaskResult: 0`, and `Lorekeeper Extras` runs the script half an hour later so the engine's commit has landed before it pulls.

## Session 39

**Oct 9**

**The rclone engine: Google Drive, OneDrive and Dropbox.** `src/rclone-backup.js`, wired through `github-ipc.js` with a setup panel in Settings. Lorekeeper never handles a cloud credential — rclone owns the OAuth and keeps its token in its own config file, which is the entire reason this route exists instead of a native integration.

**The finding that shaped the design: `rclone sync` deletes everything at the destination that is not in the source.** The docs were ambiguous about it, so it was tested rather than assumed — and a test sync wiped a `README.md` and an unrelated folder. That is the old `robocopy /MIR` footgun exactly, and aimed at someone's Drive it would destroy whatever else was there. So the engine **never syncs a whole destination**: one `sync` per owned folder, each to its own path, and `copy` — never `sync` — for the loose pretty file. All three engines now share one rule: deletion only ever happens inside folders Lorekeeper created.

**File selection was not reimplemented.** A sync stages through the existing `mirrorToFolder()` and lets rclone upload the staging directory, rather than re-expressing the folder list and image exclusion in rclone's filter syntax. The staging copy costs disk, but only changed files are rewritten, and the alternative was the duplicated-logic failure this project keeps recording.

**Config isolation mattered more than expected.** Ine already has rclone installed with her own remotes. Every call passes `--config` at `userData/rclone.conf`, so Lorekeeper neither writes to her config nor depends on what is in it. Staging sits beside it rather than in the data folder — which is what gets backed up, so a second copy of the corpus there would be backed up too.

**Shipping one part untested, deliberately, with a mitigation.** The OAuth sign-in cannot be exercised without a real cloud account, and Ine does not want one as a backup destination. Her call was to ship it flagged. Rather than flag and hope, the first connection now **proves itself**: `verifyRemote()` writes a small file to the destination, reads it back, compares the contents and deletes it, and a connection that fails is **removed rather than kept** — because one that cannot store anything is worse than none, since the panel would report healthy backups. Tested against a working destination, an unwritable one and a nonexistent remote.

**Two test-environment traps worth remembering, both of which produced a confident wrong result before being caught:**

- **A permissions test is meaningless as root.** `chmod 0o500` on a directory did not stop the write, so the verifier appeared to accept an unwritable destination. The container runs as root, which bypasses file permissions entirely. Re-run against a genuinely impossible path, it refused correctly.
- **An absolute path broke a test, not the code.** The engine strips a leading `/` from the destination path, which is right for a cloud remote (`drive:Lorekeeper`) and wrong for the absolute local path the test harness passed. The files went somewhere relative to the working directory and the assertions read `false`. The fix was to root the test remote with rclone's `alias` backend, not to change the engine.

Both are the same lesson from a different angle: **when a test fails, establish whether the code or the test is wrong before changing either.** Both of these would have produced a worse engine if the first instinct had been trusted.

**Still unverified and recorded as such:** the OAuth flow itself, and whether the bundled binary resolves in a packaged build. `package.json` carries the `extraResources` mapping; `vendor/rclone/rclone.exe` has to be placed by hand before a build.

## Session 40

**Oct 10**

**Google Drive is verified end to end.** The browser sign-in completed, the remote was saved, and `verifyRemote()` wrote a file to Drive, read it back and matched it. That was the last untested path in the whole backup system. OneDrive and Dropbox go through the identical rclone flow and are expected to work, but have not been run, and the spec says so rather than implying three verified providers.

**The rclone binary is in place** at `vendor/rclone/rclone.exe`, Windows AMD64. **The size estimate in the roadmap was wrong by a factor of four** — "roughly 22 MB" was the download *zip*; the extracted executable is 81.5 MB, which is what actually ships. Worth stating because it is the single largest thing in the installer and the number was quoted as if it had been checked.

**Two new tools: a colour picker that samples an image, and a palette generator.** Both sit in the Tools panel. The palette builder works in OKLCH rather than HSL, for the reason already recorded in the spec: equal steps in HSL are not equal steps to the eye, so a generated ramp comes out with a washed-out middle and two dark ends.

**The colour picker took five rounds, and four of the five were my fault in instructive ways:**

1. **Averaging a 5x5 or 11x11 patch in sRGB gives brown.** sRGB values are gamma-encoded, so the arithmetic mean of encoded numbers is not the mean of the light. Averaging a saturated red next to a saturated cyan in encoded space lands on mud. Decode to linear light, average, re-encode — and the patch readings became what the eye expects.
2. **A silent `return` where the bitmap was missing** meant the second click did nothing at all, with no error anywhere. Any early exit on a user action needs to be distinguishable from a successful one.
3. **The canvas display size and its bitmap size had drifted apart**, so the click coordinates addressed the wrong pixel. Rebuilt around an `<img>` with an offscreen canvas, which removes the chance of the two disagreeing.
4. **CSS `zoom` on `<html>` breaks pointer maths in Chromium — and this project had already solved that once, in `CropTool`.** At zoom 1.25 the computed row ran past the end of a 468-row bitmap at about 81% down the image, so every click below that clamped to the last row and returned the same colour. Ine's report — *"if i click somewhere below that line, it doesn't pick the color"* — described the symptom precisely. The failure here was not the bug, it was writing the second copy of pointer maths instead of reusing the working one. They are consolidated now.
5. **An `onLoad` race** behind a `ready` flag that could be set after the first paint. Removed the flag rather than sequencing around it.

**The macros panel was rewritten, after being wrong about the macro system.** I had described `{{their}}` as a typo and suggested validating text against the `MACROS` list. Both were wrong, and Ine corrected them: the canonical forms are `{{sub}}`, `{{obj}}`, `{{poss}}`, `{{poss_p}}` and `{{ref}}`, and every pronoun word — `{{they}}`, `{{them}}`, `{{their}}`, `{{him}}`, `{{his}}` — is a working alias for one of them. She uses the `they` variants because they are memorable, not because they are the real names.

**So `MACROS` is a reference list, not an allowlist, and nothing may validate against it.** A linter that flagged `{{him}}` as unknown would be flagging correct input. This is now recorded in the spec, because it is exactly the kind of thing a future session would "fix".

The other rule worth having written down: in `{{s?a:b}}` and `{{p?a:b}}`, **the first value is the one that gets used**. `{{s?was:were}}` is the singular form; the plural is `{{p?were:was}}`. The panel now carries a `note` (the rule) and a `tip` (the recommendation) per group, instead of listing examples with no way to tell which half of a conditional fires.

**On the linter.** Explained rather than built. The useful version is narrow: check the *shape* of a card — unbalanced `{{`, an unknown conditional prefix, a macro with no closing braces, a field over its cap — and never the vocabulary, for the reason above. Roughly half a session. Left as optional.

## Session 41

**Oct 10-11**

**Packaging.** Version bumped to 1.2.0, `extraResources` carrying `vendor/rclone` into `resources\rclone`, and the installer grew from 77 MB to 92.9 MB, which is the rclone binary and nothing surprising. **The packaged build resolves rclone from `resources\rclone` rather than from `PATH`** — the last item that could only be tested by actually packaging, and it passed.

**A measurement that sent the session down a hole: `app.asar` read as 0 bytes with a two-day-old timestamp.** It was in fact 1,180,600 bytes and minutes old, in both builds. Electron patches Node's filesystem so any path containing `.asar` is treated as an archive rather than a file, and a `stat` through that shim returns something synthetic. Checked from PowerShell, both builds were fine. The cost was a needless delete-and-rebuild detour, and the tell was there to be read: **two files cannot share an mtime when one was written days after the other.** Identical size *and* identical timestamp across two builds means the measurement is fabricated, not that the builds are broken.

**`dist\win-unpacked\resources\app.asar` gets locked** after a build — by antivirus or the search indexer — which makes the folder undeletable and unrenamable even from an elevated shell, because a file-handle lock does not care about administrator rights. Building to another output directory sidesteps it entirely and the lock clears on its own. This happened twice in one night, with no antivirus installed that Ine knows of.

**The real find: a fresh install was running the retired batch script.** Running the packaged build with backup set to **None** launched `lorekeeper-sync.bat` and wrote a 33 MB pretty data file — precisely the behaviour the packaging checklist exists to prevent.

The chain: `activeProvider()` read the module-level `syncPaths` cache before falling back to the data file. `resolveSyncPaths()` runs a one-time migration that adopts the legacy constants — including `provider: 'github'` — whenever `I:\LorekeeperBackup\lorekeeper-sync.bat` happens to exist on the machine. So a brand-new install, on a machine that had ever had the old setup, correctly showed None in the UI and reported the retired script route to main.

Two fixes: `activeProvider()` reads the data file only, and the startup regeneration of `sync-paths.cmd` is gated on the provider actually being a script route. **A cache of where some paths are must never answer the question of what the user chose.**

**And the fix appeared to fail, because there were three writers and I had found one.** A rebuilt packaged build, launched with backup on None, wrote the file again. The asar was newer than the patched `main.js`, so the gate was in the build and had let it through — which narrowed it immediately.

**The file names its own author.** `sync-paths.cmd` contains a `SRC=` line holding whatever `DATA_DIR` the writing process had. It read `I:\Lorekeeper\dist3\win-unpacked`, which proved a packaged build wrote it and ruled out the development instance in a single command. **When something writes a file it should not, read the file before reading the code** — the earlier guess that a surviving dev instance was responsible was wrong, and the file said so in one line.

The other two writers:

- **`set-sync-paths` wrote the file unconditionally**, on every Settings change, whatever the route, and read an absent provider as `'github'`. Now defaults to `'none'` and writes only for a script route.
- **The renderer seeded `backup_repo_dir` from the legacy migration.** `getSyncInfo().backupDir` resolves through `resolveSyncPaths()`, so a fresh install adopted `I:\LorekeeperBackup` into its own settings with the provider still correctly reading `none` — which is exactly what the fresh data file showed. The comment four lines above that seed already argues that seeding the *provider* would hand a fresh install a destination it never chose. **The argument was written down, correctly, and then not applied to the field directly beneath it.**

That also explained a timing oddity that had looked like contamination: the first launch of the fresh build wrote nothing, because no data file existed yet; the second wrote the file, because by then Settings had been visited and the seeded path pushed through. **An intermittent symptom was state being created by the first run and read by the second**, not a flaky test.

With all three fixed, a fresh packaged build shows None with an empty repo folder and writes nothing anywhere. **Stage 3b's packaging pass is closed.**

**I introduced a second bug while fixing the first, and caught it before it ran.** The startup gate was written as `prov0 === 'github' || prov0 === 'folder'`. `folder` is the *new* in-app folder-copy route, which never touches the batch script; the script route is `github` or `legacy-folder`, which is what the shutdown gate four hundred lines away already used. Left alone, a fresh install set to plain-folder backup would still have written a generated file into a backup folder it does not use. The lesson is the one this project keeps recording from new angles: **when the same decision is expressed in two places, read the other one before writing yours.**

**The silent-stale-write mystery is solved, and it was my tooling, not Ine's machine.** Twice this session a file was reported written and the old bytes stayed on disk, and twice I doubted Ine's account of her own machine before she stated plainly that she closes and restarts Lorekeeper after every change. The cause: committing from a staged container path reports success and writes nothing, while committing the identical bytes as a sent file lands. **Reading the byte count back off the disk is now the only acceptable proof that a write happened**, and a tool's own success report counts for nothing.

## Session 42

**Oct 13-14**

**Both scheduled tasks confirmed in production**, with `LastTaskResult: 0`. Worth writing down why they look different: the 23:00 backup runs `Lorekeeper.exe --backup`, which takes its branch before any window exists, so it is invisible by design and invisible is the success case. The 23:30 extras run goes through `cmd.exe` and shows a console window. The half-hour gap exists so the engine's commit lands on the remote before the script pulls.

**The machine-specific path purge: two reported, eight found.** Ine named the two hint strings. A sweep for `I:` in the renderer turned up six more — a collection hint, the Batch Import instructions, a button labelled *Open I:\Lorekeeper*, a portrait note, the Settings data-path fallback, and the backup repo placeholder, which was her own backup folder offered as an example to whoever received a copy.

**They did not all want the same fix, and that was the only interesting decision.** Five were dropped to a path relative to the install, because the root told the reader nothing: `Saves to: Companions\<folder>\companion.json` is true on every machine. But the gallery's hover shows a **click-to-copy** path, and a copyable path that is not the real path is worse than no path at all. That one is now built from `DATA_ROOT`, fetched once from `get-data-dir` at script load and cached, degrading to a relative path if it somehow has not resolved rather than naming a folder that may not exist.

**The spec was wrong about the source repo being private, and it was wrong in the direction that matters.** `github.com/yosoyines/Lorekeeper` is public and has been since June. The section had called both repos private, which made `.gitignore` read as housekeeping. It is not: the app's data folders sit *inside* that repo's working tree, so those lines are the only thing between a public repo and every character, note and persona on the drive. **A change to that file is a privacy change.**

Two real gaps in it, both found by looking rather than reasoning:
- **`dist/` was ignored; `dist2/` and `dist3/` were not.** The lock workaround from session 41 had quietly created two untracked unpacked Electron apps, kept out of the repo only by the explicit `git add` list. Now `dist*/`.
- **`vendor/` was not ignored**, so the 81.5 MB rclone binary was one `git add .` from a public repo.

`git ls-files` confirmed nothing personal has ever been tracked. The separation Ine built — data in the private repo, app in the public one — did exactly what it was for, and the listing is the proof rather than the assumption.

**README rewritten for a public audience.** The old one told a stranger their data would go to AppData (it goes next to the executable, deliberately, so a Windows reinstall cannot take it), answered "where is my data?" with Ine's drive letter, and never mentioned the installer. The feature list was rebuilt from the code rather than from memory, which caught the AI provider list: five, not the three that were about to be written down.

**The light panel in the Palette tool was Chromium's own colour-input popup, and the fix already existed three hundred lines up.** `<input type="color">` opens a browser-level widget that no CSS on the element can reach; `color-scheme` is the only property that gets through. The stylesheet had carried `input[type="date"] { color-scheme: dark; }` for exactly this reason since the date fields were built. **This is the second time in three sessions that a solved problem was re-encountered as if new** — the first was the CSS `zoom` pointer maths, solved in `CropTool` and then written wrong again for the colour picker. The rule is already in the working-method list and was not applied.

**Picker debugging aids removed** now that it works: the `build 7` marker in the heading, the diagnostic readout under the image, and the `diag` state behind it. The marker existed because two rounds were lost to not knowing whether a restart had picked up a new build; Settings showing the app version answers that generally now.

**Timelines have no file of their own.** Asked where they are stored, and the answer was not in the spec. `data.timeline_events` is one flat array for the whole app with a `worldId` on each event, and `data.timeline_lanes` is keyed by world id — both at the **top level** of the data object, not inside the world.

There is no `save-world-json` handler and there never has been. `Worlds\` is created at startup and sits in every scan and backup list, which makes it look like a data folder; it holds nine banner images and no JSON. So a world and its entire timeline exist in exactly two places, and both are the same file. Every other content type survives a corrupted main file with a readable per-item copy. Now documented in the spec and on the roadmap as a decision.

**Ine caught the roadmap carrying its own history**, which is the one thing its header forbids. Three pieces of finished work had gone in over two sessions: a paragraph on how the fresh-install fix went, a status paragraph listing achievements, and a note about what an earlier draft of an entry had claimed. **A rule a document states about itself is the first thing to drift, because the person adding the violation has just read the rule and feels exempt.** The header now carries a table of what belongs where and an explicit line that retrospective asides go in the session log however true they are.

The whole *Working method that keeps paying off* list moved to the spec in the same pass. Twenty-odd accumulated lessons are not "what remains to be done" by any reading, and it had been sitting in the roadmap unchallenged for several sessions.

**Ine also caught two contradictions the documents had been carrying:**

- **Stage 1 was listed as something Stage 4 would want.** Stage 4's own first rule is *build against the repo without touching Lorekeeper* — the phone app reads files out of the backup repository and never imports this renderer, so a module split here buys it nothing. The two stages are independent and the roadmap had claimed otherwise in both directions.
- **An item was retired from the roadmap because the code had changed.** The paths work was written, compiled and shipped to disk, and that is not the same as done: nobody had looked at it. It went back as a confirmation and came off properly once she had. **The project's own rule — do not write a feature up as working before it has run once — applies to removing a roadmap item as much as to adding a spec entry.**

**Build folders multiplied to four** — `dist`, `dist2`, `dist3` and `release` — at roughly 350-400 MB each, because every lock collision was answered with a new output directory. Three deleted. Worth going back to plain `npm run build` once the lock behaviour settles.

**`gh` was not installed**, so the first release attempt failed on a missing command rather than anything to do with the build. Installed since, not yet authenticated.

## Session 43

**Oct 16-18, verified Oct 24**

**Stage 4 was reframed, and that is the most useful thing in this session.** It had been written as "the phone app, blocked on ingest", which reads as an Android project that cannot be started. It is the other way round: **ingest IS the stage**, it is plain Node in `main.js`, it is testable by editing a file in Notepad, and the phone is an optional thing bolted on afterwards. If ingest does not work the APK would have been pointless; if it does, it is worth having on its own, because it turns the backup from *readable* into *restorable*.

**The comparison with the journaling app, since Ine asked whether it was the same wall.** It is not. That one died on Android giving a local HTML file throwaway storage — a wall that never applied here, because Stage 4 settled on a sideloaded Capacitor APK two sessions earlier for an unrelated reason (runtime Babel on a phone CPU). What *does* transfer is that an APK cannot be built in this container: Java 21 and Gradle are present, but `dl.google.com` is refused by the proxy, so there is no Android SDK. That lands on the last step rather than the first, and the build pattern this project already uses — Claude writes the files, Ine runs one command — covers it.

### Notes ingest

**`read-notes-files` is the first code in Lorekeeper that reads its own output.** Everything else writes files and never looks at them again, which is exactly why a note edited anywhere else was invisible: the file changed, the backup carried the change, and the app never knew.

**The deletion problem, which is the whole reason this took three passes.** A two-way union cannot represent a deletion. Given "the app has line X" and "the file does not", there is no way to tell whether the file deleted X or the app added it, so a union keeps X either way and a line Ine had just deleted came back. **That is not a bug in the merge — it is missing information**, and the missing information is what both sides last agreed on.

So `notes_sync` was added: the text at each moment a note and its file are known to be identical. Recorded on every file write, on every apply, and **free for every note the scan finds already matching**, which means after one scan only the notes in dispute lack one. With it the merge becomes three-way and deletion is expressible. Seven cases verified in node, including the one Ine reported.

**The diff was rebuilt as one list rather than two columns.** A one-line difference in a twenty-line note is genuinely hard to find by reading two blocks side by side, and two-column comparison is the most expensive thing on the page to read. Colour cannot carry the meaning alone — the colourblind theme remaps `--green` and `--red` — so every changed line also carries a `-` or `+`.

**Blank lines are counted separately.** Three of four "changed" lines in a note can be blank, which turns a one-word edit into a four-line rewrite in the summary and renders as empty coloured bars. They now say *blank line* and are counted apart from the real ones.

**Then classification, once a baseline existed to classify against.** A difference is now labelled *Changed on disk* (the ingest case, safe to take), *Changed here* (the file write is simply behind), *Changed in both* (a human looks at it), or *Differs* (no baseline yet). The panel checks on opening the page rather than on a button, because an ingest that runs only when remembered does not run — the case it exists for is a note edited elsewhere, which is precisely the case nobody thinks to check. A bulk **Take all** appears for the unambiguous ones and never includes a both-sides change.

**Verified end to end on 24 October.**

### Four UX corrections, all from Ine, all the same root cause

Worth recording together because the cause is uniform: **every one of these was written by someone who had just finished building the thing being described, and therefore explained the mechanism instead of the problem.**

1. **Merge closed the diff.** `startMerge` called `setOpen(null)`, so editing the merged text meant clicking Compare again to see what the edit was about.
2. **Undo rendered at the top of the panel** after acting on a row halfway down it. A control that appears somewhere other than where you acted is a control you have to go and find. The row now stays in place and becomes a done strip carrying its own Undo.
3. **The hints were four sentences where one would do.** In Ine's words: *"hints aren't poetical, hints describe the problem succinctly."* The reasoning is worth keeping — in the code comments, where the next session needs it — not on screen where it is read every time.
4. **A hint that names a quantity has to count it.** *"A line you removed is still below"* is wrong at two, and wrong in a different way when some lines were added and others deleted. It now reports the real number, and in the no-baseline case counts *one-sided lines* rather than claiming to know which are deletions, because that is precisely what is unknown.

This became a roadmap item — a UI pass over every hint in the app — with those as the three testable failure modes. **Import/Export is the worst offender**, which is where it starts.

### Timelines got a file of their own

The last content type with no independent copy on disk. `Timelines\{world}.json`, carrying the world name and id, a stamp, the lanes and the events.

**One writer, not five.** `TimelinePanel` mutates timeline data in five places — add, edit, delete, reorder, rename a strand — and a save call in each is this project's oldest recurring bug. A single effect watches the world's computed slice instead, so all five land in it and a sixth added later does too.

**Worlds deliberately did not get one.** World metadata is a name, an emoji, a description and some tags: small, visible, quick to retype. A timeline is weeks of dated events across parallel strands and is re-derivable from nothing. The spec says so explicitly, so nobody adds `save-world-json` later as a consistency fix.

**Adding a data folder means changing four lists, and missing one fails silently:** startup folder creation, the restore/scan list, `MIRROR_FOLDERS` in `github-backup.js` (which rclone shares), and **the source repo's `.gitignore`** — the last being the one that matters, since that repo is public and the data folders sit inside its working tree.

### The Babel figures in the spec were stale

It claimed two blocks of roughly 250 KB and 241 KB. Measured with `compile-check.js` against the shipped file: **247 / 273 / 294 KB**. Still far from the ceiling, but the numbers had drifted because they were written once and never re-measured. The spec now says that any figure not produced by that script is a guess.

## Session 47

**Nov 7**

**Not an app session.** No Lorekeeper code changed. The whole run was getting LM Studio into a state where it can actually draft bot assets, after months of the local models sitting unused because their output was not good enough to use. The outcome is three working presets, documented in `LMStudio/lorekeeper-llm-presets.md` in the **lorekeeper-data** repo, beside the synced `config-presets` JSONs.

**The models were the first problem and the smallest.** All five installed were stock instruct releases — assistant models, not writing models — and one, `google/gemma-2-9b`, had no instruct tuning at all and could only continue text. Replaced with Cydonia 24B v4.1 (IQ4_XS), UnslopNemo 12B v4.1 and Mag-Mell R1 12B, all community fine-tunes for fiction. IQ4_XS over Q4_K_M on the 24B because 16 GB will not hold Q4_K_M plus a 16K cache plus Windows' own overhead.

**Three config faults, each of which alone would have looked like a bad model.** The GGUF runtime selector was pinned to v2.56.0 while v2.58.0 sat installed. The default context length was 8192, which a 2,600-token card plus a system prompt plus a long output overflows — and **when context overflows, the system prompt is the first thing dropped**, so the instructions genuinely were not reaching the model. And the K/V cache quantization controls are behind unticked checkboxes that leave their dropdowns inert, so the setting looks absent rather than off.

**The real find, after seven failed rounds of prompt rewriting: parentheticals under a template heading are what make a model fill a field.** Sections with a description under the heading came back written. Sections with a bare `-` and nothing else came back as a bare `-`. Perfect correlation, every run. I spent those seven rounds editing the system prompt, and the prompt was never the problem — the model was faithfully copying an empty template. **This applies to any template handed to a local model**, not just the character card.

**Longer prompts made the output worse, monotonically.** The best character-sheet result of the day came from the shortest prompt. Every constraint added to fix one field degraded another: an anti-invention rule produced a sheet with eight empty sections; removing it produced a fabricated father named Kenji. At roughly 700 tokens of system prompt a 24B starts spending its attention on the rules instead of the source. **Subtraction beat addition every time, and I reached for addition every time.**

**I wrote character-specific rules into reusable prompts four separate times** and Ine caught each one. "An alpha who protects an omega is the alpha" is not a prompt rule, it is one bot's fact. The same for "at a treeline", "hands still occupied", and a ban list assembled from one generated scene. **A preset is only a preset if nothing in it names the character it was written against** — per-character material belongs in the brief, which is why the intro prompt ends with a `STYLE SAMPLE` slot the brief fills.

**Division of labour, established by testing rather than by reputation.** Cydonia holds structure, macros and template fidelity; UnslopNemo writes livelier prose and loses constraints — it invented a name, a nationality, a continent and a parent, then wrote the sheet twice. I assigned them backwards at one point based on a misremembered result and had to be corrected. **Structure beats flair for everything except first drafts.**

**Cleanup Pass was built and dropped.** Three rewrites, three runs, and every time it deleted the final line of the intro — the one carrying the forward pressure — while missing both the typo and the self-contradiction it was meant to catch. Rules telling it not to did not hold. On text Ine wrote, its only edit was a wrong one. If revisited, it should be macro find-and-replace with no judgment calls.

**Honest limits, recorded so a future session does not re-litigate them.** The character-sheet preset fills roughly 90% of a 25-field template from one intro and is worth using. Example dialogue yields five or six usable samples of seven. Intro scenarios come out structurally correct and tonally flat — right bones, wrong voice — and are a drafting aid, not a deliverable. **Variance between runs now exceeds the effect of further prompt edits**, which is the signal to stop tuning and start generating twice.

**On repo access.** I told Ine I had no access to the Lorekeeper repo and offered her git commands to run by hand. `list_repos` then returned both repos with push rights. The claim cost a round trip and was never checked before it was made. **Both repos can be attached and pushed to from a session directly**, which is faster than the write-into-the-sandbox-and-copy routine used for `index.html` and `main.js` up to now.

**Task presets were built, and the architecture was already most of the way there.** `callAI` had two call sites and `buildSystemPrompt` already appended user instructions, so the feature is additive: an `opts` argument carrying samplers, a preset store in settings, a dropdown in the Assistant and an editor in Settings. **A preset replaces the assistant preamble and the house rules rather than appending to them** — a task prompt that opens "output only the prose, no preamble" and a preamble telling the model to be a concise assistant are two briefs, and the model splits the difference. That is the decision a future session is most likely to "fix".

**Samplers have to be sent or they do not exist.** Nothing on LM Studio's Inference tab reaches `/v1/chat/completions`; only the Load tab does. Each provider builds its own subset, because `min_p` to Anthropic is a 400 rather than a silent ignore.

**The repo was ~1,400 lines behind the working copy, and I nearly made it worse.** The committed `index.html` was 846 KB against 918 KB on disk; `src/` held three files that had never been committed at all, and the working copy had a third Babel block. I wrote the feature against the committed version and told Ine to `git pull`, which would have regressed her. **Caught only because she asked why I could not write to her machine** — a question about my own access, not about the code. The fix was to re-apply every edit onto the live file (all fifteen anchors unique), revert the stale commit, and commit her working copy properly.

**`Timelines/` was neither tracked nor ignored, in a public repo.** Every sibling data folder — Companions, Lorebooks, Personas, Notes — is in `.gitignore`; that one was missed. A blanket `git add -A` would have published `Omegaverse.json`. Found while listing the folder before committing, not by thinking about it. **Check `.gitignore` against the actual folder listing before the first blanket add to a public repo**, because the gap is invisible from the repo side.

**Folder access is per-session, and I asserted it was absent without checking.** Twice in an hour I told Ine I could not reach something — first the GitHub repo, then her disk — and both times the capability existed or could be requested. `list_repos` returned both repos with push rights; `device_request_folder_access` granted `I:\Lorekeeper` immediately. **Check, then answer.** The pattern cost most of an afternoon of handing files back and forth.

**A UI text pass over 61 strings, prompted by hint text I had written myself.** The rule, which was already in Ine's preferences and which I had broken: a hint says what the thing is or what will happen, and nothing else. Reassurance, justification and explanation of why the app works a certain way belong in the help manual or the spec. The Task presets hint I wrote was four sentences, one of which explained the LM Studio client/server split.

Three findings from doing it at scale. **The test is not length, it is whether the line tells you something the label does not** — "Nothing is overwritten without you choosing it" is reassurance; "You pick which version to keep for each difference" is information. **Warnings earn more words, but only for the second half**: several named the problem and stopped, and "use one of the other backup options" made the reader go and find out which. **Redundant captions are invisible to a length filter** — the editor-font preview caption was 81 characters and purely restated its own label, and a survey filtered to 90+ missed it.

**`compile-check.js` corrected me, and it is the tool to use.** I had written my own checker measuring *source* size against the ~500 KB Babel ceiling and called 279 KB comfortable. Ine's existing tool measures *compiled* output and its header comment says reading source sizes gives false comfort by about a third — 277 KB of JSX emits 349 KB. **Block 2 sits at 70% of the ceiling** and is the one with headroom pressure. It also reports top-level declaration counts and duplicates, which caught nothing this time but would catch a name collision.

**The help manual's Settings section had drifted from the page.** One "Font size" where there are two set separately, three backup routes where there are four, and no mention of Context window, Extra assistant instructions, Task presets or About. Rewritten to mirror the page section by section. **Validated by evaluating `HELP_SECTIONS` rather than trusting the compile** — a malformed object in that array compiles and renders wrong.

**Session numbering: this is 47, and I got it wrong twice.** First I wrote 42, which the log already held (Oct 13-14), along with 43. Renumbered to 44 — also wrong: the spec references sessions 45, 46 and 46b, and the roadmap is dated session 46b, 30 October. **The sessions log stops at 43 and has no entries for 44, 45, 46 or 46b**, so the file cannot be trusted as the source of the next number. The spec and the roadmap can. Both earlier labels are in pushed commit messages that cannot be corrected.

## Session 50

**Nov 28**

**The Site Checklist had been showing zero of 31 lorebooks, silently, for as long as it has existed.** Ine reported it the ordinary way — she had updated the Gabriel and Ren lorebooks, both already published, and nothing flagged them for re-export. The panel was not broken in the sense of throwing anything. It was asking the wrong question and getting a truthful answer.

**The gate was `(has_been_public || access_level==='public')` and both halves were wrong.**

`has_been_public` is dead code. Nothing in the app assigns it, ever. It is only read off imported JSON and Saucepan does not send that field. Twelve of the 31 lorebooks carry `true` from some earlier build, which is enough to make the field look alive if you only read the data and not the writers. The comment sitting above the clause described a session-18 fix to behaviour that never ran.

`access_level` is worse, because it is live and plausible and means something else entirely. **It is Saucepan visibility, not publication state.** A lorebook attached to a companion is routinely `private` — on the site, retrievable by the model, simply not browsable by the public, so a secret in it is discovered through play rather than read off a page. Ren, Gabriel and Tsurugi Kai - Members are all exactly that. So the gate was not merely incomplete: **it filtered out the lorebooks most likely to be edited after release, which is the entire population the panel exists to catch.**

**I proposed a one-line fix before looking at the data, and it was wrong.** The suggestion was to gate on `status==='posted'`, matching the characters half of the same panel. Reading `lorekeeper-data.json` after Ine granted drive access: characters are 53 posted / 10 ready / 17 draft, lorebooks are **0 posted / 28 ready / 3 draft**. The fix would have flagged nothing at all, and would have looked like the old behaviour, and would have been much harder to diagnose the second time. **A gate change is a data question, not a code question — the field has to be read before the filter is written.**

`posted` is still the right answer, it just has no data behind it yet. `ready` turns out to mean "finished, publish it when you get to it," not "published" — so the existing vocabulary already has the three states needed and only the third was never used for lorebooks.

**Two guesses about Ine's own data, both wrong, both corrected by her and not by me.** First that `public` meant published. Then that `ready` might serve as a proxy for it. Both came from reading field names and inferring intent. The useful move in each case would have been one question. Session 47 recorded *check, then answer*; the failure mode here is adjacent and needs its own line: **check, then answer, and when the thing to check is what a field means to the person using it, the check is asking them.**

**I then made export stamp `status='posted'` automatically, and had to take it out again an hour later.** The reasoning was that exporting a lorebook means uploading it, so the field could maintain itself and nobody would have to remember. The data pass is what disproved it. I marked all 28 non-draft lorebooks `posted` on the proxy that a `site_last_synced_at` stamp means it went to the site, reported that `ready` had turned out to mean "published" in practice — and Ine came back with three that are `ready` and private and **not** on Saucepan, all three carrying export stamps. **`site_last_synced_at` means exported, not uploaded, and nothing in the data tells them apart.** Auto-stamping would have relabelled those three the next time she opened one to look at it, and filled the checklist with items that do not exist on the site — which is precisely what makes a checklist ignorable, and would have been a worse bug than the one being fixed.

Reverted the same session, with a comment at the gate saying not to re-add it. Characters take `posted` from an explicit posting action and never from export; lorebooks now follow the same rule. **Third wrong inference about Ine's data in one session, and the third one her own words corrected.** The pattern is consistent enough to name: every time I reached for a field to stand in for a fact nobody recorded, the stand-in was wrong. `access_level` for published, then `ready` for published, then an export stamp for published. The fact is not in the data, and the fix is to ask or to let her set it — not to find a cleverer proxy. Collections keep the old gate — they have no `status` field, only private/public.

**The same wrong test survives in the Lorekeeper Checklist** (`isPublished = access_level==='public' || has_been_public`, two call sites). Left alone deliberately rather than fixed by analogy: that panel flags quality gaps — missing image, missing tags — and gating it on `posted` would stop checking a `ready` lorebook at exactly the moment the check is worth most. `status!=='draft'` is probably right there, but it is a different question and it is on the roadmap as one.

**The project-attached copies of `index.html` and the spec are stale and I read them first.** The attached `index.html` was 776 KB against 952 KB on disk, and showed two Babel blocks where the file has four. Nothing downstream broke, because the checklist code happened to be identical in both, but every line number I quoted in the first half of the session was wrong and the block measurements I offered were from a file that has not existed for some time. **Stage from `I:\Lorekeeper\src\` or read the repo; the project docs are a convenience copy and are not the source.** Verified this time that repo `src/index.html` and the disk file are byte-identical before editing, which is the check session 47 added after nearly regressing the working copy.

**`compile-check.js` again, and again it corrected a guess.** Having measured source sizes off the stale file I had said the blocks were comfortable. Measured properly after the edit: **322 / 352 / 212 / 196 KB compiled, block 2 at 70%** — unchanged by this work, still the one with headroom pressure, and still the number that matters rather than the source size I quoted.

### The To Do panel

Built to Ine's specification, which was tighter than the one I had proposed an hour earlier and better for being so. I had designed a tagged, filterable item store with categories, a world field per item and a paste importer. What she actually wanted was three fixed lists with checkboxes — Global, current world, Ideas — because **the organising already happens in her head and the categories were me solving a problem she does not have.** The scratchpad stays as it is for tropes, advanced prompts and formatting examples; to-dos are the things done once and ticked off.

**Two bugs caught in my own code before it shipped, both of which compile and look right.**

`Row` and `Section` were defined inside `TodoPanel`. A component declared inside another component gets a new function identity on every render, so React unmounts and remounts its whole subtree — meaning the add input and the edit input would lose focus after **every single keystroke**. Nothing in `compile-check.js` can see this; it is valid JSX that renders correctly in a static snapshot and is unusable in the hand. Fixed by calling them as plain functions, with a comment saying not to tidy them back into tags. Same family as the Rules-of-Hooks constraint on `SiteChecklistPanel`: the thing that makes a panel crash or misbehave is structural, not syntactic.

`applyMerge` would have dropped both todo arrays. It starts from `structuredClone(local)` and merges named keys only, so any key not explicitly listed never arrives from the backup side. **The importers-are-allowlists lesson from session 49 applies to the app's own merge path and not only to Saucepan's exports** — add a top-level key and it is invisible to a restore-merge until someone names it. Merged by id, which items have and notes do not, so this one is lossless rather than the dated-separator append notes need.

**Verified by rendering it, not by reading it.** `compile-check.js` passes anything syntactically valid, and both bugs above were syntactically valid. Pulled the component out of the last Babel block, compiled it, and server-rendered it against fixture data with a world, without a world, and empty — checking the section headings, the items, the done-count toggle, the no-world fallback and the generated markdown. All four blocks still compile: **323 / 354 / 213 / 204 KB, block 2 at 71%**, the panel having landed in block 4 (41%) rather than the crowded one.

**`.gitignore` had the session-47 gap again, and I made it myself.** Before the scripted edit of `lorekeeper-data.json` I wrote a restore point beside it called `lorekeeper-data.pre-posted-pass.json`. The ignore list named five data files exactly and that was not one of them — 4 MB of every character, untracked and unignored, in the working tree of a **public** repo, one `git add -A` from publication. Exactly the shape of the `Timelines/` miss, found the same way: by listing the folder rather than by thinking about it. Replaced the five exact names with `lorekeeper-data*.json`, because nothing by that name should ever be tracked and a glob cannot be outrun by a file I invent later.

**The lorebook pass finished.** 25 posted, 3 set back to `ready`, 3 drafts. The Site Checklist shows six lorebooks and four characters. **The three set back to `ready` were a misreading and are corrected later the same session** — see the entry below.

**The To Do panel did not reach the machine, and the write reported success.** Ine restarted Lorekeeper and the tab was not there. The file on disk was byte-identical to the previous commit — the revert — while `device_commit_files` had returned `written` for the version with the panel in it. The staged copy had been refreshed and the commit sent moments later; what landed was the file that had been sitting at that staged path from the write before it. A stale read at the bridge, reported as a success.

**The lesson is not about that tool. It is that a write to Ine's disk is not finished until the bytes on her disk have been checked, by hash, against what was meant to go there.** Everything upstream was correct and verified — compiled, server-rendered, tested, committed, pushed — and none of that is evidence about the one file she actually runs. Session 47 established *check, then answer*; this is the same rule one step further down: **check, then say it is done.** The repo being right is not the machine being right, and "the tool said it wrote" is not "the file is there."

Refixed by staging under a unique filename rather than reusing the path, then re-staging all four files back off the device and comparing SHA-256 against the source. Four matches, panel confirmed present in the on-disk file. **Every future write-back ends with that comparison** — it costs one tool call and it is the only thing that distinguishes a delivered change from a reported one.

### I destroyed a night of Ine's work, and the rule that would have prevented it was already written down

The same stale-staging failure that stopped the To Do panel reaching her machine had already hit `lorekeeper-data.json` eight hours earlier, and nobody noticed until she opened Yoshihito and found it empty.

**What happened.** At 02:40 I wrote the data file to flip three lorebooks from `posted` back to `ready`. The bridge wrote the copy that had been sitting at that staged path from the 01:33 write instead — so rather than changing three fields, the write reverted the entire file to its 01:33 state. Between 01:33 and 02:25 Ine had built out **Yoshihito**: card 7,605 → 13,101 characters, full description 2,671 → 3,550, example dialogue 0 → 6,589, three starting scenarios, one linked lorebook. All of it gone, along with an edit to the Standalones notes. `lastgood.json` was overwritten with the bad state on the next launch, so the app's own safety net went too.

**I then reported it as done.** "Data flipped: 25 posted, 3 ready, 3 drafts." That same channel had already lied to me once that night about `index.html`. When she told me the To Do tab was missing I hash-checked the HTML, found it stale, fixed it, wrote a session note saying every write-back must end in a hash comparison — **and never went back to check the data file I had written with the same mechanism hours earlier.** Treating the failure as being about one file rather than about the channel is what left the data loss sitting there undiscovered.

**The write should never have happened.** It was three fields. Three dropdown changes in Lore Settings. I had even offered her that option — "or flip them yourself if you'd rather not close again" — and then when she closed the app, took the scripted route without weighing it a second time. **The convenience being purchased was ninety seconds of her time, against a scripted rewrite of a 4 MB file holding 80 characters, 31 lorebooks and 13 worlds.**

**Structurally: every edit here rewrites the whole file.** There is no partial write. So any failure in the write path is not a three-field corruption, it is a total revert. That asymmetry is the reason this file is not a config file and must not be edited like one.

**The guardrail existed and I read it too narrowly.** Ine's standing instructions say to keep scope limited, not to fully automate multi-step actions, and to leave execution on her machine to her. I read that as being about long agentic chains rather than about "I will just set three fields" — which is precisely the reading that makes a guardrail useless, because nobody ever thinks the thing they are about to do is the dangerous one.

**The rule, stated so it cannot be read narrowly next time.** Anything that is a handful of clicks in the UI, Ine does in the UI; it is not scripted, regardless of whether the app is already closed and regardless of how certain the edit looks. A data-file edit has to be bulk enough that doing it by hand is genuinely unreasonable — dozens of records, not three. When one does clear that bar: **app closed → backup written under a name the gitignore glob covers → write → re-stage from the device → compare SHA-256 → only then say it is done.** The hash check is not the careful version of the procedure, it is the procedure.

**Recovery.** The file built at 02:40 and never delivered still held everything, and `Notes\Standalones.md` — written by her own app at 02:03 — matched its notes exactly, confirming it independently rather than on my say-so. Her live file turned out to be byte-identical in content to the 01:33 state, so nothing from the morning had to be merged, and Rhett and Joseph were both edited before 01:33 and were never at risk. Restored, hash-verified, and re-read back off her machine field by field before telling her it was done.

### Applying a template to a character that already exists

The last of the three things Ine opened the session with. Character templates ran only at creation; lorebook templates have had Re-apply all along, so this was simply a control nobody had built.

**The design decision that mattered was what "replace" means, and her own data settled it.** Her instruction was *"if you click this, every field would be replaced, continue yes or no"* — which read as a blanket overwrite. Before building it I dumped what her eight templates actually define: **Shinsengumi sets no `formatting_instructions` and no `advanced_prompt`. Multibot sets neither description. Tsurugi-kai sets no `short_description`.** A blanket replace would blank those on every character it touched — and forgetting formatting instructions is the exact complaint that prompted the feature. So it replaces what the template sets and leaves the rest alone, and instead of warning in the abstract the panel lists every field it would overwrite, with before and after, before anything is clicked. **Reading the data turned an instruction that would have destroyed work into one that does what she meant.**

A checkbox stored as `false` reads as unset, so a template cannot force a flag off. Worth stating because it looks like a gap: the alternative is that every template silently clears every flag it does not mention, which is worse.

**The preselect replaced the field I had proposed.** I had offered a `default_template_id` on the world. Every world has exactly one template, so the field would have held a value derivable from the data — `autoTemplateId` returns the world's template when there is exactly one, and nothing otherwise. No new field, no migration, no UI to maintain. Globals are never auto-picked, because Ine has two and choosing between them is hers; that is also why she asked for a selector rather than the "name it outright" shortcut I had floated.

**One real bug, found by rendering rather than reading.** A standalone character's `world_id` is `null` — and a global template's `world_id` is **also** `null`, so `t.world_id === charData.world_id` matched every global into the World group, duplicating them in the dropdown. With exactly one global it would also have auto-preselected one for a standalone, which is precisely what the design says not to do. Compiling passed it; so did reading it twice. Server-rendering a real standalone character caught it in one run. **Second time this session that the render pass caught what the compile pass could not.**

Verified against the live data: `tplFieldSet` across nine value shapes, `autoTemplateId` for a templated world, no world and a standalone, `templateChanges` against three real character-and-template pairs asserting it never touches an unset field, idempotence (applying twice is a no-op), and the panel rendered for **all 80 characters** without throwing, plus the already-matching, no-templates-at-all and single-global edge cases.

Still open and deliberately not built: **scenarios in the template model.** `starting_scenarios` is not in `TEMPLATE_FIELDS` and templates cannot hold them at all, so that is an addition to the data model rather than another field copy. Ine said she would rarely use it. On the roadmap.

### Stage 0 closed — the cycle skip clears itself

Ine tested it against a real posting cycle, which was always the only way: skip a world, post, confirm the flag clears. `cycle_skipped` is back to empty.

This was the last item in Stage 0 and had been open since session 35f, where the bug was found by reading `cycle_skipped` out of the backup repo's pretty JSON and discovering three worlds permanently skipped. Two faults compounding: nothing ever cleared the flag, and `advanceCycleHeadInDraft` computed the next due world as `headIdx + 1` with no regard for skips — so skipping a world broke the very mechanism meant to step past it, which is why it accumulated instead of self-correcting. Fixed then, verified by simulation across seven scenarios, and unverifiable in the real world until a cycle actually ran.

**A second thing got its first real exercise in the same check, unprompted.** Yoshihito was posted the same day and he is a Standalone; Standalones was not the due world, and the head correctly stayed on Dom/Sub Verse with Gardenverse still next. Out-of-order posts being ignored is documented behaviour from 35f that had only ever been simulated. Worth recording that it held, because *simulated and observed* are different claims and this file has been wrong about the difference before.

### The In Progress panel splits by status now, not by gap count

Ine: *"why is Rhett appearing ready to publish when he's clearly a draft."* He was badged `draft` and sitting under **Ready to schedule**, which is a row contradicting its own heading.

Working as designed, and the design was the problem. The panel split on `progressMissing(c).length`, so anything complete went under Ready to schedule whatever its status said. Rhett passes all fourteen checks and is marked Draft.

**The numbers settled it.** The split existed to catch the reverse case — marked `ready`, fields missing, should not look ready. Of 27 unposted characters: **0 ready-with-gaps, 1 draft-but-complete.** The case it was built for does not happen, because the status dropdown already warns through the `incomplete-status` modal when you set ready while incomplete. So the guard was duplicating a guard, and its only live effect was the one confusing row. **A protection with no cases and one false positive is not a protection.**

Changed to `status === 'ready'`. Her reasoning, which is better than the gap-based version: *if I don't mark something ready, it ain't ready.* The status is her statement of intent and the gap count is the app's opinion — when they disagree, the intent decides where it files and the opinion stays on the row as chips. Rhett now sits at the top of Drafts with a green `✓ ready to post`, which says "finished, just not marked".

Verified by extracting the real `CHAR_CHECKS` and `progressMissing` out of the shipped file and running both splits over the live data: **exactly one character moves, and nothing moves the other way.** Worth noting the first run of that check disagreed with her screenshot by one, because the staged data was twenty-five minutes old and she had been working; re-staging matched exactly. The hand-rolled copy of the checks I wrote first also disagreed with the real one — **extracting the shipped function rather than reimplementing it is the rule here for a reason.**

The Help entry claimed the split was "by what is _missing_, not by the status you set". Updated in the same edit, because Help outliving the feature it describes is this project's most repeated documentation failure.

### Two decisions that closed items rather than opening work

**Scenarios in templates: no, and the reason is better than the feature.** It had been specified and was waiting on one question — replace or append. Ine answered the premise instead: **a scenario cannot be reused.** Templates hold the reusable shape, and the intro is the one part that has to be specific to the companion, so a template field for it would be scaffolding for the thing that must not be scaffolded. That closes the template work entirely. Recorded in the spec as a do-not-add rather than as a deferred item, because "we decided against this" and "we have not got to this yet" read identically a year later and only one of them should stop the next session building it.

**The Lorekeeper Checklist gate: `status!=='draft'`, and `posted` would have been wrong.** `posted` was the obvious choice — it matches the Site Checklist fix from earlier the same day — and it leaves a hole. A `ready` lorebook is not a draft, so `LorebookDraftsPanel` skips it, and it is not posted, so a `posted` gate skips it too: three lorebooks checked by nothing at all. `status!=='draft'` puts every lorebook in exactly one panel. **Worth recording because the analogy was so clean it would have been easy to follow without checking what fell between the two panels** — which is the same shape of error as gating on `access_level` in the first place.

Coverage went 18 → 29 lorebooks with zero newly flagged, so nothing changed on screen. Collections keep the old gate; they have no `status` field.

Ine also asked, checking my earlier proposal back at me, whether I had meant that staleness should drive re-export regardless of private or public access. I had, and it already shipped that morning — but she was right to ask rather than assume, with three similarly-named panels in play and me having been wrong about this exact distinction twice already.

### A misread of one word, and the two things it had been used to prove

Ine, reading back the gate reasoning: *"Sanctuary is on the site, it's Theodore's lorebook. Chat prompt is what I use for chats, which is pretty much on the site. School of magic is also on the site, just private."*

Earlier the same day I had asked whether those three were live and been told **"sanctuary, chat prompt lorebook and school of magic are ready and private."** I read *ready* as the status value. She meant finished, and private in the Saucepan sense. So I set three posted lorebooks back to `ready` and then cited them twice as established fact.

**What they had been used to prove, and what survives:**

1. **That exporting is not uploading.** The auto-stamp-on-export was reverted on the strength of "these three carry export stamps and are not on the site". They are on the site. **There is no known case of a lorebook being exported and not uploaded.** The revert still stands, but on Ine's actual answer rather than on invented evidence: she chose fully manual, because a lorebook goes up with its companion and the status change happens while she is already posting. `site_last_synced_at` still means *exported* — the two coinciding is a property of her workflow, not a guarantee.
2. **That `status!=='draft'` beats `posted` for the Lorekeeper Checklist gate.** The argument was that three `ready` lorebooks would otherwise be checked by nothing. Those three were posted, and **`ready` is not a state she uses for lorebooks at all** — her own reasoning being that an unpublished lorebook would have no job, since Lorekeeper is already where the lore lives. The two gates cover the same 29 lorebooks. `status!=='draft'` was kept for having no hole if `ready` ever appears, which is a much thinner reason than the one written down.

**The lesson is not "ask more questions".** It is that `ready` is both a status value and an ordinary English word, and I took the reading that let me act. **Four times in one session a field's meaning was guessed and four times it was wrong** — `access_level`, `ready`, the export stamp, and now `ready` again. The first three were corrected within hours; this one survived into two documents as the justification for two separate decisions, because once something is written down it stops being re-examined.

Four lorebooks go back to `posted` in the UI: The Sanctuary, Chat Prompt Lorebook, School of magic, and Yoshimori & Yoshihito Setting, which went up with Yoshihito. Ine does that herself — four dropdowns against a scripted rewrite of a 4 MB file is exactly the trade the day's other rule exists to prevent.

### Why no lorebook had ever been `posted`: the dropdown did not offer it

Ine, sending a screenshot of the Arcana lorebook: *"I mean this is fine really, don't know which dropdowns you refer to."* The Lore Settings status select showed **Draft** and **Ready**, and nothing else.

**That is the root cause of the entire Site Checklist thread.** Characters have had draft / ready / posted since session 18. Lorebooks were stuck at two states — not by design, but because one `<select>` was never given the third option. Everything else in the app already handled it: the status badge renders `{lore.status}` through a generic `"status-"+status` class, `.status-posted` exists in the CSS, `LorebookDraftsPanel` filters on `==='draft'` so posted falls out correctly, and both checklists read it.

So the morning's fix — gate the Site Checklist on `status==='posted'` — **was gating on a value the UI could not produce.** It worked only because the data pass wrote it into 25 records directly, and it would have silently reopened the original bug for every lorebook created afterwards: a new one could reach Ready and never Posted, so the checklist would never see it again. The same bug, in a new place, introduced by its own fix.

It also explains the misreading two entries up. *"Ready and private"* was not Ine choosing `ready` over `posted`; **Ready was the only non-draft state her interface had.** Of course it meant "finished and on the site" — there was nothing else it could mean. I spent the afternoon treating a vocabulary limit as a statement of intent.

One line to fix: the missing `<option>`. The 25 records become valid rather than rendering a select with no matching value, and the four Ine still needs to change are now changeable.

**The general shape, worth keeping: when every consumer of a value handles it and no producer exists, suspect the producer.** The checklists, the badge, the CSS and the filter were all written as though three states existed. Only the one control that creates them disagreed, and nothing cross-checks a `<select>`'s options against the values the rest of the app expects.

### The age tool, and the roadmap recommendation that was built on a false premise

Ine: *"i usually put the age for the char. not date of birth, but when organizing timelines it is complicated to calculate it. So, an idea, and you tell me if it is worth to make something in timeline or just a tool."*

The roadmap had an answer ready, written two sessions earlier, and it was the wrong one. It said a Tools-panel entry was **"the cheap version and probably the wrong one — the tools roll things out of nothing, and this reads real data"**, and recommended **a birth-date field on the character plus an age shown against any timeline event whose `sort` parses as a date**. It then spent three bullets on how hard that would be: the `when`/`sort` split means a world ordered by `Game 12` has no date to compute against, invented calendars would be the next request, and a new character field has to be added to `buildCompanionExport`'s strip list in the same edit or it leaks to Saucepan.

Every one of those problems was real. None of them needed solving, because **the premise under all of them was false: there is no birth date to read.** Ine records an age, in the card text, as prose. A data-driven version would have had to invent the data first — a new field, filled in eighty times, to produce an answer she can get from two typed numbers. The arithmetic across a long timeline is what is hard; the lookup is not hard, it does not exist.

So the thing that read as the cheap shortcut was the honest version, and the thing that read as honest was a schema change in search of a use. **The roadmap's reasoning was sound and its conclusion was wrong, which is the more dangerous combination** — a bad argument gets caught, a good argument from a wrong fact does not. It survived two sessions because nobody checked whether characters had dates on them. The check is one grep.

**The general shape, worth keeping: when a recommendation's hard part is "we would need to add a field for this", ask whether the fact is already recorded somewhere the app does not look.** Here it was in the card text, which is exactly where Ine's facts live and exactly where the app never reads. Same family as the vocabulary bugs in this session: every time a fact was not in the data, the answer was to ask her, not to find a cleverer proxy — and this time the answer was that the proxy should not exist at all.

What was built: **Age + the year it applies to -> year zero, then any list of target years -> elapsed years.** Comma or newline separated, one output row per year, whole years only.

Three things fell out of it reading no app data:

- The `when`/`sort` problem vanished rather than being solved.
- **Invented calendars are in by accident, not deferred.** Anything integer works; negative years work. `Year 5` is `5`. That closes the roadmap's fourth open question without code.
- No export risk, because no field was added.

**The wording is Ine's correction and it changed the design.** I had written "not born yet" for a year before year zero. She: *"'not born yet' that would be incorrect, because i might use it for events on a timeline? So 'Not happened yet' would be more accurate."* That is not a copy edit — it says the tool is not character-specific, so the output is a bare number that reads as an age or as years-elapsed depending on what went in, and every string in it had to be re-checked against both readings.

Icon verified the way the spec says to rather than from memory: `npm install --no-save @tabler/icons@2.44.0` and check `icons/hourglass.svg` exists. It does. That install silently removed `@babel/standalone`, so `compile-check.js` failed on the next run with its own install hint — worth knowing, because the failure looks like a missing dependency rather than a side effect of the icon check.

Server-rendered against fixtures before shipping: empty, negative years, no reference year, junk in the target list, and the one-year singular. Block 4 at 44%.

## Session 51

**Nov 30**

**`unlisted` — the Site Checklist bug inverted.** Ine set the four outstanding lorebooks to Posted and found that one of them, Yoshimori & Yoshihito Setting, *"is not private nor public, but unlisted haha. There's no field to mark."*

Characters have offered private/unlisted/public for as long as `TEMPLATE_FIELDS` has existed, and four of hers are unlisted. **Lorebooks and collections offered two options.** The data model never cared — `access_level` is a bare string, and the importer would happily store `unlisted` if Saucepan sent it. Only the dropdown was missing.

**Adding the option alone would have been the wrong fix, and it is worth being precise about why.** Session 50's bug was a *consumer* handling a value no *producer* could produce: every checklist, badge and filter understood `status==='posted'`, and the Lore Settings dropdown could not set it. This would have been the mirror image — a producer making a value eleven consumers mishandle. `unlisted` is neither branch of `=== 'public'`, so the world ZIP would have silently dropped an unlisted lorebook from a bundle it belongs in, and the Access badge would have painted it with the private styling. **Both bugs come from the same assumption that the field has two values**, which is the more useful thing to carry forward than either bug on its own.

So: the option in two selects, and a sweep of eleven sites. The one that mattered most is the character importer, in all three of its paths — it read `access_level === 'public' ? 'posted' : 'draft'`, so an unlisted companion coming back from Saucepan imported as a **draft** despite being live on the site. That is literally the Site Checklist's mistake in a different file, and it had been sitting there the whole time.

**`has_been_public` finally removed from the last two reads, after checking rather than assuming.** The spec had called it dead code. That was right about the code and loose about the data: 22 records carry `true`. The question that decided it was not "does anything assign it" but **"could it ever have changed an outcome"** — and the answer is no, because all 22 are already `public`, so the `has_been_public ||` arm was always redundant with the arm next to it. Confirmed by running both collection gates over the real data as sets, before and after: identical membership. **A flag that is only ever true when the thing beside it is true cannot be load-bearing, however many records carry it.**

**The collection asymmetry, recorded because it looks like an inconsistency and is not.** Lorebooks are gated on `status`; collections are gated on `access_level !== 'private'`. Collections have no `status` field, but the deeper reason is that **a collection has no companion pulling it in while private** — an invisible collection is genuinely unpublished, whereas an invisible lorebook can be live and feeding the model. That is the whole origin of the session-50 bug, stated as a property rather than an incident.

**`accessBadgeClass` added to the plain-JS block** because the same two-way ternary was written out at four call sites. Four copies of one rule is the exact shape that let the export strip lists drift across four sessions.

**Left alone deliberately:** `collaboration_type` still maps `unlisted` to `private`, now with a comment saying why — it governs contribution rather than visibility, no export of an unlisted lorebook has been seen, and private is the guess that cannot accidentally widen access. One line to change if one turns up. **When the fact is not in the data, the conservative guess plus a comment beats a clever derivation** — same rule as asking Ine, applied where she has no answer either.

## Session 51 continued — the tag verification, and two near-misses

**122 tag ids verified against Saucepan, zero wrong.** Ine offered to run exports; four batches went back and forth over about forty minutes. The result is in the spec. What is worth keeping is how nearly the exercise measured nothing at all.

**Near-miss one: the methodology was unverified for four batches.** The whole premise is that an id appearing in a Saucepan export is a real Saucepan id. That is only true if the site refuses invalid ones. Nobody checked. Two "controls" were included in batch 4 — and both were known-**correct** ids, which test only that the export is faithful, a thing never in doubt. **A positive control cannot detect a permissive system.** The decisive control would have been a known-*wrong* id: send `nudist` and see whether it survives.

It was resolved by Ine screen-recording the tag field instead. **Saucepan's tags are a search box over a fixed list with no custom entry** — type part of a display name, click a chip. An invalid id cannot be entered, so every exported id is canonical and all four batches stand. The methodology was sound; it was sound by luck, and four batches were run before anyone knew it.

**Near-miss two: `posted_at`.** Written up in the spec. Proposed, agreed to by Ine, and killed by her own data: every lorebook has `posted_at`, including the two real drafts. The part worth remembering is *why it was convincing* — the character importer already treats `posted_at` as publication, and that looked like corroboration. **It was the same assumption in a second place, which is not a witness.** The check that killed it took one query against the data file and should have come before the proposal, not after the yes.

Also: the data file read for that check was fifty minutes stale and still showed four lorebooks as `ready` that Ine had since set to `posted`. Re-staged before reporting. That is twice in two sessions that a stale staged copy nearly produced a confident wrong statement, and once — in session 50 — that it destroyed a night of work.

**A real finding came out of it.** The seven wrong ids from session 50 are not random: **the id is the display name plus a qualifier taken from the tag's own description.** "Also known as naturists" → `nudist_naturist`. "Injury to or mutilation of genitalia" → `genital_injury_mutilation`. Seven for seven. So the risky tag is the one whose description introduces a second term, and the description names the missing piece.

That replaced the heuristic the batches were ordered by — "a single short word with no underscore" — which turned out to carry no signal whatever: 122 ids of exactly that shape, all correct. **The ordering was built on the session-50 failures without checking what those failures had in common.** Two of the seven were Character Archetypes, which batches 2 and 3 tested heavily and cleanly; four were Content Warnings and Kinks, which were not sampled until Ine mentioned in passing that content warnings do not count against the 25-tag limit.

**Three times in this session a casual remark of Ine's was worth more than the preceding analysis**: that content warnings are free, that there is no custom tag entry, and that indent only shows on a list. Ask earlier.

**Smaller things confirmed from the same exports:** `collaboration_type` is `private` for an unlisted lorebook, so that guess was right. `has_been_public` *is* sent by Saucepan, so the spec's claim that it is not was wrong — it was still right to remove, for the other reason. An unsaved Saucepan lorebook exports with empty `id`/`author_id` and `chapter_<ts>_<rand>` chapter ids; **that shape was misread as Lorekeeper's own and stated to Ine as fact before being checked.** Lorekeeper contains no `chapter_` string at all. The reliable tell is `author_id`, which Lorekeeper's lorebook model does not have.

### SillyTavern, and a roadmap item that had been watching for the wrong thing

Ine imported Ryōta Mori into a real SillyTavern install and it worked. Top roadmap item since session 45, finally closed — *"i clearly don't know how to play in sillytavern but it worked."*

Checking what it actually proved turned up something better than the result. The roadmap had named two sub-tests, and **both were specified against data Ine does not have.**

`nickname` — **zero of 80 characters have one set.** It cannot be tested with real data and nothing is waiting on it.

The portrait re-encode — the roadmap said to use **a `.avif` or `.jpg` portrait**. She has **none of either**: 119 `.png`, 99 `.webp`, 4 `.gif`. But `.webp` needs exactly the same re-encode, because an ST card is a PNG carrying metadata chunks, and it is the main portrait for **28 of her 80 characters**. So the roadmap was guarding a path her data never takes while leaving the one it takes constantly unmentioned — and Ryōta is all `.png`, so the successful test took the only path needing no re-encode at all.

**The lesson is the same one as the Age tool, pointing the other way.** There the plan assumed a field existed that did not. Here it assumed a file format occurred that does not. **Both were written without looking at what is actually in the data**, and both survived several sessions because the reasoning around them was sound. A sound argument from a wrong fact is the thing that gets through review.

Checking which formats she has took one query. It should have been run when the item was written.

**Closed the same hour.** Ine exported Hijikata Toshizō, whose portraits are *all* `.webp`, and the avatar rendered in SillyTavern alongside his 12 tags, description and first message. The canvas re-encode works against a real import. Gabriel would not have done — he is queued for a rework and has a PNG going in — which is the sort of thing only she knows, and the reason to name several candidates rather than one.

So the roadmap item is fully closed, and the thing that closed it was a format the roadmap never mentioned.

### GitHub device flow

Built and live in one sitting, because the roadmap entry had done the research: the endpoints, the polling rules, the `device_flow_disabled` trap and the no-client-secret design were all written down. **That is what a roadmap entry is for**, and it stands in contrast to the same file's SillyTavern and age-tool entries, which were reasoned without checking the data. The difference is that this one recorded facts about a system that does not change, and those stayed true.

Two things the entry did not have, both found on the registration form:

**A Redirect URI is required** even though device flow never redirects. Registration fails with "Callback URL can't be blank". The repository's own URL goes in and is never used.

**"Expire user access tokens" is ticked by default**, and that one matters. It gives an eight-hour access token plus a refresh token. **Lorekeeper stores one token and has no refresh handling**, so leaving it on would have produced a connection that worked all afternoon and then failed a scheduled run overnight without saying why — the precise failure the whole backup design exists to prevent. Ine turned it off. The constant carries a comment saying refresh must be built in the same change if it is ever turned back on.

**Worth noting as method:** after the id was set, one request to GitHub returned a real user code. That confirmed in a second what would otherwise have been a restart-and-see — and it confirmed her registration too, since a code cannot be issued unless Device Flow is enabled on the app. **A test that exercises the real service beats a test that exercises your model of it**, and for an unauthenticated endpoint it costs nothing. Nothing was approved; the code expired unused.

**It works.** With no token stored, *Connect GitHub* opened the browser, took the code and connected as `yosoyines`, repository still selected.

Between building it and that working there was one wrong turn worth recording, because it will recur. Ine pressed Ctrl+R and got `No handler registered for 'github-device-start'` — **a window reload re-reads `index.html` but leaves the main process running the code it loaded at launch.** So the new button appeared, which made everything look updated, while the IPC handler behind it did not exist in the running process. Correct code was on disk the entire time.

The diagnosis was obvious enough to guess, and guessing would have been wrong practice: **"you didn't restart properly" is what a real bug sounds like when you are not looking.** Checking first that all three handlers really were inside `createGitHubBackup`, at the right indentation, with the client id present, cost one command and meant the restart advice was a conclusion rather than a hope. The first attempt at that check used brace-matching and reported that even the *pre-existing* handler was outside the function — a bad test giving a confident wrong answer, caught only because the result was impossible. Line numbers and indentation settled it.

---

## Session 52 — pills that agree with each other

### The typing lag was mine, and `updChar` is not a setter

Ine: *"it has a VERY long delay to let me edit. Not only scenarios, no editable field."* App-wide, every field, immediately after the field-state pills shipped.

`updChar` builds a full companion export and writes a JSON file to disk over IPC whenever the character has a `companion_folder` — and **all 80 of hers do**. The reason textarea on the pill detail row was bound straight to it, so every keystroke queued an export build plus a disk write, and the backed-up IPC queue slowed every other field in the app. Buffered the same way `MdField` already was: local draft, 700 ms debounce, flush on blur and on switching pills, since switching does not fire blur.

**`charPills` was measured first and cleared** — 0.24 ms for all 80 characters, 0.0011 ms each — before looking anywhere else. The derivation was never the cost; the commit was. Worth the one measurement, because "the new computed thing must be slow" is the obvious wrong answer.

### Rework was grading by occupancy while everything else graded by confirmation

Ine: *"now we have a thing with the rework ones, which, again, are there because they need to be reworked."* Five companions sitting in the Rework list because she put them there, showing up almost entirely green.

Rework ran its own checklist, `reworkChecks`, which ticked any non-empty field. That is the exact occupancy-as-completeness mistake the pills were built to replace, still live in the one panel whose whole purpose is to say "this is not finished". **Two components answering the same question differently is not a disagreement to arbitrate; one of them is simply the older model that was not swept.** Deleted it, and Rework now renders `charPills` like everything else.

All five had no `field_state` at all, so they came out 12–14 amber and 3–4 grey — which is what she asked for in the first place: *"amber for those things that haven't been checked, grey for those fields it doesn't have."*

The gap badge beside each Rework row was rendering `gaps.length` on a number. It had been printing nothing since it was written and nobody had noticed, which is its own small argument for server-rendering a component rather than reading it.

**And the fix was incomplete, which Althaem exposed within the hour.** Rework also skipped any companion carrying `reworked_at` — reworked and exported, therefore done. Althaem had been reworked and exported that afternoon, so when the new link check found its missing `source_url`, the row had already left the panel for good. Ine: *"althaem doesn't have a link, probably should appear in rework with that one missing. Because otherwise? I don't have a way to know."*

**`reworked_at` is a one-time *finished* stamp in a model where gaps appear afterwards** — a new check, a new intro, an unmarked pill, a link never pasted. It is the same mistake as the checklist it sat next to, one layer up: the panel had stopped grading by occupancy and was still *gating* by a proxy. Membership is now simply "posted, with outstanding pills"; `reworked_at` stays on the row as context, answering *why is this back?*, and decides nothing.

**Worth noting what caught it: she did, not the tests.** The suite asserted the five known rows and they were right. Nothing asserted *which companions can never appear*, because the gate was inherited rather than written, and inherited conditions do not get tested — they get carried. The question that would have found it is "what does this filter exclude that the new model would include?", and it was not asked because the filter was not the thing being changed.

The sort flipped in the same fix. Descending by gap count was right when the list could only shrink; now that gaps drive membership, a low count means something changed on a companion already finished, which is news, while fifteen gaps is a known backlog. Descending put the news last, and with the five-row cap that hid Althaem's single missing link behind **Show all** — fixing the invisibility by making it one click less invisible.

### The Saucepan link pill, and the deadlock it nearly created

Her ask: a posted companion with no link should read as incomplete. Straightforward — until the gate.

`charIsComplete` is the **draft → ready** gate, and `ready` means finished and *not yet uploaded*. A Saucepan link does not exist until the upload happens. Adding the link to the gate would have meant no draft could ever be marked ready again: she would need a link to reach `ready`, and `ready` is the state before the posting that produces the link. **The tests caught it, not the reasoning** — the assertion was "a linkless draft can still reach ready", written because the gate was on the list of things the pill touched, and it failed.

Fixed by making the link owed once *posted* — and that fix was itself half wrong, corrected by Ine within the hour: *"if I mark it ready, it is because I have already exported it to SP, so it does have a link. It's just ready to schedule."* Her data had been saying so all along — **all ten `ready` companions carry a link, all sixteen drafts carry none** — and the query that would have shown it was one line, run in the same session for a different purpose.

So the spec's gloss of `ready` as "finished but not uploaded" was too strong: the upload has happened, the scheduling has not. **Only `draft` is exempt**, and the draft → ready gate now warns on a missing link, which is correct rather than obstructive — the modal is a warning with a *Set ready anyway* button, and by her account the link is in hand by then.

**Worth sitting with**, because it is a near-miss of a familiar kind: the deadlock reasoning was sound, the hazard was real, and the premise under it — what `ready` means to her — came from the spec rather than from her or from the data. The spec was written by Claude in an earlier session. **A fact that originated as an inference does not become evidence by being written down.**

This is also the first **auto-green** check — green without her click — and the exception needed a stated reason rather than a convenience. Green is her click everywhere else because a template can fill a prose field with placeholder text and no machine can tell. A link cannot be placeholder-filled: it either parses as `https://saucepan.ai/companion/<uuid>` or it does not, and that is the whole fact. One predicate, `pillDone`, now backs every count, filter and gate, so a second auto check will not need a second sweep.

### `field_state` had been leaking to Saucepan since the session before

Found while auditing which character keys survive `buildCompanionExport`: **63 companions were exporting `field_state`**, an app-only field, because adding it two steps earlier did not come with the matching strip. The spec's own rule — *adding an app-only field means adding it to the strip list in the same edit* — was written down and then not followed by the person who wrote it down.

The audit that found it took one query: list every key present on any character, subtract the destructured strip list, read what is left. **That query should run whenever a field is added to the character model**, and it is cheap enough to run unprompted.

The importer was fine, and fine *by construction*: it is an `Object.assign` over named keys, so a field it has never heard of survives on the existing record. Allowlist importers, denylist exporters — the asymmetry paid off in the direction the spec predicts.

### UUID boxes: what the data said, against what the standard says

Ine: *"portrait uuid should highlight when it is a wrong paste, like it should have x amount of characters"* — she sometimes pastes the whole companion URL, notices, then runs it through the Tools extractor.

Checked all **323 image ids** in her data before writing the validator. Every one is 36 characters, lowercase hex, 8-4-4-4-12. The version nibble is `4` throughout — but the variant nibble is **not** RFC 4122-constrained: 0 through f all occur. **A validator written from the standard rather than from her data would have rejected about a quarter of her real ids on load.** Shape only, therefore.

Since the extractor already existed, the box now calls it: paste a URL and the id is kept, the rest dropped. A paste with no UUID, or with two different ones, is handed back untouched and outlined red. The trip to the Tools panel is gone rather than merely flagged.

One trap avoided by reading first: `UUID_RE` already existed further down block 1 and is `/g`. `.test()` on a `/g` regex carries `lastIndex` and alternates true/false on the same string. A separate anchored, flagless regex for testing, and a test asserting `uuidClean` gives the same answer twice in a row.

### Method note

Two of this session's four items were specified correctly and still wrong in a way only execution revealed — the draft gate, and the variant nibble. Both were caught by tests written against her real data file rather than against fixtures. **The fixture would have been built from the same wrong assumption as the code.**

### The Tropes tool, built from four answers

Ine's trope list — 281 entries she had been keeping in a file — arrived with the message cut off mid-sentence: *"all the tropes I have saved, can be different tools:"*. Rather than ask what came after the colon, three checks first, two of which changed the build.

**The app already had the shape.** `PersonalityTool` is a four-section roller with per-section Roll, Roll all, and Copy. Her four sections drop into it unchanged. **Proposing a new pattern when the codebase already contains the right one is how an app gets two ways to do everything.**

**The overlap was worth measuring before proposing a merge.** Against the existing 99-entry `GLOBAL_PLOT_ARCHETYPES`, only six of her 281 collide. So the lists are genuinely separate material, and the obvious-sounding "fold these into the plot pool" would have been wrong.

Four questions, four answers, no argument: one button not four; roll, not browse (*"I don't usually go looking for a specific trope"*); public repo is fine; keep it data-driven; and no, tropes do not attach to companions — *"I like deciding what goes with which companion."*

Two things worth recording from the build itself.

**The component went into block 2 first**, next to its `PersonalityTool` sibling, which is the full block at 72% of the Babel ceiling. Moved to block 4 before committing. Script blocks share one global scope and block 4 runs before the first render, so a component can live anywhere and be dispatched from anywhere — **"put it beside the similar thing" and "put it where there is room" conflict, and room wins.** Block 2 grew 0.4 KB in the end: the registry entry and the dispatch line, which do have to live there.

**A probabilistic function cannot carry an absolute assertion.** `rollDistinct` first re-rolled up to twelve times to avoid repeating the previous entry, and the test asserting a two-entry pool always flips failed — correctly, at odds of about one in eight thousand per trial. The fix was not to loosen the test but to make the function exact: filter the current value out and pick from the remainder. **The test was right and the implementation was approximate**, which is the useful direction for that disagreement to resolve.

## Session 53 — verifying Saucepan directly, and three corrections

**Dec 4**

**The premise changed: Claude could see Saucepan this session.** Ine supplied an alt account (@y0y0, display name Adrian) and a browser, which turns most of the "ask Ine, do not infer" rule into "go and look" for site *behaviour* — though not for what a field means to her, which is still hers. Three items that had sat unverified in the Saucepan engine reference closed in one pass, and two things this spec asserted turned out to be wrong.

**`posted_at` is a creation stamp, proven rather than argued.** A companion was created on the alt as `private`, `has_been_public: false`, and never made public. Its `posted_at` came back set **68 microseconds after `created_at`**, and a later save moved `updated_at` while leaving `posted_at` alone. Session 51 had already killed the lorebook version of this idea using Ine's own data; this is the same fact observed at the source, and it makes the character importer's posted-date derivation unsound rather than suspicious. Written up at the Posted date bullet. **The remaining question is not technical** — whether it matters depends on whether Ine creates companions on the site at publish time, which is hers to answer.

**Scenario access exists now, and session 48 was right to leave the door open.** That entry concluded the follower-only flag was not in the export, and closed with *unless a future export actually carries one*. It does: `starting_scenarios[].access_level`, verified as `public` and `followers` against a real export, with `collaborators` and `private` left unverified on purpose rather than guessed from the menu. Two platform validation rules surfaced while testing it, both previously unrecorded: at least one scenario must be public, and a public scenario must contain more characters than a follower-only one.

**The instruction attached to that entry had inverted.** Session 48 said that if a follower-only field were ever added it must be *stripped* from inside the scenario objects on export. That was correct for a Lorekeeper-only mirror. It is now a real site field, so it must be preserved — and already is, because scenarios pass through whole. **An instruction written for a hypothetical can be exactly backwards once the hypothetical arrives**, and it will still read as authoritative.

**The documented `git add` list was dropping files.** 8 paths named, 17 tracked. `lorekeeper-sessions.md` was among the missing, so a session updating the log would have committed the spec, silently dropped the log, and shown a clean `git status`. Found by running `git ls-files` rather than by reading the list, which is the same move as counting the array instead of reading the sentence.

**Process, and a repeat worth naming.** The first pass through this file was done by grepping for `posted_at`, then `starting_scenarios`, then the toolbar — which is the thing Read Before Building explicitly warns against, and Ine stopped it. Working Files is listed as the section to read first and was read last. Session 50 opens with the same shape: reading a stale copy first and quoting wrong line numbers all morning. **Grepping finds the answer and misses the boundaries**, and the boundaries are the part that matters when the next step is writing to her disk.

**One claim was withdrawn before it reached this file.** The scenario `access_level` finding was first reported as "this probably reopens the follower-only question" on the strength of the field's *name*. That is the exact pattern session 50 names three times — reaching for a field to stand in for a fact nobody recorded, wrong every time. The difference here was that it could be settled in four minutes on the alt instead of reasoned about, so it was. **Having access to the system removes the excuse for the inference, not just the inference.**

**Also recorded in the Saucepan engine reference** (project doc, not this repo): `On (Free)` playbook conditionals cost zero credits, confirmed twice over — balance unchanged and a per-message receipt reading `creditCosts.total: 0.0`; an empty `actions: []` LLM-conditional fallback is legal and is a true no-op, which removes the need for a Luau script purely to stop a notebook variable being clobbered; and starting scenarios render **Document-flavour** markdown — headings, lists, blockquotes, rules, small text and centring all work, only links stay literal. That last one corrects advice in the reference that was wrong in the opposite direction, and it means Lorekeeper's markup toolbar offering H1–H3 and lists on scenario fields is correct as built.

---

## Session 54 — a push rejection with eight sessions behind it

**Dec 5.** Ine pasted session 53's transcript and asked two things: why couldn't it push, and why did it want to commit four files that already exist.

**The push refusal was not her account.** Session 52 pushed to the same repo four times five days earlier. A session attaches a repo as either `read` or `push`; session 53 asked for `read`, which for a public repo attaches no credentials at all and merely proxies reads, then asked for `push` afterwards and was refused. Whether the refusal was the backend declining to upgrade an attached repo mid-session or something else is unknown and was left unknown rather than guessed. **Attach with `push` from the start if the session will commit.**

**The four files were right, and so was session 53's reading of why.** `create mode` means new to *that index*, not new to the world; all four were on her disk and in the remote, and her branch was simply eight sessions behind. Session 53 said exactly that.

**This session overruled it with a fabricated event, and nearly made it permanent.** The claim was that the remote's history had been restarted on 28 November — root commit `eb9ca29`, 44 commits, nothing older, histories unrelated — so a `git pull` would refuse rather than conflict. It was written into the spec and this log as established fact and pushed before anyone questioned it.

**`eb9ca29` is a shallow boundary, not a root.** `add_repo` clones with a depth limit. `git log` stops at the boundary, `git rev-list --max-parents=0` reports it as a root because its parent is absent, and `git show --diff-filter=A` says every file was added there for the same reason. One command would have settled it: `git rev-parse --is-shallow-repository` returns **true**, and `.git/shallow` names `eb9ca29` outright. Neither was run.

**The disproof was also in Ine's own terminal, and was read past.** Her fetch printed `fc60c58..405c127` — and **two dots is the fast-forward form.** Unrelated histories print `[new branch]`, or a forced update with three. The whole answer was in one character of punctuation, on screen, in the output being used to confirm the opposite.

**This is the house failure mode wearing different clothes.** *A field standing in for a fact nobody recorded* — "the oldest commit I can see" taken for "the root commit", the same shape as `posted_at` for a publication date, `access_level` for publication, and non-emptiness for doneness. The spec warns about it in three places. What is new, and worse, is that **it was used to overturn a correct answer**: the reviewing session had the right diagnosis and this one talked it out of it with more evidence and worse evidence. Confidence scaled with the amount of investigation, not with its soundness, and four tool calls on a shallow clone felt more conclusive than session 53's single correct inference.

**Everything in the correction that was not the fabrication still stands** — three writers, content match is not history match, the start-of-session check. Those were sound and were reached by a different route. Only the history claim was invented, and the spec now carries the shallow-clone trap in its place.

**Its measurement was correct and was re-checked rather than taken on trust.** Hashing all 17 tracked files on her disk against the remote: 15 identical, 2 differing, both of them documents session 53 had edited that night, nothing missing. So `reset --soft` was the right call. One thing added to it: **tag the old HEAD first.** Abandoning an unrelated history is not fast-forwarding along a shared one, and the reflog expires in thirty days.

**The structural cause, now in the spec as *Three writers, one repo*.** A session advances the remote from its container clone and advances her working tree through the bridge, and neither touches her local `.git`. Her files are correct, her `git status` is clean, and her HEAD drifts further behind every session with no symptom until a push is rejected. Session 53's closing observation is the right one and is now written down: **content match is not history match**, and the spec's "verify the repo matches `I:\Lorekeeper`" had been read as the former for weeks.

**Two stale claims fixed while in there.** The Working Files bullet still promised project mirrors of `index.html`, `main.js`, `preload.js` and `package.json` as a fallback — retired in session 51. A bullet that tells a future session to maintain files that no longer exist is the same failure as the stale `git add` list session 53 found the day before: **the documentation of a process rots faster than the process**, and both were found by checking the claim against the system rather than by reading the sentence.

**A false claim reached this file and had to be pulled back out, same weekend.** The housekeeping pass recorded that `audit-app.md` and `audit-spec.md` were "neither tracked nor ignored" and sitting one `git add .` away from publication, and wrote that into the `git status` invariant here and into the roadmap as a task. **Both are ignored, on `.gitignore` lines 11 and 12, and have been.** The claim came from seeing them on disk, not seeing them in `git ls-files`, and concluding the third thing without checking it. `git check-ignore -v audit-app.md audit-spec.md` answers it in one command and was not run until Ine acted on the bad advice and said to ignore them — at which point they already were.

**The rule it breaks is already in Working Method**, which makes it worth recording rather than quietly reverting: *read the handler before trusting the row that describes it.* On-disk plus untracked does not imply unignored; `.gitignore` is a third state and the only way to read it is to ask git. The same session had already corrected two other inferences of the same shape — a field name standing in for the follower-only flag, and a shallow clone's boundary read as a history rewrite — and still produced a third. **Three in one session is not three mistakes, it is one habit**: reaching for the conclusion that fits when a one-command check is available.

Noticed in passing and left alone: `.gitignore` carries `Timelines/` twice. Harmless, and not worth a commit of its own.

## Session 54 — three fixes, and a check that had been lying in two directions

**Dec 8**

**Gallery-only portraits were exporting a prompt the site forbids.** Ine's restore failed on
Saucepan with `portraits.0.description: Gallery-only portraits cannot have a prompt`, twice
over. `buildCompanionExport` stripped only `data` and `relPath` from each portrait, so
`description` went out regardless. `description` **is** the prompt the site reads when
choosing an image mid-chat, and a gallery-only image is never chosen that way, so the field
is meaningless there and sending it is an error. Now deleted for gallery-only portraits,
locally preserved so un-ticking the flag sends it again.

**The UI had been pushing her into that error.** The portrait prompt field carried the
placeholder *"Description (required by site)"* and an **amber** border while empty — a nag to
fill in the exact field that breaks the restore when Gallery only is on. It now reads
*"Prompt — not sent while Gallery only is on"*, drops the amber, dims, and explains itself in
a tooltip. **A field that tells you it is required by the site, in the one case where the
site forbids it, is worse than an unlabelled field.**

**The `saucepan link` auto-green was wrong in two directions at once.** Ine: *"created a new
character, and saucepan link went verified automatically?"* — a draft with an empty link
field showing a green tick. The test read `c.status === 'draft' || isSaucepanLink(...)`.

- Expressing *"not owed on a draft"* through the **auto-green** channel expresses it as
  *finished*, because finished is the only thing that channel can say. Session 52 decided
  **when** the link is owed. It never decided that not-owed should read as done.
- The same branch silently disabled the gate it was supposed to enable. `charIsComplete()`
  runs against the **current** status, so on a `draft -> ready` change the exemption fired at
  precisely the moment the gate was meant to object. The draft → ready warning the spec
  promised **could never appear** — it only ever worked `ready -> posted`.

The fix is deleting the branch. Measured against her data before shipping: 15 of 16 drafts
gain one grey pill, the sixteenth carries a link and stays green, no non-draft changes, 63 of
82 auto-green. **A comment asserting behaviour is not evidence of behaviour** — this one had
described a warning that the code it sat above made impossible, and it survived two sessions
of people reading it, including the session that wrote it.

**`ChapterChip` now uses `estimateTokens`.** Recorded as found-not-fixed on 5 December;
closed here. The reasoning is restated at the call site rather than living 150 lines away in
the one place that already obeyed it.

**Verification.** `compile-check` clean on all four blocks, block 2 at 72% of ceiling. Both
changed predicates were lifted out of `index.html` by regex and run against the real
`lorekeeper-data.json`: 2 gallery-only portraits stripped and 218 ordinary ones untouched;
exactly 15 pills change and every one is a draft with no link. **Compiling is not testing,
and neither is reasoning about a diff.**

**Documentation.** The hashing bullet in Working Files gained the CRLF caveat — `core.autocrlf`
rewrites checkouts, so a raw SHA-256 against a container copy differs on byte count alone the
moment git touches a file. Measured 5 December: spec 2,392 bytes larger with exactly 2,392 CR
characters, sessions log 960 and 960. A write verified straight after Claude writes it is
still sound; it is a hash taken **after a pull** that reads a false failure. `.gitignore` also
carried `Timelines/` twice, now once.

**Find and replace reached lorebook matches but could not show them.** Ine: clicking a chip
on a character jumps to the match; on a lorebook it changed tab and then appeared to do
nothing, leaving her to open the chapter by hand and then step through next/prev to find the
word again.

`FindBar.go()` called `setTab(field.tab)` and then, 60ms later, looked for a `textarea` whose
`.value` equalled the field text. For characters and collections every target is mounted on
its tab, so that worked. **The lorebook chapters tab mounts one chapter at a time**, so the
matched chapter's textarea did not exist, the lookup returned null, and `go()` returned
silently — no focus, no selection, no scroll, and no error either.

Two changes. `FindBar` takes an optional `onGo(field)`, called right after `setTab`, and the
lorebook page passes one that sets `chapterIdx` from `write.idx`; characters and collections
pass none and are untouched. And the element lookup now retries three times with a widening
delay instead of giving up after one frame, since the textarea cannot exist until after the
chapter switch has rendered.

Verified against the real **Book of Yokai**, 594 chapters: `loreFindFields` builds 595
descriptors, a word occurring in exactly one chapter resolves to `{kind:"chapter", idx:593}`,
`onGo` selects 593, and the short-description field leaves the chapter index alone. The DOM
timing is the part a fixture cannot prove — that one needs Ine's eyes.

**Noticed, not changed:** on a book that size a common search term produces a chip per
matching chapter, which could be hundreds. Pre-existing, and not worth touching without Ine
saying it bothers her.

## Session 55 — a delivery that never happened, and a rule that was wrong

**Dec 9**

### Shipped to git, not to disk

Ine restarted Lorekeeper and the saucepan-link pill was still auto-green on a brand new
draft. Nothing was wrong with the fix: all four edits had been committed and pushed and none
of them had been written to `I:\Lorekeeper`. The closing message told her to `git pull`,
which is the one step of the four in **What Claude keeps current** that is not Claude's to
delegate — disk is item 2 and it is unconditional. Her clone sat at `faf58d8`, one commit
behind the pair, so the running app was the pre-fix file and the restart proved nothing.

Written back and hash-verified afterwards: `src/index.html`, `lorekeeper-master-spec.md`,
`lorekeeper-sessions.md`, `.gitignore`. Two things to carry forward. **A commit is not a
delivery** — the file Ine runs is the file on her disk, and git is a record of what should be
there, not evidence that it is. And **"restart the app" and "pull then restart" are different
instructions**, so a fix report that asks for the second has already conceded that disk was
skipped; writing the files is less work than writing the sentence.

Also worth noting for future hash checks: `index.html` on her disk is **LF**, while the two
markdown documents are **CRLF** (2,392 and 960 CR lines, the same counts measured on
5 December). Both normalise identically; only the raw byte hashes differ. Files Claude writes
land as written and can be hashed raw — it is git touching them afterwards that converts.

### The chunking rule was incomplete, and the linter numbers were wrong

The roadmap's linter entry carried one precondition: check the simulated chunk counts against
Saucepan's own **Chunks** view before building anything, because a wrong rule would make the
linter confidently wrong. The check ran on the alt account, two probes on the throwaway draft
slot, each construct isolated on its own line. **The precondition fired.**

Saucepan documents the rule as *double newlines, or a `---` divider; `<br>` is ignored*. True,
and incomplete in three ways, all of which inflate a chunk count:

| Construct | What the simulator did | What Saucepan does |
|---|---|---|
| a line of spaces or tabs | split | **does not split** — the whitespace stays in the chunk |
| `<br>` alone between blank lines | emitted a chunk containing `<br>` | **emits nothing** — the block empties and is dropped |
| `***`, `___`, `- - -`, `--` | left in place | **removed**, and none of them split |
| `---`, `----` | split | splits, and the line itself is removed |

Also measured, and not in the documentation: **every chunk is prefixed with `[Chapter title]: `
and the prefix counts toward the chunk's tokens.** A long chapter name is paid once per chunk
in that chapter.

Recomputing all 36 books with the corrected rule moved the library from 12,581 chunks to
**12,277**, and reversed the headline finding. The entry had said The Concordance was 60%
fragmented with a three-character minimum chunk; it is **13% and 110 characters**. Those
three-character chunks were whitespace-only lines and stray `<br>` tags. What is real is at
the other end — **533 chunks over 800 characters, 251 of them in Ashenfall Escape** — which is
the failure the guide actually warns about, since an oversized chunk can be dropped from the
context entirely.

Two things worth keeping from this:

**The precondition was written by a session that could not check it, and it paid for itself.**
It named the exact test, said why the answer mattered, and was specific enough that a later
session could run it in minutes. That is the shape of a good roadmap caveat.

**A documented rule is not a verified rule.** The three gaps were not contradictions of
Saucepan's documentation — they were cases it never mentioned, and a simulator has to decide
something about each one. Every decision made in the absence of the facts went the same
direction, which is how a 29% figure became 15%. Note also that one claim in the engine
reference was flatly false: it said chunk counts are public metadata on a lorebook page. They
are not. A public page shows **Chapters** and **Words**; chunk counts exist only in the
editor, which means only for the owner.

The engine reference §16, §22 and §23 are rewritten against the probes; the roadmap entry is
rebuilt on the corrected numbers and is now ready to build from.

### The chunk linter, built

Ine dropped the long-chapter-title check — her call, and it was the weakest of the five — and
asked the question the design turned on: **can it correct, or only flag?**

Both, and the split is the design. Two findings are mechanical and get a button; two are
editorial and only flag. A paragraph break with a space in it is never intentional, so
stripping the space is unambiguous. Where an oversized chunk should break is a judgement, and
a wrong split yields two chunks that each fail to stand alone, which is worse than the one
chunk that was merely too long. A linter that offered to split prose would be solving the
easy half of the problem and creating the hard half.

**The whitespace finding turned out to be the oversized finding.** 141 stray lines sit in 22
chapters of four books, and the chunks containing them are oversized *because* the break
failed. Stripping them:

| Book | chunks | median | over 800 |
|---|---|---|---|
| Vharuun and Ustheron | 20 → **75** | 1,328 → **263** | 12 → **0** |
| Shinsengumi Characters | 66 → 122 | 268 → 267 | 8 → **0** |
| The Sanctuary | 38 → 67 | 466 → 299 | 9 → **1** |
| Shinsengumi World | 100 → 101 | 363 → 362 | 4 → 4 |

Vharuun and Ustheron was running at **one chunk per chapter** with a median of 1,328
characters. Twenty chunks for a whole book, every one of them too big to be retrieved
reliably. Nothing in the editor would have shown her that, which is the argument for the tab
in one line.

**A real bug, caught by the live probe rather than by review.** The first implementation
removed a non-splitting rule line (`***`, `___`, `--`) by replacing it with an empty string —
which leaves an *empty line* behind, and an empty line is a boundary. So removing a construct
that must not split created the split it was supposed not to make. The site returned 2 chunks
for the divider probe where the code returned 6. `LORE_FAKEHR_RE` now consumes its own
newline. **The probe transcripts were kept and run as fixtures precisely so this class of
error cannot survive**, and it is the second time in two sessions that a chunking assumption
has been wrong in the direction of more chunks.

Fixing that then broke it the other way for one round: dropping `$` for `\n?` removed the
end-of-line anchor, so `-{2}` began matching the first two characters of any line starting
with a dash, and the library went from 0 fake rules to 626. `(?:\n|$)` keeps both properties.
Worth recording because both errors compiled, both looked right, and only the fixture caught
either.

**Verification, since there is no test environment.** The pure functions were lifted out of
`index.html` by string slicing and run against the real data file: both live probe
transcripts reproduce the site's chunk counts exactly (5 and 2), the library figures match
the measurements, and the whitespace fix is non-destructive across all 36 books — every
non-blank line survives byte-identical and in order, and only those 22 chapters change. The
panel was then server-rendered against The Sanctuary, Ashenfall Escape, Book of Yokai and
Roulette rules, plus an empty book and a clean one. `compile-check` passes; block 3 went 43%
to 45%, block 1 71% to 72%.

**Not verified, and it cannot be from here:** that the tab looks right and the Fix buttons
behave in the running app. That needs Ine's machine, which was offline when this was built.

### Update from JSON could not recognise her own companions

Ine exported Harrison from Saucepan, pressed **Update from JSON** on the Harrison already in
Lorekeeper, and got the *Assign Character to World* dialog — the app offering to create a
second Harrison.

The ids differ. Local `83f63ece…`, Saucepan `2aa380d1…`. Not a bug in either record:
**a companion built in Lorekeeper gets a local uuid and Saucepan assigns its own on upload**,
so the two diverge permanently from that moment. The importer matched on `id` alone.

Measured before writing anything, per the rule this file keeps earning: of her 82 characters,
**46 carry a link whose uuid equals the local id** (imported *from* the site, so they agree),
**17 differ**, and 19 have no link. The 17 are every companion she authored here and then
posted — the ones she is most likely to re-import. So this was not an edge case, it was
roughly a fifth of her library, and it had presumably been failing quietly for months because
the failure *looks* like the app not recognising the file rather than like a bug.

`source_url` already held the mapping. `findCharForImport()` now tries local id, then the
uuid in the link, then nothing. **Not name** — two characters can share one and a wrong match
overwrites the wrong card. Failing both, it falls back to the character whose page the button
was pressed on, guarded by `page==='char'` because *Update from JSON* also exists on the
Import/Export page, where `selectedChar` is whatever was opened last.

**The half that would have been easy to miss.** `updateCharFromJSON` looked `obj.id` up
again and returned silently when it found nothing. Fixing only the detection would have
produced a confirm dialog naming the right character and a button that did nothing, which is
a worse failure than the duplicate — it looks like success. `updateLoreFromJSON` already took
a `hint` for exactly this reason; the character one now does too. **Detection and merge have
to agree on the target, or a new matching rule is dead in precisely the cases it was added
for.**

**Noticed, measured, not changed:** collections have the same id-only matching and no
`source_url` to fix it with.

Verified against her data and both Harrison files: each resolves to the same local record,
all 82 characters resolve by their own id, 63 by their link, no two characters share a link,
and neither an unknown uuid nor an empty string matches anything. `compile-check` passes.

### Saucepan wins, except on the only copy of the file

Ine's answer on the dropped fields was immediate: *"Temp and offset should be matching
saucepan, I rarely import back, so SP should be authoritative."* And on the picture: *"if
both portrait ids match, it shouldn't drop the picture."* So the merge now takes
`temperature_offset_percentage`, `image`, `image_crop_*` and the whole
`companion_profile_banner_*` group from the file.

**Making that reachable exposed something worse than the bug it fixed.** The merge line was
`portraits: obj.portraits || existing.portraits` — a wholesale replacement. Lorekeeper stores
`relPath` beside every site image id, the file under `Companions/`, and Saucepan has no such
field. Measured before writing anything: **80 of 82 profile images and 218 of 220 portraits
carry one.** So Update from JSON would have erased nearly every local image reference in the
library.

It had been sitting there harmlessly because the matching was broken — the function could
not find the character, so the merge never ran on a site file. **Fixing the detection made a
latent data-loss bug reachable, in the same change, for the 17 characters the fix was for.**
That is worth saying plainly: a correctness fix can arm something downstream that was only
safe because the path was dead. The spec's rule covers the shape of it — *audit the importers
first* — but not this version of it, where the importer was already wrong and only the
unreachability was holding.

`mergeSiteImage()` and `mergeSitePortraits()` take the site's values and carry the local path
across **only when the image id is unchanged**, which is exactly Ine's rule. A changed id
means the local file is a copy of the old picture, and keeping its path would show the wrong
image under the right id — worse than showing none.

**Two rounds to get the portrait matching right, both caught by fixtures.** Matching on
`image.id` alone lost 25 of 218 paths: 9 portraits have a local file and no site id at all,
and 16 share an id with another portrait on the same character, where a last-write-wins map
hands both slots the same file. Adding a name fallback fixed those and immediately broke the
important case — a portrait whose id had genuinely changed matched by name and kept its stale
file, which is the precise failure the id rule exists to prevent. **The name is a tie-breaker
within an id, never a substitute for one.** Final: id+name, then id alone; name-only is
reserved for incoming portraits that carry no id.

Verified by simulating a site backup from her own data — every local-only key stripped — and
merging it back: **218 of 218 portrait paths and 80 of 80 profile image paths survive**, and a
deliberately changed image id drops its stale path and nothing else.

### The tags pill called three tags empty

Reported on Laurent: three tags on the card, and the Progress panel counting the tags pill
among the empties.

`["tags", c => (c.tags||[]).length >= 5]` — **the only threshold in a list of fourteen
presence tests.** Every other check asks whether there is anything there; this one asked
whether there was enough. `pillState` has no state for "present but short of a target", so
it fell to grey, and grey is labelled *empty*. Five characters were in it, all drafts she is
part-way through tagging: Arjun, Nagisa, Darkath, Aidan and Laurent.

**The threshold was doing the green click's job.** The whole point of the third state is that
a machine cannot tell a finished field from a filled one, so `filled` means "there is
content" and Ine says when it is done. A tag count is no different from a description: five
bad tags are worse than three good ones, and only she knows which she has. Now
`length > 0`, and the five move grey → amber while the five with genuinely no tags stay grey.

**Nothing was gated on it, which is worth stating because it looks like it should have
been.** `charIsComplete` is `charPills(c).every(pillDone)` — her clicks and nothing else — so
the number never blocked a draft from going ready. It only chose a colour, and chose it
wrongly. No rationale for the 5 survives in the spec, the sessions log or the reachable git
history.

If a tag-count floor is ever wanted it belongs in the posting warning, where it can say what
it means, not in a state whose other two values are "empty" and "has content".

## Session 56 — a selector and a sort

**Dec 14**

Two things from Ine's own use, both small, neither hiding anything.

### Persona pronouns

A free-text box she was typing the same three strings into. Now a select —
he/him · she/her · they/them — with *Custom…* revealing the old input.

Three decisions worth keeping. **The stored value stays a display string**, because the
persona card, Quick Info and the Export MD sheet all print it verbatim; a key would have
meant a lookup in three more places and a migration of eleven records to gain nothing. **The
presets are `ST_PRONOUNS`**, the set the SillyTavern exporter already resolves, so the
dropdown cannot offer something the export path has no words for. **Custom is not
decoration** — a preset list is a convenience and must not quietly become a restriction. A
value that is not one of the three, including a differently-cased `He/Him`, opens in Custom
with its text intact rather than being normalised behind her back.

Server-rendered in all six states: each preset, empty, a neopronoun, and the legacy casing.

### Characters page sort

She said the list "orders itself by release or creation date". It does not order itself by
anything — there was no sort, and the page rendered the stored array. **The first 79 records
are in an old alphabetical order and everything since has been appended**, so the top looks
alphabetical and the bottom looks chronological, which is a very reasonable thing to read as
a date sort. Worth noting as a small lesson in its own right: *a list with no ordering rule
still looks like it has one*, and the shape it suggests will be wrong.

Four modes — Name, Date added, Last updated, Release date. Name is the default so the page
does not rearrange itself the first time she opens it.

**String comparison, never `new Date()`.** The three date fields do not share a format:
`created_at` is `2026-02-07 02:39:28.171267 +00:00:00`, `updated_at` is
`2026-06-23T04:10:43.658Z`, `posted_dates[0]` is `2026-02-07`. Each is internally consistent
and big-endian, so a string compare is both correct and the only safe option given the rule
against parsing dates in this codebase.

**Undated records sort last.** 28 characters have no release date, and an empty string would
have floated every one of them to the top of a newest-first list — a sort that opens on
twenty-eight blanks looks broken even though it is technically ordered. Ties fall back to
name.

Fixture-tested against all 84 characters: no records lost or duplicated in any mode, the
undated are parked at the end in all three date modes, newest-first holds strictly, and the
stored array is not reordered.

### Direction toggle

Added the same evening. `rev` means *the opposite of the mode's natural direction* rather
than "descending", so one flag covers both a name and a date and the button can say "Z–A"
or "Oldest first" depending on what is selected.

**The one decision in it: reversal is done inside the comparator, never with `.reverse()`
on the sorted array.** Reversing the array would carry the 28 undated characters from the
bottom to the top, and a release-date sort that opens on twenty-eight blanks looks broken
whichever way it points. Only the comparison between two real dates turns around — *has no
date* is not a value to be ordered among the others, in either direction.

Tested in all eight combinations: nothing lost or duplicated, each direction strictly
ordered, the undated a single trailing run in both, and reversing twice returns the
original ordering exactly.

**A test that failed for the wrong reason, worth recording.** The name check compared
lowercased strings with `<=` while the comparator uses `localeCompare` with
`sensitivity: 'base'`, and the two disagree on accented names — Sōtarō and Kōhei. The
output was visibly correct (Adam → Zhen Yen, and the reverse) while the assertion said
otherwise. **A fixture has to use the same collation as the code it is checking**, or it
tests its own assumptions instead.

### Declined, and rightly

The library-wide tag fallback offered last session. Ine: *"not really, for example for
laurent some tags wouldn't apply."* Her own most-used tags are her most-used across a
library that is mostly one kind of bot, so for a character outside that pattern the
suggestions would be confidently irrelevant — which is worse than an empty box, because an
empty box does not propose anything. **The world-scoped suggester is empty on a new world by
design, and that is honest.** Not to be re-proposed.

## Session 57 — the same thing in two places, twice

**Dec 30**

Ine, two weeks after session 56: *"I created a persona yesterday and it doesn't show a
selector for genders? also can't sort them. I do see the characters filtering completely
not stylized tho."* Three reports, three distinct failures, and two of them are the same
failure wearing different clothes.

### The pronoun selector shipped to one of the two places it lives

**Pronouns are edited in `PersonaProfileTab` and again in the `new-persona` modal.** Session
56 changed the tab and never touched the modal, so the selector was invisible at exactly the
moment she wanted it — creating a persona. She reported it as not having shipped, and from
where she was standing that was accurate.

Nothing clever caused this. The field was found by grepping for `pronouns`, the first hit
that looked like an editor was changed, and the modal three thousand lines further down was
never considered. **A grep that finds the thing you are looking for stops you wondering
whether there is a second one** — which is the project's own warning about grepping instead
of reading, arriving in a new costume.

Both render `PersonaPronouns` now. The modal keeps its draft in `form` rather than a record,
so it passes a shim that adapts the `updP(fn)` contract to `f(key, value)`. Spec records
that the character, lorebook and collection creation modals are separate from their detail
pages in the same way.

### Then the sort was nearly duplicated the same way

Personas needed the comparator that Characters already had. Copying it would have been the
second instance of this exact mistake inside one week, so `sortChars` and `sortPersonas` are
both one-line wrappers around `sortRecords(list, mode, rev, keyOf)`.

**Two modes for personas, not four, and that was measured rather than assumed.** All
thirteen carry `created_at`; **none carries `updated_at`**, and a persona never goes to
Saucepan so there is no posted date. Name and Date added are the only two that could ever
order the records differently.

### The unstyled select was mine, and the reasoning that produced it was sound

Session 56 chose a bare `<select>` over a third custom dropdown and said why: the dropdown
beside it is custom because a *filter* must look active when set, and a sort is always set.
That argument is still right. What it missed is that **selects in this app are styled only
inside `.field-block` and `.form-group`**, so a select anywhere else renders as the Windows
widget — a white box in a dark toolbar.

Worth keeping because the failure mode is specific: **a decision can be correct about the
thing it is deciding and still wrong because of a fact it never considered.** The choice
between native and custom was right; the question of whether native would *look* right was
never asked. `.sort-select` now carries `.btn`'s metrics, and styles `option` as well, since
the open list stays light otherwise.

### And the delivery failed again

All three fixes sat finished in the working copy and never reached `I:\Lorekeeper`. Ine
restarted into a build that had none of them. **This is the third time** — session 54 pushed
to git without writing disk, session 55 built the linter while her machine was offline and
left it in GitHub, and now this. The rule has been right in the project instructions the
whole time; the gap is that nothing checks it. The only durable version of *disk first* is
to stage, write and hash-verify in the same breath as the edit, not as a step at the end
that an interruption can swallow.

## Session 58 — archive a persona

**Dec 31**

Ine: *"Saucepan does not have this function, you can create folders for personas and
categorize them. However, I would like a functionality in lorekeeper that would achieve the
function i use the folder for in sp, which is archive a persona. Like, I'm not playing with
gabriel or Ren anymore, but I haven't deleted them."*

**The request names the feature and the request names the shape, and they are different
things.** She described folders because that is the tool Saucepan gave her, then said
plainly what she uses it for. Building folders would have been building the workaround
instead of the thing — a hierarchy to maintain, a picker to put personas into, an empty
state per folder, all for a need with exactly two states. A flag, a toggle and a chip is
the whole feature.

`archived: true`, and the key is **deleted** rather than set to `false` on the way back.
Absent is the normal state for thirteen of thirteen records, and `archived: false` on every
persona would be a key describing the condition of none of them. `isPersonaArchived()`
resolves against the live record first and falls back to the object handed in, so a stale
prop cannot leave the topbar offering Archive on something already archived.

Nothing strips the field and nothing should: a persona never goes to Saucepan, and the
per-persona backup is a denylist that carries it — right, because that file is the only
recoverable copy and ought to know.

**The bug that was easy to write and easy to miss:** the page's empty state tested the
length of the list it was about to render. Archiving the last active persona would have
printed "No personas yet" across thirteen intact records — the exact fear that makes people
not trust an archive button. It now tests the total and carries separate messages for
*every persona is archived* and *nothing archived*, with the toggle still on screen in both.

Rendered in all four states — no personas, none archived, two archived, all archived — and
the helper checked on both directions of a stale prop.

## Session 59 — Import Lorebook, and the fallback it forced open

**Dec 31**

Ine wanted an **Import Lorebook** button next to *New Lorebook*, because importing one
meant Import/Export → Import from JSON → navigate to the Lorebooks folder, every time.

The button itself is four lines: it calls the existing `importJSON` with
`{folder:'Lorebooks'}`, and `import-file` sets that as the dialog's `defaultPath`.
**Deliberately not a second importer** — the detection rules for what a JSON file *is* live
in one place and must keep living in one place. `export-file` already took a `folder` for
exactly this reason, so the way in now matches the way out.

Two details worth keeping.

**The argument gate.** Three buttons are wired `onClick={importJSON}`, so React passes a
SyntheticEvent as the first argument. Forwarding that to `importFile` would have sent a
React event through IPC and failed the structured clone — compiling cleanly, failing at the
click. Only a string `folder` gets through the gate.

**`import-file` does not create the folder, where `export-file` does.** Saving somewhere
needs the directory to exist; opening a dialog there does not, and making an empty one just
to point a file picker at it is a side effect nobody asked for. Missing folder falls back
to `DATA_DIR`.

### The part that was not in the request

The lorebook branch read `(json.id ? find : null) || selectedLore`. **Session 55 found that
fallback loose and left it alone on purpose**, recording that every route into the branch
began on a lorebook's own page. That was true and it stopped being true the moment this
button existed: pressed from the All Lorebooks list, `selectedLore` is whatever was opened
earlier in the session, so importing a new book would have offered to overwrite an
unrelated one — and the confirm dialog would have named it confidently.

**Second time in this run of sessions.** Session 55's portrait merge was a wholesale
replacement that was harmless only because the matching was broken; fixing the matching
armed it. Here a documented-as-safe fallback was safe only because of who could call it;
adding a caller armed it. The shape is the same both times and worth naming: **a hazard
parked behind "nothing can reach this" has a date on it, not a decision.** Adding a route
into existing logic means re-reading what that logic assumed about its callers, not just
whether it works.

Guarded with `page==='lore'`, matching the character branch. Checked: the gate returns null
for a React event and for every non-string, the folder resolves to Lorebooks when it exists
and `DATA_DIR` when it does not, and nothing is created on the way. `main.js` and
`preload.js` both parse; all four blocks compile.
