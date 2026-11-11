# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Go toolchain bumped to 1.27.4.

## [0.7.9] - 2026-10-19

### Added

- `make audit` runs `govulncheck` to report reachable vulnerabilities; CI runs it on every change and weekly.
- Dependabot keeps Go modules and GitHub Actions current with weekly grouped updates.
- Pushing a `v*` tag publishes a GitHub release via GoReleaser, after tests, lint and audit pass: linux amd64, arm64 and armv7 archives, checksums, and the tag's changelog section as notes.

### Security

- Go toolchain bumped to 1.27.2 (reachable stdlib vulnerabilities in `net/http`, `net/textproto`, `crypto/tls`, `crypto/x509`, `encoding/asn1`); `golang.org/x/net` to v0.60.0 and `golang.org/x/sys` to v0.48.0.

## [0.7.8] - 2026-06-19

### Fixed

- MQTT client now reconnects automatically when the broker is unavailable at startup. Subscribe and online-status publish are moved into `OnConnectHandler`, which fires on every (re)connect, so the service no longer exits if the broker isn't ready yet.
- All MQTT publishes in the poll loop are now fire-and-forget (goroutines). The poll loop is never blocked by MQTT state, so SMS are processed and bot commands are handled regardless of broker availability.

## [0.7.7] - 2026-05-27

### Documentation

- Added udev rules creating `/dev/modemGSM_at` (AT command port, interface `01`) and `/dev/modemGSM_ppp` (PPP data port, interface `00`) symlinks, avoiding dynamic `ttyUSBx` numbering. The two interfaces are independent and can be used simultaneously.

## [0.7.6] - 2026-05-17

### Changed

- Added `golangci-lint` configuration (`.golangci.yml`), `make lint` target, and a `lint` job in the GitHub Actions workflow. Fixed all reported offences across the codebase.

## [0.7.5] - 2026-05-10

### Fixed

- Alphanumeric sender addresses (e.g. "Play") were decoded as garbled BCD digits instead of text. The PDU decoder now detects TON=alphanumeric (0xD0) and unpacks the address bytes as packed GSM-7 septets.

### Tests

- Split `modem` package tests into `pdu_test.go`, `sms_test.go`, and `signal_test.go` to mirror the source file layout

## [0.7.4] - 2026-05-10

### Fixed

- Multipart (concatenated) SMS messages — such as long UCS-2 messages from carriers — were forwarded as multiple separate messages. SMS are now read in PDU mode so UDH concatenation headers can be parsed and parts reassembled into a single message before publishing or forwarding.

### Tests

- Added unit tests for the `modem` package covering PDU encode/decode (GSM-7, UCS-2, UDH, BCD addressing, SCTS), multipart split/reassembly, surrogate-pair-safe UCS-2 chunking, PDU list parsing, and signal-level mapping
- Added GitHub Actions workflow running `go build` and `go test -race` on push and pull requests

## [0.7.3] - 2026-05-02

### Changed

- `status` SMS reply now includes signal level alongside dBm (e.g. `-65 dBm (good)`)
- `status` SMS reply uses `network: X` and `sim: X` label format

## [0.7.2] - 2026-05-02

### Changed

- `status` SMS reply uses full enum values (`registered`, `ready`, etc.) instead of abbreviations — multipart SMS removes the length constraint

## [0.7.1] - 2026-05-02

### Documentation

- Added `Operator` sensor and `Roaming` binary sensor to Home Assistant device config

## [0.7.0] - 2026-05-02

### Added

- `operator` field in `sms2mqtt/modem` payload — carrier name from `AT+COPS?`, omitted when not registered
- `roaming` boolean field in `sms2mqtt/modem` payload — omitted when registration state is unknown
- Multipart SMS support — outgoing messages longer than 70 UCS-2 characters are automatically split into concatenated parts
- Operator name in `status` SMS reply (e.g. `… | Orange PL | net home | sim ok`)

### Changed

- `status` SMS reply no longer has a hard length limit — multipart SMS handles longer messages

## [0.6.1] - 2026-05-02

### Changed

- `sms2mqtt/modem` is updated to `{"status":"offline"}` on clean shutdown, clearing network, SIM, and signal fields from the broker's retained value

## [0.6.0] - 2026-05-02

### Added

- `sms2mqtt/modem` topic published each poll cycle with `status`, `network`, `sim`, `signal_dbm`, and `signal_level` fields; `status` values: `initializing`, `ready`, `degraded`, `offline`, `no_sim`, `sim_locked`, `error`

### Changed

- Uptime in `status` SMS command now includes days (e.g. `1d8h23m`)
- `status` SMS reply enriched with network registration and SIM state; labels abbreviated to fit the 70-char UCS-2 single-SMS limit (e.g. `net home | sim ok`)

### Fixed

- `make deploy` now stops the service before copying the binary so the running executable is not replaced while in use

## [0.5.2] - 2026-05-01

### Added

- MIT License
- README: AI disclaimer, bot commands, full HA integration guide (sending SMS, status sensor, incoming SMS sensor)

### Fixed

- systemd unit now runs as `sms2mqtt` system user instead of non-existent `homeassistant`

### Documentation

- CLAUDE.md: trimmed to Claude-relevant content only; HA snippets and install steps moved to README

