# Changelog

All notable changes to this integration are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and this
project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Unreleased

### Added

- The integration is listed under *Energy → Meters & monitoring* and *Plugs & switches* when
  browsing the Marketplace.

### Fixed

- Statistics no longer stay stuck when the integration is reloaded in the same hour in
  which a device delivered its first readings, or its first readings after several hours
  offline. The import now falls back to the full history when the catch-up finds no stored
  hour to continue from.

## 1.0.1 - 2026-11-04

### Changed

- The integration is part of the catalog of the Home Assistant Marketplace, which replaces
  HACS from Home Assistant 2026.11. Search for *OBI ENERGY TRACKER* under
  **Settings → Marketplace**, adding a custom repository is no longer needed. On older
  versions it is in the HACS default store. An existing custom repository entry keeps
  working.
- The repository moved to
  [energy-tracker-integration-home-assistant](https://github.com/OBI-Smart-Technologies/energy-tracker-integration-home-assistant),
  because HACS does not admit repository names containing "hacs". GitHub redirects the old
  address, so existing HACS installations keep updating.

## 1.0.0 - 2026-10-07

### Changed

- First stable release. The integration leaves the beta, with no functional changes since 0.2.0.
- Requires `obi-energy-tracker` 1.0.0.

## 0.2.0 - 2026-09-29

### Fixed

- Energy costs can be tracked again. The Energy dashboard offers no static or entity price
  for the imported statistics, so the integration now reads the electricity price and the
  feed-in compensation set in the OBI app for each device and writes a cost statistic in
  euros next to each consumption and feed-in statistic. Like the app, the costs always use
  the current price, for the imported history too, and a changed price reprices the whole
  history.
- Devices added to the OBI account later get their statistics and history within one poll
  instead of only after the next restart.

### Changed

- Requires `obi-energy-tracker` 0.2.0.

## 0.1.1 - 2026-09-24

### Fixed

- Sensors and outlets are linked to their bridge through the device id, as Home Assistant
  2026.9 expects. The previous identifier-based link is deprecated and stops working in
  Home Assistant 2027.8.
- Devices added to the OBI account later are linked to their bridge as well, and the
  firmware version shown on a device follows its updates.

## 0.1.0 - 2026-09-24

First public beta release.

### Added

- Config flow with OBI sign-in (Keycloak OAuth2 with PKCE), reauthentication and a logout
  option flow.
- Automatic discovery of every bridge, sensor and outlet of the OBI account, refreshed
  every 5 minutes.
- Consumption and feed-in sensors in watt-hours, plus battery level, signal strength,
  bridge reception and online status per device.
- Import of the meter history from the OBI cloud as long-term statistics, so the Energy
  dashboard shows data from before the setup.
- Outlet switching.
- Bridge firmware updates with progress, including the vendor change log.
- Diagnostics download with tokens and device names redacted.
- German and English translations.
- Apache License, Version 2.0, with `NOTICE`; both files ship in the HACS archive.
