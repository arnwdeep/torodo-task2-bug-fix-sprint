# Task 2: Bug-Fix Sprint with a Fix Log

| Ticket | Status | Root cause (why it happened) | Fix (file and what you changed) | How you checked | Commit |
| --- | --- | --- | --- | --- | --- |
| WEB-106 | Fixed | `.status-list .badge` in css/style.css set `background: var(--ok); color:#fff` for every badge. Its specificity (two classes) beat `.badge.delayed` / `.badge.cancelled` (also two classes, but earlier in file), so Delayed and Cancelled also showed green. | `css/style.css`: removed `background`/`color` from `.status-list .badge`, keeping only bigger font/padding, so `.badge.ok` green, `.badge.delayed` amber (`--warn`), `.badge.cancelled` red (`--bad`) apply. Words kept. | Opened index.html: Running green, Delayed amber, Cancelled red with words visible. | WEB-106 |
| WEB-107 | Fixed | `.jetty-photo img` forced `width:100%; height:260px` with no `object-fit`, stretching/squashing the image to that box at every width. | `css/style.css`: added `object-fit: cover` so photo fills box without distortion. | Resized jetties.html narrow/wide: photo keeps shape, no flattening. | WEB-107 |
| WEB-108 | Fixed | Lohapul section duplicated `id="kaithi-ghat"` instead of `id="lohapul"`, so `#lohapul` jump link had no target. | `jetties.html`: changed Lohapul section id to `lohapul`. | Clicked Lohapul in jump list: page jumps to Lohapul section; other links still work. | WEB-108 |
| WEB-110 | Fixed | `format()` in js/next-ferry.js joined raw numbers `h + ':' + m`, so 7:00 became `7:0`. | `js/next-ferry.js`: zero-pad with `String(h).padStart(2,'0')` and same for minutes. | Checked next-boats box / format logic: 07:00, 06:40 in HH:MM. | WEB-110 |
| WEB-112 | Fixed | fares.html had `<title>Untitled</title>` and no meta description, so tab/WhatsApp preview showed Untitled. | `fares.html`: title `Fares \| Nadipaar Ferries` + one-line meta description. | Browser tab shows Fares title; description present in head. | WEB-112 |

## Notes
- Only the five START-HERE tickets (WEB-106, 107, 108, 110, 112) were fixed, smallest change each, no redesign.
- Commit column shows the ticket prefix to use for each separate commit when pushing to GitHub (e.g. `WEB-106: fix status badge colours`); replace with commit links after push.
