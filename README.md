# STARFALL: LAST SIGNAL

A sci-fi action-survival browser game created by **Happy**.

## Play the public test build

**HTTPS play page:** https://raw.githack.com/helleontn-droid/starfall-public/main/index.html

This is a public development preview served from the repository's `main` branch. It does not require a game account to play. The preview host is a third-party service and is not the permanent production host.

For a stable long-term address, GitHub Pages deployment is prepared in this repository. A repository administrator must enable **Settings → Pages → Build and deployment → Source: GitHub Actions** once. After a successful deployment, the permanent site address will be:
`https://helleontn-droid.github.io/starfall-public/`

## Game

- Sci-fi action-survival with five sectors and 50 waves.
- Eight selectable characters / awakened bloodlines.
- Boss encounters and progression.
- Browser guest saves; optional co-op requires an internet connection.

## Save and account options — build 4.14.0

- **Guest mode remains available.** Progress continues to save locally in the browser, so players do not have to sign in.
- **Optional Google sign-in** is integrated through Supabase Auth. After the Google provider is configured in the Supabase dashboard, players can use the Google button in the main menu.
- Google cloud saves include the existing hangar/meta data, the resumable run, auto-skip preference and best score. A signed-in player can request a manual sync or sign out; signing out does not delete the local save.
- If both the current browser and Google account contain different progress, STARFALL asks which copy to keep and backs up both copies in the browser's IndexedDB before replacing local progress.
- The CrazyGames Data Module adapter remains available on CrazyGames domains. Google sign-in is an additional option, not a replacement for guest play or the platform save path.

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

The game is a standalone HTML5 build in `index.html`. Static code checks and known limitations are recorded in [QA_REPORT.md](./QA_REPORT.md). The Google OAuth client credentials have not yet been configured, so the Google sign-in flow still requires owner setup and a live OAuth test. Full browser gameplay, co-op networking, and platform SDK cloud-save behavior still need live testing.

The CrazyGames SDK adapter is included, but STARFALL has **not** been approved or listed by CrazyGames. Yokily's listing is also pending its review.

Created by Happy.
