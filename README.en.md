# TV-Matrix-Core

Automated TVBox / M3U source aggregation, health validation, and GitHub Pages publishing.

TV-Matrix-Core discovers public TVBox configuration sources (GitHub code search and configured public index pages), validates every candidate with concurrent HTTP checks and content parsing, scores them with a 0–100 health score, and publishes only the best-scoring, currently-online sources as ready-to-use JSON / M3U endpoints on GitHub Pages. Everything runs unattended in GitHub Actions twice a day.

## Published endpoints

- Site: `https://ly****yr.github.io/tv-matrix-core-tvbox-github-pages/`
- Combined aggregation: `https://ly****yr.github.io/tv-matrix-core-tvbox-github-pages/output/warehouse.json`
- 18+ aggregation: `https://ly****yr.github.io/tv-matrix-core-tvbox-github-pages/output/adult-warehouse.json`
- TVBox JSON: `https://ly****yr.github.io/tv-matrix-core-tvbox-github-pages/output/tvbox.json`
- Live M3U: `https://ly****yr.github.io/tv-matrix-core-tvbox-github-pages/output/live.m3u`
- 18+ M3U: `https://ly****yr.github.io/tv-matrix-core-tvbox-github-pages/output/adult-live.m3u`
- All online sources: `https://ly****yr.github.io/tv-matrix-core-tvbox-github-pages/output/all-lines.json`

Current totals, online rate, and per-source scores are rendered into [README.md](README.md) on every run.

## How it works

1. `config/sources.yml` defines fixed sources, discovery pages, validation behavior, scoring weights, and output limits.
2. The pipeline discovers extra candidates from public pages (respecting `robots.txt`), filters sleeping sources, validates active candidates, scores them, and writes the artifacts.
3. Validation uses async HTTP with retries and timeouts, sniffs and parses TXT / M3U / TVBox JSON content, and optionally probes TCP ports for high-priority sources.
4. The 0–100 health score combines recent success rate, lifetime success rate, latency, and content quality.
5. Outputs are written atomically, backed up with rotation (`rollback` restores the previous set), rendered into README.md and the static site in `public/`.
6. `.github/workflows/matrix.yml` runs the pipeline in four shards on a schedule (`15 2,14 * * *`) and on demand, then commits the generated results and deploys GitHub Pages.

## Local usage

```bash
python -m pip install -r requirements.txt

# Run the full pipeline
python -m tv_matrix.cli run --config config/sources.yml

# Validate a single source URL
python -m tv_matrix.cli validate --url https://example.com/tvbox.json

# Restore the previous output set
python -m tv_matrix.cli rollback
```

Development dependencies and tests:

```bash
python -m pip install -r requirements-dev.txt
python -m pytest -q
```

## For AI coding assistants

The architecture, data flow, module boundaries, extension points, and safety rules for working on this repository with Codex or other coding agents are documented in [AI_ARCHITECTURE.md](AI_ARCHITECTURE.md).

## License

[MIT](LICENSE)
