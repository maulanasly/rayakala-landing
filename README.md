# Rayakala Landing

Personal homepage for **rayakala.id** (canonical, + **rayakala.ink** alias) — intentionally light.

Stack: **Rust (Axum 0.8) + vanilla HTML/CSS/JS** (no npm, no bundler, no DB).
Static files are embedded into a single ~2 MB binary via `rust-embed`, served behind nginx.

## Quickstart

```bash
cargo run
```

Open http://localhost:5001. `GET /health` → `{"status":"ok"}`.

## Project layout

```
src/          Axum routes (health + embedded static with cache headers)
static/       index.html, css/site.css, js/site.js, favicon.svg, robots.txt
tests/        health + static serving tests
deploy/       turaes app + nginx site (apex+www -> 127.0.0.1:5002)
scripts/      nginx / TLS
docs/         DEPLOY.md
```

## Editing copy

All page copy lives in `static/index.html`. Contact email is
`support@rayakala.id`; live tools are `https://kas.rayakala.id/`,
`https://hitung.rayakala.id/`, `https://pantura.rayakala.ink/` and
`https://rinci.rayakala.id/` (invite only).

## Development

```bash
make verify   # clippy + fmt + tests (run before every commit)
make build    # release binary
```

Live app: `https://rayakala.id/` (canonical; `https://rayakala.ink/` aliases the same binary, both apex+www behind nginx), money app (Kas) at `https://kas.rayakala.id/` (legacy `https://money.rayakala.ink/`), investment calculators (Beruang) at `https://hitung.rayakala.id/`.

## License

MIT — see [LICENSE](./LICENSE).
