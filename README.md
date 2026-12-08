# bessco.games

The website of Bessco Games for Christmas Tree Decorator, served by GitHub Pages from the `main` branch. Everything here is public.

| Address | File |
| --- | --- |
| https://bessco.games/ | `index.html` |
| https://bessco.games/privacy/ | `privacy/index.html` |
| https://bessco.games/support/ | `support/index.html` |
| https://bessco.games/app-ads.txt | `app-ads.txt` |

Plain HTML and one stylesheet: no build step, scripts, cookies, trackers or outside fonts. A push to `main` publishes.

## Rules

- The privacy policy must match what the game really does. Change it, and its date, together with the game.
- `app-ads.txt` must stay at the root. Its line is the one AdMob shows under Apps, app-ads.txt. AdMob can verify it only after a store listing with this website is live.
- Links between pages are relative, so the pages also open from a folder.
- No comments in code.

## Domain

`CNAME` holds `bessco.games`. The domain is at Cloudflare; these records are **DNS only** (not proxied), so GitHub can issue the certificate. No wildcard records.

| Type | Name | Value |
| --- | --- | --- |
| A | `@` | `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153` |
| AAAA | `@` | `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153` |
| CNAME | `www` | `bessco-games.github.io` |
| TXT | `_github-pages-challenge-Bessco-Games` | GitHub's code from the organization's Settings, Pages (proves the domain is ours; keep it) |
