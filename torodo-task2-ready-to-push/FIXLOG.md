# Task 2: Bug-Fix Sprint with a Fix Log

| Ticket | Status | Root cause (why it happened) | Fix (file and what you changed) | How you checked |
| --- | --- | --- | --- | --- |
| WEB-106 | Fixed | A later `.status-list .badge` rule set every home-page badge to the green `--ok` colour, overriding the individual `.delayed` and `.cancelled` badge colours. | `css/style.css` — removed the one-colour override and added explicit status-list rules for `.ok`, `.delayed`, and `.cancelled`. | Confirmed Running is green, Delayed is amber, and Cancelled is red; the status words remain visible. |
| WEB-107 | Fixed | The jetty image was forced to a fixed 260px height without an aspect-ratio-preserving crop rule, so it was stretched. | `css/style.css` — changed the image to `height: auto` while retaining `width: 100%`. | Checked the image rule at narrow and wide viewport widths; its natural proportions are preserved. |
| WEB-108 | Fixed | The Lohapul section had the duplicate ID `kaithi-ghat`, so the jump link targeting `#lohapul` had no matching element. | `jetties.html` — changed the Lohapul section ID to `lohapul`. | Confirmed the jump-list href `#lohapul` matches the section ID and navigates to that section. |
| WEB-110 | Fixed | The time formatter returned numeric hours and minutes without leading zeroes. | `js/next-ferry.js` — padded both hour and minute fields to two digits. | Checked the formatter output for 07:00 and 06:40-style times. |
| WEB-112 | Fixed | `fares.html` used the placeholder document title `Untitled` and had no description metadata. | `fares.html` — added the title `Fares | Nadipaar Ferries` and a one-line meta description. | Checked the browser tab title and the page source metadata. |

## Notes
- Bugs found outside the five certificate tickets: not recorded in this certificate-scope log.
- One thing learned: a more specific-looking selector is not always the winner; when specificity is equal, the later matching CSS rule wins.
