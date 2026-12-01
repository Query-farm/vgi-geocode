<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">Offline Reverse Geocoding — Point to City, Country & Timezone in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-geocode/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-geocode/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-geocode/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-geocode?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/geocode/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-geocode</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

A [VGI](https://query.farm) worker that brings **offline reverse geocoding**
into DuckDB/SQL. Give it a latitude/longitude and it returns the **nearest
place, country, admin regions and IANA timezone** — as plain SQL scalar
functions, with **no API keys and no network calls**. It is backed by two
bundled spatial databases: [`reverse_geocoder`](https://pypi.org/project/reverse_geocoder/)
(a GeoNames cities KD-tree; **LGPL-3.0**) and
[`timezonefinder`](https://pypi.org/project/timezonefinder/) (offline IANA
timezone polygons; MIT).

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/geocode/">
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

ATTACH 'geocode' AS geocode (
  TYPE vgi,
  LOCATION 'uvx --from git+https://github.com/Query-farm/vgi-geocode@v0.5.0 vgi-geocode-worker'
);

-- Enrich a set of coordinates with nearest city and ISO-3166 country code.
SELECT lat, lon, geocode.main.nearest_city(lat, lon) AS city,
  geocode.main.country_code(lat, lon) AS country
FROM (
  VALUES (40.7128, -74.0060),
  (48.8566, 2.3522),
  (35.6762, 139.6503)
) AS t(lat, lon);

-- Count coordinates per country by reverse-geocoding to a country code.
SELECT geocode.main.country_code(lat, lon) AS country, count(*) AS n
FROM (VALUES (40.7, -74.0), (34.0, -118.2), (48.8, 2.35)) AS t(lat, lon)
GROUP BY country
ORDER BY n DESC;

-- Keep only points within 1000 km of Paris using the haversine distance.
SELECT name,
  round(geocode.main.distance_km(lat, lon, 48.8566, 2.3522)) AS km_to_paris
FROM (
  VALUES ('London', 51.5074, -0.1278),
  ('New York', 40.7128, -74.0060)
) AS t(name, lat, lon)
WHERE geocode.main.distance_km(lat, lon, 48.8566, 2.3522) < 1000;
```

## Documentation

- **[Orchard: Offline Reverse Geocoding — Point to City, Country & Timezone](https://query.farm/products/orchard/connectors/geocode/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/geocode/#catalog): the full list of functions and tables with their arguments and columns.
- [Executed notebooks](notebooks/README.md): worked analyses using the published worker.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## License

MIT, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
