# USA DeBusk Time Entry

A single-page web app for filling out a week of field time once and printing both company forms from it:

* **Weekly Time Sheet** — billable jobs plus Shop / Orientation / Travel / Training columns, daily and weekly totals
* **Non-Billable Time Allocation** — one sheet per day that has non-billable time, with the activity checkboxes, start/stop, hours, description and charge branch already filled in

Everything runs in the browser. There is no server and no account — entries are saved on the device that typed them.

\---

## Install it on a phone

Once the page loads at the URL above:

* **iPhone (Safari):** Share button → **Add to Home Screen**
* **Android (Chrome):** ⋮ menu → **Install app** / **Add to Home screen**

It then opens full-screen like a normal app, and works with no signal — the service worker caches everything on the first visit.

\---

## Printing

Tap **Print / Save PDF**. In the print dialog:

* Paper size **Letter**
* Scale **100%** (not "Fit to page")
* Margins **Default**
* Turn **off** headers and footers so the browser doesn't stamp the URL and date on the forms

Each sheet lands on exactly one page.

\---

## Where the data lives

Entries are stored in the browser's local storage on that one device. Nothing is uploaded anywhere.

That also means:

* Clearing the browser's site data wipes the saved weeks
* A different phone, or a private/incognito window, starts empty
* Print or save the PDF for anything you need to keep

\---

## Files

|File|What it is|
|-|-|
|`index.html`|The whole app — UI, form layouts, print styles|
|`manifest.webmanifest`|Name, icons and colors for home-screen install|
|`sw.js`|Service worker; caches the app for offline use|
|`icon-\*.png`|Home screen icons|
|`.nojekyll`|Tells GitHub Pages to serve the files as-is|



