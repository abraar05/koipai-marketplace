# LOST — Possible Fixes, Upgrades, Enhancements, and Advancements

This document lists candidate items for the `koipai-marketplace.html` demo: things that
were missing or could be improved, possible fixes, upgrades, enhancements, and advancements.
It is a living list; items can be ticked off as they are implemented or resolved.

Note: the view state and demo role persistence described under "Known gaps" and
"Possible fixes" are now implemented in the app (keys `koipai.view` and
`koipai.demoRole`).

## Known gaps (behavior that may feel "lost")

1. **View state not restored after reload.** Tab (home/shop/services/orders/account/cart),
   active category, search query, sort order, "in stock only", service band, checkout
   mode, orders tab, and shop/provider focus were kept only in the DOM or in
   sessionStorage, so a reload lost them.
2. **Demo role (customer / shop / provider) reset on reload.** The chosen demo role
   lived in `sessionStorage`, so navigating away and back cleared it.
3. **Reset semantics.** `resetDemo()` cleared all demo data; it now also clears the
   persisted view (`koipai.view`) and demo role (`koipai.demoRole`).

## Possible fixes

1. Persist the view (current tab, filters, query, sort, mode, focus) in
   `localStorage` under `koipai.view` and restore it in `loadView()` during init.
2. Persist the demo role in `localStorage` under `koipai.demoRole` in addition to
   `sessionStorage`, and have `role()` fall back to it when the session value is absent.
3. Keep the reset behavior consistent: `resetDemo()` removes the demo role and view
   keys along with the rest of the demo state.
4. Sync the `koipai.view` key when tabs/filters change, without fighting user edits
   made by clicking through the UI.
5. Add a manual "save/restore" control (for example a "Reset to saved view" button)
   as a fallback for browsers that block storage.

## Upgrades (persistence hardening)

1. Add a version bump when the persisted schema changes (the current store key is
   `koipai.v3`; bump to `koipai.v4` on the next schema change).
2. Store the view state under the same versioned key (`koipai.v3` or a dedicated
   `koipai.view` namespace) and validate/clean unknown fields on load.
3. Use `try/catch` around `localStorage` access in case storage is unavailable or
   disabled (private mode, embedded webview).
4. Migrate old `sessionStorage`-only state into `localStorage` on first load.
5. Handle storage errors gracefully with a toast instead of silent failure.

## Enhancements (features)

1. Theme and language (`koipai.theme`, `koipai.lang`) already persist; expose quick
   toggles for theme (light/dark) and language (Bangla/English) in the settings sheet.
2. Show a small "Saved locally" indicator in the UI so users know their state survives
   reloads.
3. Add per-item saved state (favorite shops/providers, addresses, vouchers claimed)
   with explicit, reversible actions.
4. Add local export/import of saved state (download/upload JSON) for moving data
   between machines.
5. Add keyboard shortcuts for tabs, search, and cart navigation.

## Advancements (bigger improvements)

1. Replace the single-file prototype with a small framework (React/Vue/Svelte) while
   keeping the no-build constraint.
2. Introduce a real backend or static JSON files for shops, providers, products, and
   services, with the current seed data as the first dataset.
3. Add authentication, user accounts, and per-user data separation.
4. Integrate payments (Stripe-like checkout flow) and delivery tracking.
5. Add identity verification, ratings, reviews, and moderation for providers and shops.
6. Add booking rules (calendar conflicts, service duration, cancellation windows).
7. Add tests (unit tests for pure helpers like `calcCart`, `total`, discount/voucher
   logic) and a CI lint step.
8. Publish the app with a proper domain and HTTPS; document the Pages deployment.

## Related

- App: `koipai-marketplace.html`
- README: `README.md`
