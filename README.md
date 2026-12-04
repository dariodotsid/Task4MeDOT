# Task4MeDOT

**Task4MeDOT** is a static, offline-first Progressive Web App (PWA) for managing to-do lists without accounts or an application backend.

- **Original creator:** [DariodotSID](https://github.com/dariodotsid)
- **Official repository:** https://github.com/dariodotsid/Task4MeDOT
- **Current public baseline:** **1.10**
- **Project license (designated from version 1.0):** [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)
- **First intended public release:** **1.10**. Earlier versions were internal development milestones.

## Features

### Lists
- The initial list is named **Personal**.
- Open a list by selecting its name.
- Use **+** to create a list through a name prompt.
- Use **✎** to rename or **−** to delete a list, with confirmation before deletion.

### Tasks
- Use **+** to create a task through a name prompt.
- Use **✎** to edit or **−** to delete a task, with confirmation before deletion.
- Mark tasks complete using the checkbox.
- Filter tasks by **All**, **Active**, or **Completed** and view progress.

### Settings
- Four color themes: **Light, Dark, Pastel, Vivid**.
- Three selectable CSS density profiles: **Large, Normal, Small**.
- Seven built-in interface languages: **English (US, default)**, Italian, French, Spanish, German, Simplified Chinese, and Japanese.
- Import additional positional UTF-8 TXT translation dictionaries.
- Export and import JSON backups, or reset local application data.
- View the application version, original creator attribution, and full license notice.

The Settings screen opens automatically on first launch. On subsequent launches, the Lists screen opens.

## Installation and hosting

1. Download the release ZIP and extract it.
2. Upload **all contents** of the `Task4MeDOT` folder to an HTTPS host, such as GitHub Pages.
3. Open the HTTPS URL in a modern browser.
4. If supported by the browser, select **Install app** or **Add to Home Screen**.

For local testing, run `python -m http.server 8000` from the app folder and open `http://localhost:8000`. Do not open `index.html` with `file://`: dictionaries use `fetch`, and service workers require HTTPS or localhost.

## Data storage and offline operation

Lists and tasks are stored in the browser's **localStorage**. There is no cloud synchronization or user account. Export JSON backups regularly: clearing site data may permanently remove locally stored tasks.

The service worker caches application files, built-in dictionaries, and the license notice for offline access after a successful initial online load.

## Localization policy (English US baseline)

**English (US) is the authoritative language for the application, source code, comments, tests, and all project documentation.** All new interface strings must first be added to `lang/en.txt`.

- `lang/en.txt` is the positional reference dictionary.
- `lang/it.txt` is **mandatory in every release** and must match `en.txt` one-to-one, with the same number of lines and exactly the same positions.
- All other built-in dictionaries must follow the same positional structure.
- `lang/KEYS.txt` maps line numbers to interface string identifiers.
- Current baseline: **80 non-empty UTF-8 lines** in each built-in language file. The number may increase when interface strings are added in future releases.
- Do not reorder existing entries, add blank lines, or omit Italian translations.
- New custom language dictionaries can be imported in Settings and are stored locally and included in JSON backups.

Every release must validate English/Italian positional alignment, dictionary completeness, and compatibility with the other built-in languages.

## Official PWA logo

The official Task4MeDOT logo is included in:

- `icons/icon.svg`
- `icons/icon-192.png`
- `icons/icon-512.png`

The icons are referenced by the web manifest and included in the offline cache.

## License and attribution

Task4MeDOT designates **Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)** from version 1.0 onward for releases published under the project's permanent license notice. The notice is **not tied to an application version**.

- [`LICENSE`](LICENSE): unchanged license notice loaded by the in-app **View license** button.
- [`LICENSE.md`](LICENSE.md): GitHub-readable copy of that notice.
- [`ATTRIBUTION.md`](ATTRIBUTION.md): attribution instructions and example.
- [Official CC BY-NC 4.0 legal code](https://creativecommons.org/licenses/by-nc/4.0/legalcode).

Adaptations must credit **DariodotSID**, link to the original repository, and identify changes. Commercial use is not authorized by this license.

> **Important:** Creative Commons does not recommend CC licenses for software code. CC BY-NC 4.0 is not an OSI-approved open-source software license. Any rights actually granted to recipients under another license cannot be revoked retroactively.

## Release history

See [`CHANGELOG.md`](CHANGELOG.md) for the complete cumulative history. **Version 1.10 is the first intended public milestone**; versions 1.0.0 through 1.3.0 were internal development milestones.

## Mandatory maintenance rules

1. **Do not change `LICENSE` or `LICENSE.md`** in subsequent releases without explicit authorization from DariodotSID.
2. **Update `README.md` and `CHANGELOG.md` in English (US)** for every release. Preserve the full changelog history.
3. **Write source code, comments, tests, and other documentation in English (US)**.
4. **Always ship `lang/en.txt` and `lang/it.txt`**, with matching positions and no missing translations; validate all seven built-in dictionaries.
5. Preserve the last approved functional baseline unless a change is explicitly requested.
6. Include the complete app, official logo, `LICENSE`, `LICENSE.md`, `ATTRIBUTION.md`, `README.md`, and `CHANGELOG.md` in every release ZIP.
7. Run automated interface, functional, and regression checks. Report honestly which checks were executed and which require a real browser.
