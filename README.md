# weather-alerts-mirror

The mirror publishes three GeoJSON FeatureCollections:

- `alerts.geojson`: full snapshot.
- `alerts-on-screen.geojson`: display-filtered alerts.
- `alerts-flood.geojson`: flood-only subset of the display feed, preserving original geometry and properties. An empty collection is published when there are no matching alerts.

The flood-only file is intended for clients that do not display other weather alerts.
