# STARFALL: LAST SIGNAL

A sci-fi action-survival browser game created by **Happy**.

## Play the public test build

**HTTPS play page:** https://raw.githack.com/helleontn-droid/starfall-public/main/index.html

This is a public development preview served from the repository's `main` branch. A Google account is required to enter the game; the preview host is a third-party service and is not the permanent production host.

For a stable long-term address, GitHub Pages deployment is prepared in this repository. A repository administrator must enable **Settings → Pages → Build and deployment → Source: GitHub Actions** once. After a successful deployment, the permanent site address will be:
`https://helleontn-droid.github.io/starfall-public/`

## Game

- Sci-fi action-survival with five sectors and 50 waves.
- Eight selectable characters / awakened bloodlines.
- Boss encounters and progression.
- Google-authenticated player profiles and cloud saves; co-op requires an internet connection.

## Gameplay visuals — build 4.16.0

- The mission setup restores the **PHI CƠ / ANIME** combat-form choice; the selected form is saved in the player's existing hangar metadata and follows the account save flow.
- Each of the three character seal layers adds visible combat-form details. Tu Tiên's first seal grants a flying-sword mount in Anime form and an awakened sword keel in Ship form; later seals add twin blades and a rotating celestial halo.
- The mission cards and route map now include animated planets, moons, rings, nebula clouds, glowing travel paths and a moving pilot marker instead of relying only on a static map picture.

## Sign-in and cloud saves — build 4.16.0

- **Google sign-in is mandatory.** A full-screen identity gate blocks the main menu and gameplay until Supabase confirms a Google session and finishes loading the player's STARFALL profile.
- Existing authenticated sessions may be restored on the same browser. If the session is missing or expired, the player must sign in with Google before continuing. There is no guest-play bypass.
- Google cloud saves include hangar/meta data, the resumable run, auto-skip preference and best score. Manual sync and sign-out remain available; signing out does not delete local recovery data, but it locks the game until the next Google sign-in.
- If this browser and the Google account contain different progress, STARFALL asks which copy to keep and backs up both snapshots in IndexedDB before replacing local progress.
- The CrazyGames Data Module adapter remains in the codebase; Google authentication is still required before entering STARFALL.

### One-time Google OAuth configuration

Google sign-in will not complete until the project owner configures OAuth credentials:

1. Create an OAuth 2.0 **Web application** client in Google Cloud.
2. Under **Authorized JavaScript origins**, add the origins used by the game:
   - `https://raw.githack.com`
   - `https://helleontn-droid.github.io` (when GitHub Pages is enabled)
3. Under **Authorized redirect URIs**, add the Supabase callback:
   `https://vhxnixwpmkcxjszphtcr.supabase.co/auth/v1/callback`
4. In Supabase → Authentication → Sign In / Providers → Google, enable Google and enter the Google Client ID and Client Secret.
5. In Supabase → Authentication → URL Configuration, allow these exact application redirect URLs:
   - `https://raw.githack.com/helleontn-droid/starfall-public/main/index.html`
   - `https://helleontn-droid.github.io/starfall-public/` (when GitHub Pages is enabled)

The Google consent configuration should include the standard `openid`, `email` and `profile` scopes. STARFALL does not request Google Drive access.

Never add the Google Client Secret or a Supabase service-role key to this repository or the game HTML. The browser uses only the project's publishable key.

## First move to try

1. Select **BẮT ĐẦU NHIỆM VỤ**.
2. Choose a game mode and a character.
3. Move with **WASD** or the arrow keys. Press **SPACE** to dash. The ship automatically attacks the nearest target.

Other controls: **E** energy pulse, **Q** missile, **R** ultimate.

## Build and review status

The game is a standalone HTML5 build in `index.html`. The mandatory Google sign-in gate is implemented, but the Google OAuth client credentials have not yet been configured, so players cannot complete sign-in until the owner finishes the Google Cloud and Supabase setup below. Full browser gameplay, co-op networking, the live OAuth flow, and platform SDK cloud-save behavior still need live testing. See [QA_REPORT.md](./QA_REPORT.md).

The CrazyGames SDK adapter is included, but STARFALL has **not** been approved or listed by CrazyGames. Yokily's listing is also pending its review.

Created by Happy.
