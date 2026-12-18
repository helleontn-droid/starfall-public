# STARFALL: LAST SIGNAL 4.16.0 — QA report

Audit date: 2026-12-19

## Changes

- Restored a two-option **PHI CƠ / ANIME** combat-form picker in the character selection screen. The selection is stored as `combatForm` in the existing hangar metadata and is loaded again when the account metadata is restored.
- Restored the in-match ship renderer while retaining the existing illustrated Anime sprite renderer. Both visual forms use the same player movement, aiming, hitbox, combat and save systems.
- Connected the three character seal levels to visible appearance upgrades. Tu Tiên's first seal adds a flying sword beneath the Anime character and a sword-like keel to the Ship; later seals add twin blades and a celestial orbit. Other bloodlines gain color-matched wing / halo components.
- Added continuously animated environmental layers to mission cards and the route map: planet drift, orbital rings, moon movement, nebula clouds, travel-path motion, and a drifting pilot marker. Reduced-motion preferences disable these decorative loops.
- Updated the application save version to 4.16.0. Existing save keys and the mandatory Google authentication flow were left in place.

- Added mandatory Google sign-in using Supabase Auth OAuth with the PKCE flow.
- A full-screen authentication gate blocks the menu and gameplay until the Google session is verified and the player's STARFALL profile/save bootstrap completes.
- Keyboard gameplay controls are ignored until authentication is ready. Signing out returns the user to the authentication gate.
- No guest-play bypass is provided. Local and IndexedDB data remain as recovery/cache data but do not unlock the game.
- The CrazyGames Data Module adapter remains in place for platform save compatibility; it does not bypass the mandatory Google sign-in gate.
- The account bootstrap endpoint validates the Supabase access token server-side, creates a STARFALL profile for a first-time Google user, and reads the profile's existing `save_data` field.
- Google cloud saves contain the existing hangar/meta data, resumable run, auto-skip setting and best score. No Google Drive permission or scope is requested.
- A local IndexedDB recovery copy is checked when a legacy localStorage key is absent.
- When local and Google saves both contain different progress, the player is asked which copy to keep. Before applying either choice, STARFALL stores a backup of both snapshots in IndexedDB.
- Save requests include the last observed `updated_at`; the Edge Function checks for a newer server save and returns a conflict response rather than knowingly overwriting a newer copy. This is a read-then-write guard, not a fully atomic database compare-and-swap; a very narrow simultaneous-write race is not ruled out.
- Graphics and sound preferences remain device-local. Signing out does not delete local browser progress.

## Source review and checks for the 4.16.0 HTML

- Source review confirms the 4.15.0 build includes a visible-by-default full-screen Google sign-in gate.
- The gate is hidden only after a Google user session is present, the profile bootstrap succeeds, and any save conflict has been resolved.
- The main keyboard handler returns before processing gameplay input while authentication is not ready.
- The existing Google OAuth, profile bootstrap, cloud save, save-conflict resolution, manual sync, and sign-out handlers remain in place.
- The browser source contains the Supabase publishable key; no Google Client Secret or Supabase service-role key is embedded.
- This is a source-level review, not a browser execution or end-to-end OAuth test. Live Google sign-in remains blocked until the OAuth provider is configured.

### Backend status and remaining verification

- Supabase project `STARFALL` is `ACTIVE_HEALTHY`.
- Edge Function `starfall-account` is active at version 10. It contains the authenticated profile-bootstrap action and a stale-save check for Google cloud writes.
- The browser Google OAuth flow has not been validated end-to-end in a real Google session. Because authentication is now mandatory, the game remains locked until the owner configures and verifies the Google OAuth Web Client ID/Secret and application redirect allowlist in Google Cloud and Supabase. These credentials were not supplied to this build session and have not been embedded in source.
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


## 4.16.0 verification notes

- Static source checks confirmed both combat-form render paths, the form-picker event handler, per-account metadata persistence, seal-driven Ship / Anime visuals, and animated map-scene layers.
- The inline JavaScript passed a syntax parse check after the update.
- This was not a live browser playthrough. The mandatory Google sign-in provider still requires the owner-configured OAuth credentials described above; gameplay after sign-in and the visual animations should be verified in the deployed browser build.
