# Kasatria – 3D People Table

An interactive 3D "periodic table" of people, built with **three.js (CSS3D)**. It signs the user in with Google, reads the data from a Google Sheet, and displays each person as a tile that can be rearranged into four layouts.

**Live demo:** https://ishveers.github.io/kasatria-periodic/

---

## Features

- **Google sign-in** using Google Identity Services (OAuth 2.0)
- **Live data** read from a Google Sheet through the Sheets API
- **Tile colour by net worth**
- **Four layouts**, animated and switchable with buttons
- **Free camera control**: drag to rotate, scroll to zoom

### Net worth colours

| Net worth | Colour |
|---|---|
| Under $100K | Red |
| Over $100K | Orange |
| Over $200K | Green |

### Layouts

| Layout | Arrangement |
|---|---|
| Table | 20 columns × 10 rows |
| Sphere | Tiles spread over a sphere |
| Helix | Double helix (two strands) |
| Grid | 5 × 4 × 10 |

### Tile contents

Each tile shows the person's country (top left), age (top right), photo, name and interest. Hover over a tile to see their net worth.

---

## Using the live demo

1. Open the link above and click **Sign in with Google**.
2. Use a Google account that has access to the sheet.
3. The app is in Google's *Testing* mode, so an "unverified app" warning may appear. Click **Advanced → Continue**.

> `lisa@kasatria.com` is registered as a test user and has access to the sheet.

---

## Project structure

```
kasatria-periodic/
├── index.html          # the whole app (HTML, CSS and JavaScript)
├── Data_Template.csv   # sample data, imported into the Google Sheet
└── README.md
```

---

## Setup

### 1. Google Sheet

1. In Google Sheets, choose **File → Import** and upload `Data_Template.csv`.
2. Share the sheet with `lisa@kasatria.com` (Editor).
3. Copy the Sheet ID from the URL: `docs.google.com/spreadsheets/d/<SHEET_ID>/edit`.

### 2. Google Cloud project

1. Create a project in the [Google Cloud Console](https://console.cloud.google.com/).
2. Enable the **Google Sheets API** (APIs & Services → Library).
3. Configure the consent screen (**Google Auth Platform**): choose *External* and add test users.
4. Create an **OAuth client ID** of type *Web application*.
5. Add these under **Authorized JavaScript origins**:
   - `http://localhost:8000`
   - `https://<your-username>.github.io`

   Use the origin only, in lowercase, with no path and no trailing slash. Leave *Authorized redirect URIs* empty.

### 3. Configure the app

Edit the `CONFIG` block at the top of the script in `index.html`:

```js
const CONFIG = {
  CLIENT_ID: 'xxxxxxxx.apps.googleusercontent.com',
  SHEET_ID:  'your_sheet_id',
  RANGE:     'A1:F201',   // header row + 200 data rows, read from the first tab
  ...
};
```

### 4. Run locally

From the project folder:

```bash
python -m http.server 8000 --bind 127.0.0.1
```

Then open `http://localhost:8000`. Use `localhost`, not `127.0.0.1`, because only `localhost` is registered as an origin.

### 5. Deploy

Host the folder with GitHub Pages, Netlify or Vercel. For GitHub Pages: **Settings → Pages → Deploy from a branch → `main` / `(root)`**.

---

## Troubleshooting

| Error | Cause and fix |
|---|---|
| `origin_mismatch` | The page's origin isn't listed under Authorized JavaScript origins. Add it, or open the page at the registered address. |
| `access_denied` | The account isn't listed under **Audience → Test users**. |
| Sheets API **400** | The `RANGE` is wrong, usually a tab name that doesn't exist. Use `A1:F201`. |
| Sheets API **403** | The Sheets API isn't enabled, or the signed-in account has no access to the sheet. |
| Sheets API **404** | The `SHEET_ID` is wrong. |

---

## Tech stack

- [three.js](https://threejs.org/) with `CSS3DRenderer` and `TrackballControls`
- Google Identity Services and the Google Sheets API v4
- Plain HTML, CSS and JavaScript, with no build step
