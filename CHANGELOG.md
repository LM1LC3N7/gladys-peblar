# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.5] - 2026-12-08

### Changed

- Cover: the official logo of Peblar (with its trademark notice)

## [0.1.4] - 2026-12-03

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.1.3] - 2026-10-23

## [0.1.2] - 2026-10-21

### Fixed

- A stop that overtook a start or a current in flight, whose resend then
  failed (5xx, silence, unreachable), is now reaffirmed by the next reads: the
  charge no longer resumes when that command lands after the stop.
- "Stop charging" is no longer refused after a restart before the first read
  (a 429/5xx pause or a block kept in `/data`, the charger down): the serial
  last read at the address is kept in `/data`; Start and the current wait for
  a read. With the API token, a stop also goes during a block.
- The follow-up reads of several commands are no longer stacked (one series
  pending at a time).
- During a 5xx pause, a refused command says "server error", not "slow down".
- Credentials pasted in the address (`user:password@`) are ignored and never
  shown back in the status.
- After a restart, the charger kept in `/data` is shown offline whenever it
  cannot be read (no credentials, an answer without a serial, a pause or a
  block), never left "charging", never "not read any more".
- With the password only, a login that never reached the charger is tried
  again sooner; the docs and the password field say how long a stop waits
  without the token and recommend the token for the commands.
- A stop is reaffirmed only when the command it overtook may still land
  after it; a 429 on a resend keeps the watch until the first read after the
  pause; the docs say that a start from the Peblar app or OCPP within the
  90 s watch is cancelled.
- A bound missing from one web answer keeps the last one read; the minute
  between two currents survives a restart; a second stop pressed while the
  first waits to be sent again goes itself, and never cancels the resend of
  the first (only a start or a current sent after the stop does).

## [0.1.1] - 2026-10-19

### Added

- Peblar chargers read over their local REST API (no cloud), with the API
  token or the password of the web interface: one device, keyed by its serial
  number.
- State, connector and charging state (charging-station category), vehicle
  plugged in, power (total and per phase), current and voltage per phase,
  energy of the session and total energy (plain sensors, never an energy
  index), charge current limit asked and applied, what limits it, error,
  warning and forced single phase (read only).
- Start and stop buttons and a charging current list (6 A to a ceiling of 16
  A by default, lowered by the installation limit and the rated current read
  from the charger with the password), refused unless "Allow the commands" is on (off by default). Start
  refused without a vehicle plugged in; one current change a minute; "Stop
  charging" never held back (not by a command in flight, the minute, a 429
  pause or a failed read).
- Reads every 30 s (configurable); failures retried after 30 s to 5 minutes;
  429 and 5xx pause, kept in `/data`; a refused token or password is tried
  again after 15 min, 1 h, then every 6 h, kept in `/data` (no secret in it).
- A stop sent within 90 s of a command left without confirmation is sent
  again (twice at most) if a read shows a current again; the ceiling uses the
  installation limit, never the user-defined limit; an interval change no
  longer logs in again; the token and the password travel in clear over HTTP
  on the local network (said in the docs).
- "Test the connection" button; documentation in English and French;
  `LICENSE` and `THIRD_PARTY_NOTICES.md` shipped in the image.

[Unreleased]: https://github.com/LM1LC3N7/gladys-peblar/compare/v0.1.5...HEAD
[0.1.5]: https://github.com/LM1LC3N7/gladys-peblar/compare/v0.1.4...v0.1.5
[0.1.4]: https://github.com/LM1LC3N7/gladys-peblar/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/LM1LC3N7/gladys-peblar/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-peblar/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-peblar/releases/tag/v0.1.1
