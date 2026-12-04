# Task4MeDOT

**Version 1.10a**. An offline-first, static Progressive Web App for managing to-do lists, with Android installation support.

Original creator: **DariodotSID**. Official repository: https://github.com/dariodotsid/Task4MeDOT

## Install on Android

1. Upload the **contents** of the `Task4MeDOT` folder to the root of a GitHub Pages site or another **HTTPS** host. Keep the directory structure intact.
2. Open the HTTPS URL in **Chrome for Android**.
3. Use the browser menu **Install app** / **Add to Home screen**, or the in-app Install button when the browser offers it.
4. Launch Task4MeDOT from the Android home screen. The app is standalone and caches its core resources for offline operation.

`manifest.json`, `sw.js`, and the 192/512 PNG icons must be served successfully. Opening `index.html` from `file://` does not support PWA installation. Installation prompts are controlled by the browser and are not guaranteed to appear on every device.

## Features

- Three sections: Lists, Tasks, Settings. Initial list: **Personal**.
- Select a list by tapping its name. Use **+** to add lists/tasks, **✎** to edit, **−** to delete after confirmation.
- Complete tasks using checkboxes; filter by All, Active, Completed.
- Four themes and three selectable display density profiles.
- Seven built-in languages: English (US, default), Italian, French, Spanish, German, Simplified Chinese, Japanese.
- Additional languages can be imported as UTF-8 positional TXT dictionaries.
- Local browser storage, JSON backup import/export, data reset, and in-app license viewer.

## Language policy

English (US) is the project and UI reference language. `lang/en.txt` is authoritative. `lang/it.txt` is mandatory and must contain the same number of non-empty lines in the same order. All other built-in dictionaries must follow the same positions. `lang/KEYS.txt` is the positional index.

## Local data compatibility

Uses the established `task4medot.v1` and `task4medot.dictionaries.v1` localStorage keys and the same list/task data structure as the v1.10 baseline. Export a JSON backup before upgrading. Clearing site data may delete tasks.

## License and maintenance

License: **CC BY-NC 4.0**, designated from version 1.0 onward, original creator **DariodotSID**. See `LICENSE`, `LICENSE.md`, and `ATTRIBUTION.md`. Do not modify license files in future releases without explicit authorization. Update README and CHANGELOG in English (US) for every release. Include all documentation and official icons in every ZIP.

## Testing

Run `node tests.js` from the application directory. The test suite checks the manifest, resources, dictionary alignment, storage schema, and release documentation. Browser-level installation and offline behavior must also be checked on a real Android device.
