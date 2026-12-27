# ibeatkids

![the site, fully rendered](docs/screenshot.png)

ibeatkids.com was a fan site for the minecraft youtuber gamerboy80. it's dead now, so i rebuilt it from the wayback machine (homepage from the 2025-08-14 snapshot, assets from the 2024-03-16 crawl) and stuck a backend behind it so the counters show real numbers instead of whatever the crawler happened to see last. the backend started as a [bend2](https://github.com/bendlang/bend) (2.0.38) build and now lives in [blood](https://github.com/anomalyco/blood) (blood/ in this repo).

the original frontend js polls a few json endpoints, so the server implements those with the exact response shapes the archived code expects. it only queries the public stuff:

- youtube: the channel rss feed for the latest video, plus a channel page scrape for subs (youtube only shows rounded counts, so 687.0k it is)
- twitch: unauthenticated gql, one query gets followers and live status
- twitter: fxtwitter, because twitter's own endpoints 429 half the internet. it randomly 404s about one time in four so it retries

if an upstream dies you get the last good response (`stale`), and if there's no cache at all it falls back to the archived 2024 data (`seed`). every response carries an `X-Upstream-Status` header telling you which of the three you got. `/api/status` shows the gory details.

## run

you need the `blood` toolchain (v0.0.24) plus `curl`, nothing else. build once, then run:

```sh
cd blood
blood test                        # 27 unit tests
blood build ibeatkids.main -o ibeatkids-blood
cd ..
./blood/ibeatkids-blood
./blood/ibeatkids-blood -addr 127.0.0.1:16712
IBEATKIDS_ADDR=127.0.0.1:16712 ./blood/ibeatkids-blood
```

flags if you don't like the defaults (a flag beats the env var):

- `-addr` listen address (default `127.0.0.1:16711`, or `$IBEATKIDS_ADDR`)
- `-web` static root (default `web`)
- `-data` where last-good responses get cached (default `data`)

### how it's put together

```
blood/clock.blood     rfc3339 (+ parse), "3 weeks ago", 687.0k, 163,777
blood/text.blood      percent-escapes, path cleaning, html entities, json string scanning
blood/upstream.blood  youtube rss + channel page scrape, twitch gql, fxtwitter, mediafire
blood/store.blood     seed -> disk -> live state per source, last-good on failure, data/*.json
blood/main.blood      flags, routing, the api handlers, static files, the refresh cadence
```

it's blood's `pkg/http` server over a shared state service: each request is handled in its own worker, and every data endpoint refreshes its source at most once per five minutes (worker-isolated, so a slow upstream never stalls the site). there is no regex engine, so every expected pattern is a little scanner; https goes through `curl`.

## deploy

`deploy/` has a systemd unit and a caddy site block, both with placeholders to fill in. put your user and paths in the unit, point caddy at the listener, reload, done. the unit runs the `blood/ibeatkids-blood` binary from the repo dir. it needs curl on the `PATH`. the frontend refetches at most every 5 minutes (the `time` field is now + 5min and the js localStorage-caches off it), so that's the worst case lag on the numbers.

## endpoints

| path | what |
|---|---|
| `GET /api/youtube` | channel info + latest video, the shape `update.js` wants |
| `GET /api/youtube/latestvideo` | same video, flatter shape, `cache_refresh_in: 300000` |
| `GET /api/twitter` | followers for `@gamerboy8O` (that's a zero, the real handle is `gamerboy80`) |
| `GET /api/twitch` | followers for `gamerboy80twitch` |
| `GET /api/twitch/islive` | live status + viewer count, only ever `true` if the data is actually fresh |
| `GET /download/shortsword` | 302 to a freshly resolved mediafire direct link |
| `GET /api/status` | per-upstream diagnostics |
| everything else | static, with `try_files`-style fallback to `index.html` like the original |

## the texture pack situation

the old download button was a bit.ly shortlink to a mediafire page, and mediafire regenerates the direct download token on every page load, so any hardcoded link rots within minutes. instead the button now hits `/download/shortsword`, which scrapes a fresh link off the mediafire page and redirects you to it.

the file itself checks out: 36.74 MB zip, uploaded 2016-08-21 (matches the date on the site), starts with `PK\x03\x04`, and the central directory lists `pack.mcmeta` and the sword textures. it's the real 1.8 short sword pack by TBNRnorton, not some reupload.

## archive quirks

the wayback crawl is imperfect and i kept it authentic on purpose:

- `web/robots.txt` and `web/sitemap.xml` are actually html pages. the origin server served `index.html` for everything back then, and that's what got captured
- the original `/Texturepack` zip was truncated at exactly 1 MiB by the crawler, so it's not hosted (the homepage never linked it directly anyway)
- `web/cape.html` and `web/src.html` still reference dead cloudflare scripts from the original capture

> [!NOTE]
> the site design, frontend and all the assets belong to the original author (reggs per the site footer), not me. i just made it load again.
