# Plan: keep the URL hash (`#anchor`) when the web UI sends you through `/logged-in`

Status: **plan only, nothing implemented.** Nothing in `src/` is changed by this pull request.

## Problem

A link with a hash, for example a plugin panel opened at one step:

    /web/manufacturing/build-order/29/work-instructions#step-3

lands on `/web/manufacturing/build-order/29/work-instructions`: the hash is gone. Plugin panels
(and any page that reads `location.hash`) cannot be deep-linked. Logged out, the same link goes
to `/web/login` and, after login, to the page without the hash.

## Reproduction (run, not assumed)

Headless Chrome (Playwright `chromium.launch` with a local Chrome) against a dev server with
InvenTree's web UI at `/web`. Session cookie of an existing user injected for the logged-in cases.

| Request | Navigations seen | Ends at |
|---|---|---|
| logged out, `.../work-instructions#step-3` | `/web/login` | `/web/login` (no `next`, no hash) |
| logged in, `.../work-instructions#step-3` | `...#step-3` -> `/web/logged-in` -> `...` | `.../work-instructions` (hash dropped) |
| logged in, `.../details#foo` | same | `.../details` (hash dropped, so it is not specific to plugin panels) |
| logged in, `.../work-instructions?step=3` | `...?step=3` -> `/web/logged-in` -> `...?step=3` | `...?step=3` (query string survives) |

So a hash is lost on every first page load, logged in or not, and a query string is kept.

## Cause (read in the code)

1. `src/frontend/src/components/nav/Layout.tsx`, `ProtectedRoute`: while the user state is not yet
   known it navigates to `/logged-in` with router state
   `{ redirectUrl: location.pathname, queryParams: location.search, anchor: location.hash }`.
   The anchor **is** captured.
2. `src/frontend/src/pages/Auth/LoggedIn.tsx` passes that state to `checkLoginState(navigate, redirect)`,
   and `/login` does the same after a successful login.
3. `src/frontend/src/functions/auth.tsx`, `followRedirect`, builds the target from
   `redirectUrl` and `queryParams` only. **`anchor` is never read** (a search for `anchor` in
   `src/frontend/src` finds the writer in `Layout.tsx` and no reader). The hash is dropped here.
4. The SSO path (`ProviderLogin`, `?next=`) carries `redirectUrl + queryParams` only, so it loses
   the hash too: router state does not survive the round trip through the identity provider.

## Proposed change (small, frontend only)

1. `followRedirect`: append `redirect.anchor` (a string starting with `#`) after the query string.
2. `ProviderLogin` (`auth.tsx`, the `next` computation) and `LoggedIn.tsx` (`redirectFromNextParam`):
   include the anchor in `next`. A fragment inside a query value must be percent-encoded
   (`encodeURIComponent` already runs over `next`), and `redirectFromNextParam` must split it back
   into `redirectUrl`, `queryParams` and `anchor`. Keep the existing guard (`startsWith('/')`, not
   `//`) so this stays a same-origin redirect.
3. Keep `ProtectedRoute` as it is.

## Tests

* Playwright (the project already has `src/frontend/tests`): open `/web/.../details#foo` logged out,
  log in, and assert the URL ends in `#foo`; the same logged in on a fresh load.
* A unit test for the redirect target builder, if it is extracted: path only, path + query,
  path + query + hash, path + hash, and an open-redirect attempt (`//evil.example`, `https://...`) that
  must still fall back to `/home`.

## Risks and not checked

* Not checked: whether the plugin panel mounts before or after the hash is restored, so the
  panel may still need to read `window.location.hash` in an effect, not once at mount.
* Not checked: the SSO round trip (no identity provider in the dev stack). The encoding in step 2
  is reasoned from the code, not run.
* Until this lands, a consumer can use a query string (`?step=3`), which the run above shows
  survives. That is the fallback for the Work Instructions panel.
