# LEVEL-UP 2027

A mobile-first personal development PWA designed for GitHub Pages.

## Files
- `index.html`: application interface
- `css/style.css`: responsive dark theme
- `js/`: application logic and IndexedDB storage
- `manifest.json`: PWA metadata
- `sw.js`: offline app-shell cache

## Deploy
Upload the contents of this folder to the root of a new GitHub repository, then enable GitHub Pages from Settings → Pages → Deploy from a branch → `main` → `/ (root)`.

## Data and reminders
Records are stored locally in IndexedDB on this device. Export regular JSON backups. The app does not provide cross-device sync. iOS Safari does not guarantee background web alarms; export appointments as `.ics` files and configure alerts in Apple Calendar.

## Notes
The interface uses a Google Fonts stylesheet with system-font fallbacks. Core application functionality does not require the font service. First visit requires a network connection to load the app shell; once cached, same-origin app files are available offline.

The interface uses system fonts and has no required third-party runtime dependency. PNG icons are included for iPhone Home Screen support.
Appointments export as iCalendar (.ics) events with the selected display-alert lead time. iOS Calendar may apply its own import and alert settings; verify the alert after adding the event.
