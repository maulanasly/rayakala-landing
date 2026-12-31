# Running the landing page

Server: `43.173.12.145` (`tencent-2`), shared with beruang, pantura and others.
Sites: `rayakala.id`, `rayakala.ink` and `www` of both, through nginx to
`127.0.0.1:5002`. [turaes](https://github.com/maulanasly/turaes) runs it as the app
`landing`; its control plane is on the Pi. No database.

| What | How |
|---|---|
| Ship | merge to `main`; it is live a few minutes later |
| Last build | on the Pi: `turaes app follow landing` |
| Undo a deploy | **Roll back** in the turaes dashboard, or on the Pi: `turaes app rollback landing` |
| Changed `deploy/turaes.yaml` | on the Pi: `turaes apply -f turaes.yaml`, then `turaes app deploy landing` |
| Logs | on the server: `journalctl -u landing -f` |

`.github/workflows/deploy.yml` uploads the build to `builds.rayakala.ink`, and turaes
fetches it. GitHub stores no key for this. If a build does not answer `/health`,
turaes goes back to the one before. Changes to only the docs are not deployed.

On the Pi, load turaes' settings first, as root: `set -a; . /etc/turaes/turaes.env`.

## Create the app

1. On the server, add `landing=maulanasly/rayakala-landing@main:deploy.yml` to
   `TURAES_BUILDS_SOURCES` in `/etc/turaes/builds.env`, then
   `systemctl restart turaes-builds`.
2. Copy `deploy/turaes.yaml` to the Pi and run there:

   ```bash
   turaes apply -f turaes.yaml
   turaes app follow landing --url https://builds.rayakala.ink --token-file <read token>
   ```

   The build store has one read token for all apps.

## nginx (second site)

`deploy/nginx-rayakala-landing.conf` → `/etc/nginx/...` proxies `:80` for
`rayakala.ink + www + rayakala.id + www` to `127.0.0.1:5002`. Refresh with:

```bash
scp scripts/setup-nginx.sh deploy/nginx-rayakala-landing.conf root@43.173.12.145:/tmp/
ssh root@43.173.12.145 "bash /tmp/setup-nginx.sh"
```

## Domain + TLS (apex + www, .ink + .id)

DNS (all `A` → `43.173.12.145`):

| Host | Status |
|---|---|
| `rayakala.ink` (`@`) | ✅ |
| `www.rayakala.ink` | ✅ through the `*` record |
| `rayakala.id` (`@`) | ✅ |
| `www.rayakala.id` | ✅ |

Page content is canonical on `.id` (`og:url`, `robots.txt` sitemap, footer);
`.ink` serves the identical binary as an alias. Outbound tool links point at
the newest domains: Beruang kalkulator at `https://hitung.rayakala.id/`,
money app (Kas) at `https://kas.rayakala.id/` (legacy `money.rayakala.ink`).

Run once as `root` (needs `tcp/80` + `tcp/443` open):

```bash
scp deploy/nginx-rayakala-landing.conf scripts/setup-nginx.sh scripts/setup-tls.sh root@43.173.12.145:/tmp/
ssh root@43.173.12.145 "bash /tmp/setup-nginx.sh && DOMAIN=rayakala.ink EMAIL=gi.creatorz@gmail.com bash /tmp/setup-tls.sh"
```

`setup-tls.sh` defaults to `-d rayakala.ink -d www.rayakala.ink -d rayakala.id -d www.rayakala.id --redirect`.
To expand an existing cert (already issued for `.ink` only), just re-run the
same command — certbot `--nginx` will expand it to cover all four names.
Verify:

```bash
curl -f https://rayakala.ink/health
curl -f https://www.rayakala.ink/health
curl -f https://rayakala.id/health
curl -f https://www.rayakala.id/health
curl -I http://rayakala.ink/   # expect 301 → https
curl -I http://rayakala.id/    # expect 301 → https
```
