# Task4MeDOT - Release history

Development and release history. Not linked in the application UI. Maintain this file on every release.

**Publication status:** v1.10 is the first version intended for public publication on GitHub. Versions 1.0.0 through 1.3.0 below were internal development milestones, not public releases.
**Licensing policy:** CC BY-NC 4.0 is the project license designated from version 1.0 onward, with the permanent credit **DariodotSID**. The stable LICENSE and LICENSE.md files are not versioned with application releases.

## Final publication preparation (version unchanged) - 2026-12-04
- Clarified that CC BY-NC 4.0 is the designated project license from version 1.0 onward, independent of application version.
- Removed version-specific wording from LICENSE and synchronized LICENSE.md.
- Clarified that v1.10 is the first intended public release; older versions were internal milestones.
- Kept the application version at 1.10 and refreshed the offline license cache.

## Packaging/documentation update (version unchanged) - 2026-12-04
- Added `LICENSE.md` as a GitHub-readable copy of the unchanged v1.10 license notice.
- Reorganized `README.md` with current functionality, installation, offline behavior, attribution and maintenance rules.
- Kept the application version at **1.10** and retained all existing release-history entries.
- No changes to application behavior, license terms or installed PWA assets.

## v1.10 - 2026-12-04
- Same-version packaging update: integrated the approved Task4MeDOT logo as SVG and 192x192 / 512x512 PNG assets.
- Updated PWA manifest and favicon to use the new logo; cache bumped to v6 for installed clients.
- App version remains 1.10; no application behavior or licensing changes.
- First intended public Task4MeDOT release, with CC BY-NC 4.0 designated for the project from version 1.0 onward.
- Finalized the CC BY-NC 4.0 notice and its canonical legal-code URL for public publication.
- Standardized the creator attribution to **DariodotSID** and the original repository URL.
- Added ATTRIBUTION.md with a reusable attribution template for noncommercial adaptations.
- Added the creator credit in Settings and in the application footer.
- Updated Settings version to 1.10, extended all seven positional TXT dictionaries, and updated KEYS.txt.
- Updated offline cache to v5 to include LICENSE and ATTRIBUTION.md.
- Preserved list/task data, themes, layout profiles, translations, backups, and license dialog.
- Prior internal licensing drafts do not constitute published releases; any grants actually made to recipients under another license would remain unaffected.

## v1.3.0 (internal development) - 2026-12-04
- Introduced the first internal LICENSE draft during development (subsequently superseded before first public publication).
- Added a View license button to Settings and an accessible modal that loads the LICENSE text.
- The license file is included in the offline service-worker cache (v4).
- Updated displayed app version to 1.3.0.
- Added two positional strings in all seven built-in translation TXT files and the key index.
- Preserved compatibility with imported custom dictionaries from v1.2.0 by falling back to English for newly added strings; newly imported dictionaries must have the current full line count.
- Preserved saved lists, tasks, themes, display profiles, and JSON backup schema.

## v1.2.0 (internal development) - 2026-12-04
- Lists: click the list name itself to open its tasks; removed the separate Select list button.
- Lists: pencil (rename) and minus (delete with confirmation) displayed beside each list name on the same row.
- Lists: plus button moved alongside the Lists heading; opens a native name prompt.
- Tasks: pencil (rename list) and plus (add task) displayed beside the selected list heading.
- Task rows: pencil to edit the task, minus to delete it after confirmation, aligned beside task text and completion checkbox.
- Settings: show application version 1.2.0.
- Internationalization: add one positional App version entry to all seven TXT dictionaries; update KEYS.txt.
- Accessibility: labels and tooltips on icon-only actions.
- Layout: compact row controls and narrow-screen CSS adjustments.
- Offline: increment service worker cache version to v3.
- Project: introduce this internal, versioned release history file.

## v1.1.0 (internal development) - 2026-12-04
- Replaced always-visible create-list and create-task text fields with plus buttons that open native name prompts.
- Reduced header height, spacing and title sizing to fit smaller displays.
- Added three independently selectable CSS density profiles: large, normal and small.
- Kept four color themes independent of display density.
- Persisted display profile locally, with fallback for older v1.0.0 states and backups.
- Added four positional translations to each of the seven dictionaries and KEYS.txt.
- Updated offline cache to include all three layout CSS files (cache v2).
- Added automated structural UI, functionality and regression checks.

## v1.0.0 (internal development) - 2026-12-04
- Initial Task4MeDOT static Progressive Web App.
- Three sections: Lists, Tasks, Settings; first-run Settings and later-run Lists.
- Default Personal list; create, rename, select and delete lists with confirmation.
- Create, edit, complete and delete tasks; All/Active/Completed filters and progress meter.
- Four themes: light, dark, pastel, vivid.
- Seven languages: English (default), Italian, French, Spanish, German, Simplified Chinese, Japanese.
- Positional UTF-8 TXT translation dictionaries with English reference and keys index.
- Import custom language TXT dictionaries with positional validation.
- Local browser storage, JSON backup export/import, reset functionality.
- Web manifest, SVG app icon, offline caching service worker and installation prompt support.
- README documentation and Node.js validation tests.
