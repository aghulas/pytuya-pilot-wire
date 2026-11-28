# Changelog

Versions follow the bridge that uses them (`tuyapilot2mqtt`); every one is a tag of this
repository. Unreleased changes are at the top.

## Unreleased

- Removed the GitHub Actions publication workflow (`publish.yml`). It could not upload without a
  trusted publisher registered on PyPI, so each release job failed. Releases are published by
  the owner with `python -m build`, `twine check` and an upload from a tagged checkout; CI still
  builds and checks the distributions.

## 0.5.2 — 2026-11-28

First version published on PyPI. No change to the code.

- Packaging for PyPI: a publication workflow (`.github/workflows/publish.yml`, Trusted
  Publishing, on a published GitHub release), `python -m build` and `twine check` in CI.
- Published on PyPI by the owner: https://pypi.org/project/pytuya-pilot-wire/0.5.2/. The
  release workflow did not upload it (no trusted publisher matched); it uploads a later release
  once a trusted publisher is registered on the project's PyPI page.

## 0.5.1 — 2026-11-28

- **Proven** on the sharing API by supervised trials through the bridge (records in
  `ha-tuya-pilot-wire/docs/validation/`): mode `holiday` (trial 3a) and `eco` (3c), child lock
  (4a), window detection (4b), temperature correction (5a), holiday setpoint (5b).
- The frost-protection value `hors` has **no route**: the sharing API refused it (trial 3b).
- No candidate write remains in the table; the candidate and trial machinery is unchanged.

## 0.5.0 — 2026-11-28

- The mode is routed per raw value (`router.MODE_ROUTES`): `manual` and `program` stay proven;
  `eco`, `holiday` and the frost-protection value `hors` are closed candidates of their own.
- Trials are designated by write name (`router.write_name`): `"child_lock"`, `"mode:holiday"`.
  `BridgeConfig.trials` and `Router(trials=…)` take those names.
- `hors`, outside the declared mode list, passes the gate only once its route is open.
- The eco and frost setpoints have no route: the sharing API does not declare them writable.
- `Router.state()` gives the state of a write's route.

## 0.3.0 — 2026-11-27

- The write gate writes a mode only to `manual` or `program`. `eco` and `holiday` are declared by
  the device but refused: the device then follows a setpoint with no proven write route.
- The dialect codec speaks the contract's names: preset `program` and `antifrost`,
  `antifrost_temperature`.

## 0.2.2 — 2026-11-27

- A `sign invalid` answer of the sharing API (another client logged in with the same
  application) is an `AuthenticationError`, like an expired token, instead of a retried channel
  error: a daemon asks for a new login rather than retrying forever.

## 0.2.1 — 2026-11-27

- The gate refuses a setpoint, from the fresh read made just before sending, in any mode but
  `manual` (in `program` the running schedule slot overwrites it, seen on real hardware), with a
  reason per mode.

## 0.2.0 — 2026-11-27

- Router (each operation to the channel proven for it, or refused), write gate (verified
  products, the device's own bounds and step, fresh read, one send, read-back; disabled by
  default) and the reusable bridge daemon core with a paho MQTT transport.

## 0.1.0 — 2026-11-27

- Data-point table of the "FP Thermostat" (`fu1bfwza`) and its decoding (LAN and cloud).
- Weekly-schedule codec (28 data points, 15-minute step, header kept on write).
- Device model, Zigbee2MQTT dialect codec, and read clients for the three channels (sharing API,
  LAN 3.3 through the gateway, developer API).
