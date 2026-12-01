<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">UFC Rankings, Fight Cards, Results & Round-by-Round Stats in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-ufc/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-ufc/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-ufc/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-ufc?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/ufc/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-ufc</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

UFC rankings, fight cards, results, and round-by-round fight statistics as ordinary
DuckDB tables. `vgi-ufc` fetches data on demand from UFC's official live-data feed (fight
cards, results, judges' scorecards, per-round statistics), ufc.com (official rankings) and
ESPN (UFC, PFL and Bellator event calendars and fighter careers). It requires no
credentials and does not rehost or persist any dataset.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/ufc/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/products/orchard/orchard-banner-dark.png">
      <img src="https://query.farm/media-kit/products/orchard/orchard-banner-light.png" alt="Documentation and hosting on Orchard: every function and table with runnable examples; run it yourself or let Query.Farm host it" width="640">
    </picture>
  </a>
</p>

## Quick start

```sql
SET allow_extension_repositories = 'allowed';

CREATE EXTENSION REPOSITORY IF NOT EXISTS query_farm
    WITH PREFIX 'https://duckdb-extensions.query.farm';

INSTALL vgi FROM query_farm;
LOAD vgi FROM query_farm;

ATTACH 'ufc' AS ufc (
  TYPE vgi,
  LOCATION 'uvx --from git+https://github.com/Query-farm/vgi-ufc@v0.3.1 vgi-ufc'
);

-- The official rankings list a champion in every weight class.
SELECT count(*) >= 8 AS has_champions
FROM ufc.main.current_rankings
WHERE is_champion AND NOT pound_for_pound;

-- ESPN lists UFC events for the current year.
SELECT count(*) > 0 AS populated FROM ufc.main.current_season_events;

-- The UFC feed records Gabriel Bonfim's KO/TKO win in the 2025-11-08 main
-- event.
SELECT winner_name, method, ending_round
FROM ufc.main.fight_results(1291)
WHERE fight_order = 1;
```

## Documentation

- **[Orchard: UFC Rankings, Fight Cards, Results & Round-by-Round Stats](https://query.farm/products/orchard/connectors/ufc/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/ufc/#catalog): the full list of functions and tables with their arguments and columns.
- [Executed notebooks](notebooks/README.md): worked analyses using the published worker.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```sh
make check   # everything CI runs: lint, unit tests, SQL tests, metadata lint
```

## License

MIT, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
