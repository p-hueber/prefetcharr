# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- `media_server.exclude_users` option to prevent selected users from
  triggering prefetches, even when they are also in `media_server.users`.

### Security

- Update dependencies to fix `serde_json` `RawValue` validation and stack
  overflow issues (RUSTSEC-2026-0649, RUSTSEC-2026-0650, RUSTSEC-2026-0659) and
  a stack overflow in `url::Url::origin()` (RUSTSEC-2026-0592).


## [1.7.1] - 2026-10-29

### Changed

- Plex: the notifications WebSocket verifies TLS certificates against the
  system trust store, like all other connections.

### Security

- Update dependencies to reject distrusted emSign intermediates
  (RUSTSEC-2026-0382, RUSTSEC-2026-0383) and fix unsound `tokio::AsyncFd`
  constructors (RUSTSEC-2026-0386).


## [1.7.0] - 2026-10-17

### Added

- `apply_tag` option to tag series when episodes are prefetched.
- `prefetch_num` accepts a percentage of the current season (e.g. `"50%"`).

### Fixed

- Tautulli: playing movies or other non-episode media no longer logs a
  deserialization warning on every poll.


## [1.6.2] - 2026-07-19

### Changed

- Improve support for unprivileged users in Docker.


## [1.6.1] - 2026-05-01

### Fixed

- `append_to_queue` no longer appends episodes that are already in the library.
  Re-enqueueing existing files conflicted with clients (e.g. Emby) that resolve
  "next up" locally and could cause out-of-order or duplicate playback.


## [1.6.0] - 2026-04-29

### Added

- New experimental config option `append_to_queue` (default off). When enabled,
  prefetcharr appends the upcoming episodes to the player's active play queue on
  the media server. Not fully supported by all clients. Not possible with
  Tautulli.

### Fixed

- `log_level` settings below `Info` (`Debug`, `Trace`) are now honored. The
  `tracing` formatter's built-in `Info` cap was overriding the configured
  level.


## [1.5.0] - 2026-04-03

### Changed

- Restore the `monitored` state of individual episodes when monitoring the last
  season to catch new announcements.
- When `request_seasons` is enabled, only search for the requested episodes
  individually if their season is still airing instead of searching the full
  season.

### Fixed

- Specials don't trigger monitoring of future episodes.
- Try all season searches before reporting an error instead of stopping at the
  first failure.


## [1.4.0] - 2026-01-04

### Added

- Ignore specials (season 0).


## [1.3.0] - 2025-11-25

### Added

- Add support for Tautulli as a way to connect to Plex. ([@daniel-tp](https://github.com/daniel-tp))
- New config option `exclude_tag` to ignore series by Sonarr tag.

### Changed

- Docker: No need to set `PREFETCHARR_CONFIG` when providing config as file.


## [1.2.0] - 2025-09-11

### Added

- Log level configurable via TOML instead of RUST_LOG variable.

### Fixed

- Correctly monitor seasons of mixed monitoring state. ([@jon4hz](https://github.com/jon4hz))


## [1.1.0] - 2025-08-05

### Added

- `request_seasons` can be set to `false` to request single episodes.

### Changed

- Configuration is done through a TOML file instead of environment variables and
  CLI parameters. This change is backwards compatible.

### Removed

- Unmaintained Unraid instructions and template.


## [1.0.0] - 2025-03-18

### Removed

- Remove deprecated `--jellyfin-url` and `JELLYFIN_API_KEY` options.


## [0.10.0] - 2025-02-16

### Added

- Optional allow list for media server libraries. 

### Changed

- TLS root certificates are no longer compiled in but provided by the platform.
  

## [0.9.0] - 2025-01-04

### Added

- Add an optional setting to retry the initial connection probing. This is
  always set by the Dockerfile.


## [0.8.2] - 2024-12-01

### Fixed

- Use the correct episode count from Sonarr to not consider monitored episodes
  as downloaded.

### Added

- Add a Docker template for Unraid. ([@f0rc3d](https://github.com/f0rc3d))


## [0.8.1] - 2024-10-31

### Fixed

- Plex sessions were not detected since 0.8.0.


## [0.8.0] - 2024-10-20

### Added

- Optional allow list for media server users. ([@aksiksi](https://github.com/aksiksi))


## [0.7.4] - 2024-10-07

### Changed

- Update dependencies (`futures-util` got yanked for soundness issues)


## [0.7.3] - 2024-05-27

### Fixed

- Fix an issue where the second season is not requested under specific
  circumstances.

### Changed

- Update dependencies.


## [0.7.2] - 2024-04-30

### Added

- Add license text files.

### Changed

- Update dependencies.


## [0.7.1] - 2024-04-17

### Fixed

- Fix an authentication issue with Sonarr.


## [0.7.0] - 2024-04-14

### Added

- Trigger on pilot episodes.
- Probe all connections at startup.

### Changed

- Better reporting of errors returned by Sonarr or the media server.
- Put all API keys into request headers instead of URL queries and never log
  them.


## [0.6.0] - 2024-04-06

### Added

- Docker images are published to Docker Hub as `phueber/prefetcharr:latest`.

### Changed

- Always log to `stderr`, regardless of the `--log-dir` flag.
- Only log with ANSI colors if `stderr` is a terminal.
- Use rustls instead of openssl.
- Reduce binary and docker image size.


## [0.5.1] - 2024-04-03

### Changed

- Set the default log level to `INFO`.

### Fixed

- Skip over malformed series from Sonarr but search the rest.
- Treat the `statistics` field of a season in Sonarr as optional.


## [0.5.0] - 2024-04-02

### Added

- Add Plex support.
- Log version.

### Changed

- Search series by name if tvdb id is not available.


## [0.4.0] - 2024-03-15

### Added

- Specify a minimum supported rust version.
- Add Emby support.

### Changed

- Update dependendencies.
- CLI interface changed to accomodate Emby.

### Deprecated

- `--jellyfin-url`, `--jellyfin-api-key` and `JELLYFIN_API_KEY`


## [0.3.0] - 2024-01-07

### Added

- New command-line option `--remaining-episodes` to control when the next
  season is searched.
- Set the new "monitor new seasons" option of Sonarr v4 when watching the
  last season.

### Changed

- Dockerfile exposes all command-line arguments via environment variables.


## [0.2.0] - 2024-01-03

### Changed

- Process a given season only once. Remember this for seven days or until the
  program is restarted.
- Do not ignore seasons that are already monitored.
- Make sure the series is monitored when monitoring a season.
- Ignore seasons that were downloaded already.
