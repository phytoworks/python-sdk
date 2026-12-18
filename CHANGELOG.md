# Changelog

All notable changes to `phytoworks` (the Python SDK and the `pws` command line tool) are listed here, newest first.

## Version policy while the major version is 0

- A change that can break existing code or scripts raises the second number (0.1.x to 0.2.0).
- A fix raises the third number (0.1.2 to 0.1.3).
- While the major version is 0, commands and the Python API can change between releases. Pin an exact version when you
  install, for example `pip install phytoworks==0.1.5`, and read this file before you move to a new one.
- CPython 3.12 or newer is required. Linux and macOS are supported; native Windows works but is not yet officially
  verified. On a Raspberry Pi OS image that ships Python 3.11, install a newer interpreter with
  `uv python install 3.12`.

## 0.1.5

### Added

- DEPTH arrays accept centimetres: `--unit cm` on `pws data media upload-array` and `unit="cm"` in the Python API.
  It needs this SDK release and an updated Hub: 0.1.4 and earlier check the unit against the policy they ship with
  and refuse `cm` before anything is uploaded.

### Changed

- A DEPTH array uploaded without a unit is stored without one. Hub used to record metres for it, so raw sensor
  counts were shown as metres. `pws data media upload-array` prints a note on stderr when `--unit` is missing; pass
  `--unit m`, `--unit cm` or `--unit mm` (with `--scale` when the raw values need one) to record the unit. Assets
  uploaded before this change keep the unit they were stored with. Hub already stores a DEPTH array without a unit
  when none is sent, and 0.1.4 and earlier send none, so they are stored that way too; this release adds the stderr
  note.
- Zarr uploads work against the local QA and E2E stack, whose S3 emulator service is now named `s3`: the SDK swaps
  that internal host for the public upload address, as it did for `minio` before. 0.1.4 and earlier cannot upload Zarr
  to that stack, and 0.1.5 no longer recognises the old `minio` name. Production is not affected.

## 0.1.4

### Added

- `pws data media download` can select captures instead of naming asset ids: `--spot`, `--device`, `--since` and
  `--until` (the capture's creation time) pick the captures, and `--modality` keeps only that modality's assets of
  them or of one `--capture`. `--modality` alone is refused, because it would read every capture.

### Changed

- A rate-limited request (HTTP 429) is waited for only when Hub asks for 60 seconds or less. A longer `Retry-After`
  fails at once with `RateLimitError`; its `retry_after` says how many seconds to wait. Before, the SDK slept for
  whatever Hub asked, which could be hours for a daily limit.
- `pws data media download` stops at the first asset that stays rate limited instead of trying the rest. The files
  already saved stay, and stderr says how many assets were not tried and when to run the command again. Other
  failures still report that asset and go on with the next one.

## 0.1.3

### Fixed

- `pws edge actions run` now exits with code 7 (outcome unknown) instead of 1 when the reply to a sent action is lost,
  because the action may still run on the device. The error line prints an `executionId`; run the command again with
  the same arguments and `--execution-id <id>` and Hub replays that run instead of starting the action a second time.
  The exit code table in the README says the same.
- `pws data media download` no longer stops at the first asset whose request or server reply fails. Every asset is
  still tried, the files already saved stay, and the command exits with the code of the first failure. With `--json`
  each failed asset appears as `{"id", "error"}` in `items`; with `--jsonl` each asset prints one line as soon as it
  finishes. A local file error, such as a destination that cannot be written, still stops the command.
- Downloading all media of one capture (`--capture`) skips the extra metadata request for every asset.
- The message for a missing login now says only to run `pws auth login`. `PWS_SESSION_TOKEN` stays supported for
  automation but is no longer suggested to people.
- `Device(key_file=...)` expands a leading `~`, so a service manager can pass `~/.config/pws/keys/<id>.key` as written.

### Changed

- The `pws phenos` and `pws approvals` groups are not public yet and no longer appear in `pws --help`. They still run
  when named directly and may move before they are documented.
