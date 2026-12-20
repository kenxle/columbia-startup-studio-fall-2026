# AstraPath web app signup tracking

**Team Pola · Milstein web app · December 5 build**

This specification covers the first visit to [AstraPath Milstein](https://astrapath-milstein.fly.dev/). The [experiment card](experiment_card.md) counts completed waitlist registrations separately. See the [December 18 test notes](../hw10-cold-start-and-analytics/verification.md) for the checks we ran locally.

## 1. Goal

With storage and tracking available, the first visit creates an anonymous browser ID and sends one GA4 `sign_up` event. Returning to the app with the same ID sends no additional signup. The landing page uses the same event name for an email registration, so we distinguish the two by site and method.

| | Value |
|---|---|
| GA4 account / property | `Pola` / `AstraPath` |
| Measurement ID | `G-T6NKRMZNNS` |
| Event name | `sign_up` (exactly this; do not rename) |
| Event params | `method: "anonymous_id"`, `signup_page: "webapp"` |
| Identity storage | `localStorage` key `astrapath_anon_id`, value = UUID v4 |

The two sites share one GA4 property.

| Site | Event | `method` | `signup_page` |
|---|---|---|---|
| Landing page, astrapath-indoornav.netlify.app | `sign_up` | `waitlist` | `home`, `students`, `visitors`, `step-free`, `venues` |
| Landing page thank-you page | `open_app` | none | page the person signed up on |
| **Web app, astrapath-milstein.fly.dev** | `sign_up` | `anonymous_id` | `webapp` |

## 2. Build configuration

In revision `e4fab7e`, the deployment script sets `VITE_GA_ID` for the public student web build. Vite inserts the Google tag into the page head. The app calls `ensureAnonIdentity()` in `src/main.tsx` when the measurement ID is present. The iOS download count comes from App Store Connect.

## 3. Event rules

- Initialize the tag once and keep the identity check outside React rendering.
- Send only the event name, method and signup page. Keep the anonymous ID in local browser storage and exclude names and email addresses from the event.
- Let GA4 record page views. A page refresh must not send a second signup for an existing ID.

## 4. Implementation

### 4.1 Google tag in `index.html`

The built page should contain one copy of the following tag before the app's module script. Vite handles insertion, so a second manual tag would duplicate tracking.

```html
<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-T6NKRMZNNS"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-T6NKRMZNNS');
</script>
```

**If the app sets a Content-Security-Policy** (look in the server code, a `_headers` file, `fly.toml`, an nginx config, or a `<meta http-equiv="Content-Security-Policy">`), add:
- `script-src`: `https://www.googletagmanager.com`, plus whatever allows the inline snippet above (a hash or nonce, matching how the CSP already works)
- `connect-src`: `https://*.google-analytics.com https://*.analytics.google.com https://www.googletagmanager.com`
- `img-src`: `https://*.google-analytics.com https://www.googletagmanager.com`

If there's no CSP, change nothing.

### 4.2 Identity module

The identity module in `src/analytics/identity.ts` checks for an existing ID before creating one. A failed storage check suppresses the event.

```ts
const STORAGE_KEY = "astrapath_anon_id";

declare global {
  interface Window {
    gtag?: (...args: unknown[]) => void;
  }
}

function makeUuid(): string {
  if (typeof crypto !== "undefined" && typeof crypto.randomUUID === "function") {
    return crypto.randomUUID();
  }
  const b = crypto.getRandomValues(new Uint8Array(16));
  b[6] = (b[6] & 0x0f) | 0x40; // version 4
  b[8] = (b[8] & 0x3f) | 0x80; // variant
  const h = Array.from(b, (x) => x.toString(16).padStart(2, "0")).join("");
  return `${h.slice(0, 8)}-${h.slice(8, 12)}-${h.slice(12, 16)}-${h.slice(16, 20)}-${h.slice(20)}`;
}

/**
 * Returns this browser's anonymous AstraPath ID.
 * The first time (no stored ID), it creates one, stores it, and sends GA4 `sign_up` once.
 * If storage is unavailable, it returns null and sends nothing, because without storage
 * every visit would look new and inflate sign-ups.
 */
export function ensureAnonIdentity(): string | null {
  let existing: string | null;
  try {
    existing = window.localStorage.getItem(STORAGE_KEY);
  } catch {
    return null;
  }
  if (existing) return existing;

  const id = makeUuid();
  try {
    window.localStorage.setItem(STORAGE_KEY, id);
    if (window.localStorage.getItem(STORAGE_KEY) !== id) return null;
  } catch {
    return null;
  }

  window.gtag?.("event", "sign_up", { method: "anonymous_id", signup_page: "webapp" });
  return id;
}
```

### 4.3 Call it once at startup

The entry point runs this check before rendering the interface.

```ts
import { ensureAnonIdentity } from "./analytics/identity";

if (import.meta.env.VITE_GA_ID) ensureAnonIdentity();
```

## 5. Acceptance checks

These checks apply to automated browser tests. The separate December 4 manual Realtime check required a live visit. For automated tests, intercept and abort every request matching `/(google-analytics\.com|analytics\.google\.com)\/g\/collect/`, and read the events from the intercepted requests.

### 5.1 Unit tests (if the repo has a test runner)

For each test, start with fresh browser storage and record calls to `window.gtag` locally. Keep test events out of production reports.

1. **Empty storage:** the return value is a UUID v4, `localStorage.astrapath_anon_id` equals it, and `gtag` was called **exactly once** with `("event", "sign_up", { method: "anonymous_id", signup_page: "webapp" })`.
2. **Called twice:** `gtag` was called once in total, and both calls return the same ID.
3. **ID already stored:** returns the stored ID, and `gtag` is never called.
4. **`localStorage.getItem` throws:** returns `null`, and `gtag` is never called.
5. **`setItem` silently doesn't persist** (`getItem` keeps returning `null`): returns `null`, and `gtag` is never called.

### 5.2 Build check

Run the repo's normal build. The built HTML must contain `googletagmanager.com/gtag/js?id=G-T6NKRMZNNS` **exactly once** and `gtag('config', 'G-T6NKRMZNNS')` **exactly once**.

### 5.3 Browser check (local, then live)

Run this with Playwright against the local preview build (e.g. `vite preview`) first. After deploying, run it again against `https://astrapath-milstein.fly.dev/`.

```js
// usage: node check-signup.mjs <url>
import { chromium } from "playwright";

const url = process.argv[2];
const COLLECT = /(google-analytics\.com|analytics\.google\.com)\/g\/collect/;

async function visit(context) {
  const events = [];
  await context.route(COLLECT, (route) => {
    const req = route.request();
    const lines = [new URL(req.url()).search.slice(1), ...(req.postData() || "").split("\n")];
    for (const line of lines.filter(Boolean)) {
      const p = new URLSearchParams(line);
      if (p.get("en")) events.push({ en: p.get("en"), method: p.get("ep.method"), signup_page: p.get("ep.signup_page") });
    }
    return route.abort();
  });
  const page = await context.newPage();
  await page.goto(url);
  await page.waitForTimeout(8000); // GA4 sends events in batches
  await page.close();
  await context.unroute(COLLECT);
  return events;
}

const browser = await chromium.launch();
const ctxA = await browser.newContext();
const first = await visit(ctxA);   // new browser: expect 1 sign_up
const reload = await visit(ctxA);  // same browser again: expect 0 sign_up
const ctxB = await browser.newContext();
const other = await visit(ctxB);   // another new browser: expect 1 sign_up
await browser.close();

const count = (evs) => evs.filter((e) => e.en === "sign_up").length;
const ok =
  count(first) === 1 &&
  first.some((e) => e.en === "sign_up" && e.method === "anonymous_id" && e.signup_page === "webapp") &&
  first.some((e) => e.en === "page_view") &&
  count(reload) === 0 &&
  count(other) === 1;
console.log(JSON.stringify({ first, reload, other }, null, 2));
console.log(ok ? "PASS" : "FAIL");
process.exit(ok ? 0 : 1);
```

It passes when the script prints `PASS`:
- A new browser sends one `page_view` and exactly one `sign_up` with `method=anonymous_id` and `signup_page=webapp`.
- Reloading the same browser sends no `sign_up`.
- A second new browser sends exactly one `sign_up`.
- The app looks and behaves as before: the 3D view loads and the chat input works.

## 6. Deploy

After deploying the student build, check the public page and browser events.

1. `curl -s https://astrapath-milstein.fly.dev/ | grep -c "G-T6NKRMZNNS"` must print a number of 1 or more. The ID appears once in the script URL and once in `config`.
2. Run the browser check in 5.3 against the live URL. It must print `PASS`.

## 7. Verification record

Record the revision, test environment, deployment time and outcome of each check. Separate local test results from live delivery. The [tracking record](analytics/README.md) summarizes the evidence available for HW8.

## 8. Known behaviour (expected, not bugs)

- **A new browser ID records a first open.** The event name is `sign_up`, but only a completed waitlist form qualifies for the ad experiment. Reopening the app with the same saved ID sends no new event.
- **One person can count more than once:** a new browser or device, a private window, or cleared site data creates a new identity and a new `sign_up`.
- **Returning users without a stored ID** may trigger a first-open event after the change.
- **Blocking analytics** can prevent a recorded visit even if local storage works. Blocking storage prevents creation of the ID and the first-open event.

## 9. GA4 reporting

- **Cross-domain measurement:** Admin → Data streams → AstraPath stream → Configure tag settings → Configure your domains, then add `astrapath-indoornav.netlify.app` and `astrapath-milstein.fly.dev`. This keeps a visitor's ad campaign when they move from the landing page to the app. Verify that attribution survives the handoff before reporting paid registrations.
- **Custom dimensions:** register `signup_page` and `method` as event-scoped custom dimensions, so reports can split waitlist sign-ups from web-app sign-ups.
- **Experiment card:** count only eligible waitlist registrations toward the paid campaign threshold.
