# MageSuite_Pwa

## Overview

- Module: `MageSuite_Pwa`
- Namespace: `MageSuite\Pwa`
- Package: `creativestyle/magesuite-pwa`
- GitLab repo: `magesuite/pwa`
- Project: reusable MageSuite module
- Depends on (none declared in `module.xml`):
  - `Magento_Cms`: page URLs for start/offline pages, CMS blocks of the guides
  - `Magento_Customer`: logged-in check of the start URL redirect
  - `MageSuite_ThemeHelpers`: `Block\Icon` and `Block\Cms\CacheableBlock` in the success page guide
  - theme-creativeshop: styles in `src/MageSuite_Pwa/`; icons `Magento_Theme::android-chrome-192x192.png`, `icon-512x512.png`, `icon-512x512-maskable.png` used in the manifest
- Admin config: MageSuite tab, section `pwa` (groups `general`, `guides`; `magesuite-pwa-notifications` adds `permission`, `management`)
- ACL: `MageSuite_Pwa::config_pwa`
- Config reader: `Helper/Configuration.php` (whole `pwa/general` group read at store scope into one DataObject)

## Summary

Turns the storefront into an installable Progressive Web App: serves `/manifest.json` and a Workbox-based `/service-worker.js` from config (name, colours, display mode, start and offline pages), registers the service worker on every page and redirects app launches to a configurable start page for guests or logged-in customers, setting a `pwa` cookie and optionally `utm_source=homescreen`. It also adds an "add to home screen" guide on the checkout success page, a custom iOS installation prompt, and a `pwa-install` CMS landing page layout. The service worker is assembled from layout child blocks, so other modules (e.g. magesuite-pwa-notifications) extend it through layout XML.

## Features

### 1. Manifest and service worker routes

- Entry: `Controller/Router.php`, registered in `etc/frontend/di.xml` `RouterList` (sortOrder 10); maps `manifest.json` → `Controller/Manifest/Index.php`, `service-worker.js` → `Controller/ServiceWorker/Index.php` through the `magesuite-pwa` front name
- Config: `pwa/general/is_enabled`, default `0`; `name`, `short_name`, `description` (no default), `display_mode` (`minimal-ui`), `background_color` / `theme_color` (`#FFFFFF`), `categories` (`shopping,fitness,sports`)
- Logic:
  - the router only matches when the module is enabled
  - both controllers use the `pwaResultPageFactory` virtual type (`etc/di.xml`), whose root template `root.phtml` prints only the layout content; page layout `pwa` has just a `root` container
  - manifest JSON is built in `ViewModel/Manifest.php`; `start_url` is always the redirect action (feature 2)
  - `service-worker.js` is sent with `Cache-Control: no-cache, no-store, must-revalidate`
- Gotchas:
  - the files are served from the store base URL only: `<link rel="manifest">` and SW registration use `$block->getBaseUrl()`

### 2. Service worker content

- Entry: `view/frontend/layout/pwa_serviceworker_index.xml`, block `pwa.service-worker` (`service-worker.phtml`) with children: Workbox 6.6.0 from the Google CDN (`workbox.phtml`, NPW-71), static and media cache-first routes, mobile navigation and review AJAX routes, network-first cache of same-origin pages (1 h, 60 entries), offline fallback page
- Config: `pwa/general/offline_page_url` (CMS page), `debug_mode_is_enabled` (Workbox debug)
- Logic:
  - `service-worker.phtml` concatenates all children and strips literal `<script>` / `</script>`, so child templates wrap their JS in script tags only for the IDE
  - other modules add code by adding a child to `pwa.service-worker` (see magesuite-pwa-notifications `push.phtml`)
  - `service-worker/google-fonts.phtml` is not referenced by any layout (removed in NPW-71)
- Gotchas:
  - `workbox.phtml` renders its tag through `$secureRenderer->renderTag()`; if CSP adds a `nonce` attribute, the tag no longer matches the literal `<script>` and stays in the served JS
  - `config.xml` defaults `debug_mode_is_enabled` to the string `false`, which `(bool)` casts to `true`: Workbox debug is on until the field is saved as No in the admin
  - `etc/csp_whitelist.xml` adds `*.googleapis.com` to `script-src` for the Workbox CDN

### 3. Head tags and SW registration

- Entry: `view/frontend/layout/default.xml`: `theme-color.phtml`, `manifest-meta.phtml` + `apple-mobile-web-app-title.phtml` in `head.additional`; `service-worker/register.phtml` in `before.body.end` (registers on `window.load`); all `ifconfig="pwa/general/is_enabled"`
- Gotchas:
  - the static `<meta name="apple-mobile-web-app-capable">` and `apple-mobile-web-app-status-bar-style` tags in `default.xml` are added even with the module disabled; `theme-color.phtml` adds a second status-bar-style meta with the colour value