## [0.5.1] - 2026-05-01

### Changed

- `status` command no longer includes last SMS time — version, uptime, and signal are sufficient

## [0.5.0] - 2026-05-01

### Added

- Bot command framework (`bot` package) with a dispatch table replacing the hardcoded ping/pong check
- `version` command — replies `sms2mqtt <version>` to the sender
- `status` command — replies with version, uptime, signal strength (`AT+CSQ`), and last SMS time
- Bot-handled messages are never forwarded via `FORWARD_TO`

## [0.4.1] - 2026-05-01

### Fixed

- Incoming SMS with emoji/Unicode are now decoded correctly — the modem returns UCS-2 hex in text mode, which is now transparently decoded before publishing to MQTT or forwarding
- Read trailing `OK` after `+CMGS:` before restoring text mode, preventing stale buffer bytes from causing `+CMS ERROR: operation not allowed` on the next poll

## [0.4.0] - 2026-04-30

### Changed

- `SendSMS` now uses PDU mode with UCS-2 encoding, supporting emoji and full Unicode (fixes `+CMS ERROR: 500` on non-GSM characters)

## [0.3.1] - 2026-04-30

### Changed

- Ping messages are no longer forwarded via `FORWARD_TO` since they are handled locally

### Documentation

- CLAUDE.md: document built-in SMS commands and ping/pong forwarding behaviour

## [0.3.0] - 2026-04-30

### Added

- Ping/pong: replying `pong` when an SMS with body `ping` is received

## [0.2.0] - 2026-04-30

### Added

- `FORWARD_TO` env var: when set, received SMS are forwarded to that number in addition to MQTT, formatted as `From: {number}\n{body}`

## [0.1.1] - 2026-04-30

### Fixed

- `readLine` now treats `\r` as a line terminator in addition to `\n`, fixing indefinite hangs on modems that use CR-only line endings (Huawei E3272)
- `+CME ERROR` responses now correctly terminate AT commands instead of being silently collected and causing a read timeout
- `AT+CSCS="GSM"` demoted to optional — logs a warning instead of failing startup when the modem rejects it (e.g. SIM absent or unsupported firmware)
- Modem package now uses `zerolog` consistently instead of stdlib `log`

## [0.1.0] - 2026-04-30

### Added

- Initial SMS-to-MQTT bridge implementation in Go
- Modem package with AT command layer over serial port (`go.bug.st/serial`)
- SMS polling via `AT+CMGL="ALL"` with configurable interval
- SMS send via `AT+CMGS` triggered by MQTT message on `sms2mqtt/send`
- Automatic SMS deletion after successful publish to MQTT
- MQTT client with Last Will and Testament (`sms2mqtt/status`: `online`/`offline`)
- Structured JSON payloads on `sms2mqtt/inbox` (`from`, `body`, `time`)
- Full configuration via environment variables with sensible defaults
- systemd unit file with `dialout` group for serial port access
- `.env.example` template

[Unreleased]: https://github.com/tallica/sms2mqtt/compare/v0.7.9...HEAD
[0.7.9]: https://github.com/tallica/sms2mqtt/compare/v0.7.8...v0.7.9
[0.7.8]: https://github.com/tallica/sms2mqtt/compare/v0.7.7...v0.7.8
[0.7.7]: https://github.com/tallica/sms2mqtt/compare/v0.7.6...v0.7.7
[0.7.6]: https://github.com/tallica/sms2mqtt/compare/v0.7.5...v0.7.6
[0.7.5]: https://github.com/tallica/sms2mqtt/compare/v0.7.4...v0.7.5
[0.7.4]: https://github.com/tallica/sms2mqtt/compare/v0.7.3...v0.7.4
[0.7.3]: https://github.com/tallica/sms2mqtt/compare/v0.7.2...v0.7.3
[0.7.2]: https://github.com/tallica/sms2mqtt/compare/v0.7.1...v0.7.2
[0.7.1]: https://github.com/tallica/sms2mqtt/compare/v0.7.0...v0.7.1
[0.7.0]: https://github.com/tallica/sms2mqtt/compare/v0.6.1...v0.7.0
[0.6.1]: https://github.com/tallica/sms2mqtt/compare/v0.6.0...v0.6.1
[0.6.0]: https://github.com/tallica/sms2mqtt/compare/v0.5.2...v0.6.0
[0.5.2]: https://github.com/tallica/sms2mqtt/compare/v0.5.1...v0.5.2
[0.5.1]: https://github.com/tallica/sms2mqtt/compare/v0.5.0...v0.5.1
[0.5.0]: https://github.com/tallica/sms2mqtt/compare/v0.4.1...v0.5.0
[0.4.1]: https://github.com/tallica/sms2mqtt/compare/v0.4.0...v0.4.1
[0.4.0]: https://github.com/tallica/sms2mqtt/compare/v0.3.1...v0.4.0
[0.3.1]: https://github.com/tallica/sms2mqtt/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/tallica/sms2mqtt/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/tallica/sms2mqtt/compare/v0.1.1...v0.2.0
[0.1.1]: https://github.com/tallica/sms2mqtt/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/tallica/sms2mqtt/releases/tag/v0.1.0
