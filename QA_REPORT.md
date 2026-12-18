# STARFALL: LAST SIGNAL 4.14.0 — QA report

Audit date: 2026-12-18

## Changes

- Added optional Google sign-in using Supabase Auth OAuth with the PKCE flow.
- Guest mode and existing browser-local saves remain available without an account.
- The existing CrazyGames Data Module adapter remains in place; Google is an additional save option.
- The account bootstrap endpoint validates the Supabase access token server-side, creates a STARFALL profile for a first-time Google user, and reads the profile's existing `save_data` field.
- Google cloud saves contain the existing hangar/meta data, resumable run, auto-skip setting and best score. No Google Drive permission or scope is requested.
- A local IndexedDB recovery copy is checked when a legacy localStorage key is absent.
- When local and Google saves both contain different progress, the player is asked which copy to keep. Before applying either choice, STARFALL stores a backup of both snapshots in IndexedDB.
- Save requests include the last observed `updated_at`; the Edge Function checks for a newer server save and returns a conflict response rather than knowingly overwriting a newer copy. This is a read-then-write guard, not a fully atomic database compare-and-swap; a very narrow simultaneous-write race is not ruled out.
- Graphics and sound preferences remain device-local. Signing out does not delete local browser progress.

## Static QA performed on the delivered 4.14.0 HTML and ZIP

- HTML size: 2,662,525 bytes (2,650,224 Unicode characters).
- Embedded JavaScript: `node --check` passed.
- HTML IDs: 152 total, 152 unique, no duplicates.
- HTML includes the Google sign-in UI, OAuth call, manual sync/sign-out controls, and save-conflict selection dialog.
- Client HTML contains the Supabase publishable key only; no service-role/secret key was embedded.
- ZIP contains exactly one root `index.html`.
- ZIP CRC/integrity check passed, and the ZIP's `index.html` is byte-for-byte identical to the standalone HTML.

### File checksums

- HTML SHA-256: `5f6f8c718b28a692e421e24de4715e7e1a2222f41a148ad0564d5163f66a45e8`
- ZIP SHA-256: `a89a197ec136aa365de7f8ccbde161fa58bc2499a626958678de23b6630c9379`

## Backend status and remaining verification

- Supabase project `STARFALL` is `ACTIVE_HEALTHY`.
- Edge Function `starfall-account` is active at version 10. It contains the authenticated profile-bootstrap action and a stale-save check for Google cloud writes.
- The browser Google OAuth flow has not been validated end-to-end in a real Google session. Google OAuth Web Client ID/Secret and the application redirect allowlist must be configured/verified in Google Cloud and Supabase. These credentials were not supplied to this build session and have not been embedded in source.
- Required Google OAuth callback URI: `https://vhxnixwpmkcxjszphtcr.supabase.co/auth/v1/callback`.
- Google OAuth Authorized JavaScript origins: `https://raw.githack.com` and, when GitHub Pages is enabled, `https://helleontn-droid.github.io`.
- Add these exact application redirect URLs to Supabase Auth URL Configuration: `https://raw.githack.com/helleontn-droid/starfall-public/main/index.html` and, when enabled, `https://helleontn-droid.github.io/starfall-public/`.
- The Google consent configuration should include `openid`, `email` and `profile`; STARFALL does not request Google Drive access.
- A live sign-in, first-profile creation, save upload/download and two-device conflict scenario remain to be tested after Google provider setup.
- Full browser gameplay playthrough, co-op networking, and CrazyGames Preview/Data Module sync have not been certified by these static checks.

## Controls

- Move: WASD / arrow keys
- Dash: SPACE
- Energy pulse: E
- Missile: Q
- Ultimate: R
- The ship automatically attacks the nearest target.
- The GitHub Pages workflow ran but failed at `actions/configure-pages@v5` because the repository does not yet have a GitHub Pages site enabled. This is a repository setting, not an HTML syntax/build failure. Set **Settings → Pages → Build and deployment → Source: GitHub Actions**, then rerun the workflow.