### 4. Start URL redirect and PWA cookie (NPW-11, NKD-6320)

- Entry: `Controller/Redirect/Index.php` (`magesuite-pwa/redirect/index`, built by `Configuration::getRedirectUrl()` from route id `pwa`)
- Config: `pwa/general/start_url` / `start_url_when_logged_in` (CMS page identifier, empty = home page, `custom`), `custom_start_url` / `custom_start_url_when_logged_in` (route path), `add_homescreen_utm_source` default `1`
- Logic:
  - sets public cookie `pwa=true` (10 years, secure, path `/`) on each app launch
  - appends `utm_source=homescreen` when enabled; NKD-6320 made it optional because it distorted channel attribution in analytics
- Gotchas:
  - `addUtmParameterToUrl()` rebuilds the URL from scheme, host, path and query only; a port or fragment is dropped
  - no reader of the `pwa` cookie in `vendor/creativestyle`; it is meant for project tracking / app detection

### 5. Add-to-home-screen guide on success page

- Entry: `view/frontend/layout/checkout_onepage_success.xml`, block `pwa.a2hs.guide` (`pwa-a2hs-guide.phtml`), JS `web/js/pwa-a2hs-guide.js`
- Config: `pwa/guides/show_a2hs_guide`, default `1` (block `ifconfig`); the template also checks `pwa/general/is_enabled`
- Logic:
  - device detection iOS / Android / desktop; per device a CMS block `pwa_guide_ios`, `pwa_guide_android`, `pwa_guide_desktop` opens in a modal, otherwise the built-in text is shown in a collapsible
  - `showAgainTime` 0: shown again after closing; decline time kept in `localStorage['magesuite-pwa-guide-declined-time']`; hidden when already running standalone
- Gotchas:
  - `magesuite-pwa-instant-purchase` and `magesuite-instant-purchase` both add a RequireJS mixin to `MageSuite_Pwa/js/pwa-a2hs-guide` that replaces the headers
  - magesuite-pwa-notifications places its notification panel `after="pwa.a2hs.guide"`

### 6. Custom iOS installation prompt (IPET-2029)

- Why: iOS has no native install prompt; users need instructions to use "Add to Home Screen"
- Entry: `default.xml` block `pwa.installation.prompt.ios`, JS `web/js/pwa-installation-prompt-ios.js`
- Config: `pwa/guides/ios_installation_prompt_is_enabled` (no default, i.e. off)
- Logic:
  - on iOS, not standalone: shows a bottom banner after 10 s; click toggles a minimized state that hides on scroll down and shows on scroll up
  - after 3 displays it is hidden for 10 days (`localStorage` keys `magesuite-ios-pwa-prompt-display-count`, `magesuite-ios-pwa-prompt-declined-time`)

### 7. PWA install landing page (NPW-33)

- Entry: layout handle `cms_page_view_id_pwa-install.xml` (applies to the CMS page with identifier `pwa-install`): strips header/footer parts, adds tabs and content templates, JS `web/js/pwa-installation-guide-helper.js`
- Logic:
  - content comes from CMS blocks `pwa-guide-benefits`, `pwa-guide-installation-ios`, `pwa-guide-installation-android`; desktop sees a "not available for desktop users" cover
  - the CMS page and blocks are not created by the module

## Dead code

- `view/frontend/templates/service-worker/google-fonts.phtml`: not referenced by any layout in `vendor/creativestyle` or `app/code`

## Known inaccuracies

- `etc/changelog.xml` is out of order (1.3.6 after 2.0.0, 2.0.5 dated before 2.0.4) and has no entry for NKD-6320
- docblocks of `service-worker/media.phtml` and `offline-fallback.phtml` name `ViewModel\Manifest`, but layout passes `ViewModel\Data`
- README only links to the Confluence page

## Tests

- `Test/Integration/Controller/Manifest/IndexTest.php`, `ServiceWorker/IndexTest.php`: 200 response
- `Test/Integration/Controller/Redirect/IndexTest.php`: guest / logged-in start URLs, CMS page and custom URL, UTM on/off, `pwa` cookie
- `vendor/bin/phing tests:integration -Dfolder=vendor/creativestyle/magesuite-pwa/Test/Integration/` (run as in `mgs-cli`)
- Not covered: manifest content, service worker JS, guides and iOS prompt
