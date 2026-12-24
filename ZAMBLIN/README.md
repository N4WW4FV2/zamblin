# ZAMBLIN

A family arcade with Sky Hop, Mole Rush, character outfits, Barra, SUPER forms and two hidden hallway scenes.

## Quick start

1. Create a private GitHub repository. Put `index.html` and `wrangler.toml` together at the top level. If you downloaded the ZIP, extract it before uploading. Keep the two filenames unchanged.
2. In [Cloudflare](https://dash.cloudflare.com/), go to **Workers & Pages**, choose **Create application**, connect **GitHub**, and select your repository. Use a **Worker** for the shared game.
3. Use the settings below, then choose **Save and Deploy**.

| Setting | Value |
| --- | --- |
| Worker name | `zamblin` |
| Root directory | Repository root |
| Build command | Leave blank |
| Deploy command | `npx wrangler deploy` |

4. In the Worker's **Settings** under **Variables and Secrets**, add a runtime variable of type **Secret** named `ZAMBLIN_ADMIN_PIN`. Enter your chosen PIN as text, including any leading zero, and deploy the change. Keep the PIN out of the repository and build logs.
5. Open the deployed game. Choose **Switch player**, select the locked character and enter the PIN. In **Leaderboard**, ADMIN can reset one game or all games after confirmation. Earned props and SUPER forms survive the reset.

## Family access and zamblin.com

The PIN protects ADMIN actions only. The game lets any visitor choose a cousin, play, set records and change outfits. The GitHub repository's privacy setting controls access to the source. The deployed address has separate access settings.

For family-only play, [set up Cloudflare Access](https://developers.cloudflare.com/workers/configuration/routing/workers-dev/#manage-access-to-workersdev) for the Worker and allow only your family. Cover the workers.dev address and any custom domains. Check the game in a signed-out browser before sharing it.

When your domain is ready on Cloudflare, open the Worker and go to **Settings → Domains & Routes → Add → Custom Domain**. Enter `zamblin.com`. This package leaves your current domain and existing website untouched.

## What gets saved

- **Cloudflare deployment** — One SQLite-backed Durable Object named by the Worker holds this family's scores and outfits across devices. The initial deployment creates fresh storage. Keep the Worker name and binding unchanged for future releases. Existing hosted records and login sessions are excluded from this export.
- **HTML opened directly or hosted as a static page** — The two games, characters and animations work independently. Scores and outfits stay in the current browser when local storage is available. ADMIN and shared scores need the Worker. Local scores stay separate from the online game.

## How the two files work

The HTML includes the artwork, fonts, game code and an inert Worker section. The Wrangler build separates the server code into `.zamblin/worker.mjs` and puts the browser page in `.zamblin/public/`. These are generated files. Keep the pair of `ZAMBLIN_WORKER` markers in the original HTML intact. Deploy from the repository root.

To test on a computer with Node.js 22.13 or later, run `npx wrangler dev --local`. To check the package without publishing, run `npx wrangler deploy --dry-run`. The export was tested with Wrangler 4.92.0.

See Cloudflare's guides to [GitHub builds](https://developers.cloudflare.com/workers/ci-cd/builds/), [runtime secrets](https://developers.cloudflare.com/workers/configuration/secrets/), [SQLite-backed Durable Objects](https://developers.cloudflare.com/durable-objects/get-started/), and [custom domains](https://developers.cloudflare.com/workers/configuration/routing/custom-domains/).
<!-- Redeploy v1.0 -->
