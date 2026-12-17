# SEJ Ayurveda — Admin Panel

Static HTML/CSS/JS admin panel for SEJ Ayurveda. Talks to the backend at
`https://sej-ayurveda-backend.onrender.com/api` (see `js/api.js` → `API_BASE`).

## Use

Open `index.html` — **that is the login page**. (There is no `login.html`.)
Log in with the admin email/password, you land on `dashboard.html`.

Pages: Dashboard, Orders, Consultations, Kits, Reviews, Diseases, Settings.
All pages except the login require a JWT (`adminToken` in `localStorage`);
without it you are sent back to `index.html`.

## Backend endpoints used

- `POST /admin/login`, `GET /admin/dashboard`, `GET /admin/orders/recent`,
  `GET /admin/consultations/recent`, `GET /admin/reviews/pending`,
  `PUT /admin/consultations/:id/schedule`, `GET/DELETE /admin/kits`,
  `PUT /reviews/:id/approve` (approve/reject from the Reviews page).

## What was fixed (Dec 2026, branch `sej-fix-dec2026`)

- **Broken redirect fixed**: on 401/403 the panel sent users to `login.html`,
  which does not exist — so a logged-out admin landed on a 404. It now
  redirects to `index.html` (the real login page) in `js/api.js` and
  `js/auth.js`.
- **Reviews approve/reject wired up**: both buttons only showed an `alert`
  and did nothing. They now call `PUT /api/reviews/:id/approve` with
  `approved: "YES"` / `"NO"` and reload the list.

## Known limitations

- **Token in `localStorage`** (`adminToken`): convenient, but an XSS flaw in
  any page could steal it. Proper fix is HttpOnly cookies — needs a backend
  change together with this panel, so it is a follow-up.
- **`favicon.png` is 1.74 MB** — it is a full-size logo file. Replace it with
  a 256×256 optimized PNG (an optimized copy is in the fix notes) to make
  every panel page load faster.
- **Settings page is read-only by design** (see `js/settings.js`). Settings
  come from the backend (`GET /api/admin/settings`).
- **Diseases page** has no backend calls yet — it is a static page.
- If this panel is hosted on its own domain, that domain must be added to
  the backend's `CORS_ALLOWED_ORIGINS`, otherwise API calls will be blocked.
