# Changelog

## [0.6.5](https://github.com/thedebuggedlife/apcupsd_exporter/compare/v0.6.4...v0.6.5) (2026-12-19)


### Bug Fixes

* **deps:** Bump golang from `523e75d` to `0927a69` ([#43](https://github.com/thedebuggedlife/apcupsd_exporter/issues/43)) ([36a9340](https://github.com/thedebuggedlife/apcupsd_exporter/commit/36a9340bb97e13f2d16bdf4f2ece94a27fe6cd82))

## [0.6.4](https://github.com/thedebuggedlife/apcupsd_exporter/compare/v0.6.3...v0.6.4) (2026-12-09)


### Bug Fixes

* **deps:** bump Go to 1.27.5 ([#41](https://github.com/thedebuggedlife/apcupsd_exporter/issues/41)) ([f98a6d7](https://github.com/thedebuggedlife/apcupsd_exporter/commit/f98a6d705882fc615de14e1c816180aacb0ca0e5))

## [0.6.3](https://github.com/thedebuggedlife/apcupsd_exporter/compare/v0.6.2...v0.6.3) (2026-11-28)


### Bug Fixes

* **deps:** Bump distroless/static-debian13 from `aafe993` to `8ce6dd8` ([#37](https://github.com/thedebuggedlife/apcupsd_exporter/issues/37)) ([61da2e3](https://github.com/thedebuggedlife/apcupsd_exporter/commit/61da2e3265511883d25b85f2a2255669763ee4e4))

## [0.6.2](https://github.com/thedebuggedlife/apcupsd_exporter/compare/v0.6.1...v0.6.2) (2026-11-14)


### Bug Fixes

* **deps:** Bump distroless/static-debian13 from `25ac8f0` to `aafe993` ([#34](https://github.com/thedebuggedlife/apcupsd_exporter/issues/34)) ([ae6c6a8](https://github.com/thedebuggedlife/apcupsd_exporter/commit/ae6c6a80e85af7dfbef4c8575e55aa94370973c8))

## [0.6.1](https://github.com/thedebuggedlife/apcupsd_exporter/compare/v0.6.0...v0.6.1) (2026-11-11)


### Bug Fixes

* **deps:** bump Go to 1.27.4 ([#32](https://github.com/thedebuggedlife/apcupsd_exporter/issues/32)) ([ad3ca5b](https://github.com/thedebuggedlife/apcupsd_exporter/commit/ad3ca5b44a5cdb5ee716d9bd44fa89a6ea91eff5))

## [0.6.0](https://github.com/thedebuggedlife/apcupsd_exporter/compare/v0.5.1...v0.6.0) (2026-11-01)


### Features

* report a failed apcupsd read as apcupsd_up 0 instead of an HTTP 500 ([#30](https://github.com/thedebuggedlife/apcupsd_exporter/issues/30)) ([32bf190](https://github.com/thedebuggedlife/apcupsd_exporter/commit/32bf190cfab0cb6fa538fc522b02f1a513cc0566))

## [0.5.1](https://github.com/thedebuggedlife/apcupsd_exporter/compare/v0.5.0...v0.5.1) (2026-11-01)


### Bug Fixes

* send only apcupsd_info while contact with the UPS is lost ([#28](https://github.com/thedebuggedlife/apcupsd_exporter/issues/28)) ([0ab0b6b](https://github.com/thedebuggedlife/apcupsd_exporter/commit/0ab0b6b4ea29b35523d9db4bb4bd8b7219cc58d3))

## [0.5.0](https://github.com/thedebuggedlife/apcupsd_exporter/compare/v0.4.1...v0.5.0) (2026-11-01)


### Features

* add status, line frequency, battery date, reason and build info metrics ([#26](https://github.com/thedebuggedlife/apcupsd_exporter/issues/26)) ([eb1e99a](https://github.com/thedebuggedlife/apcupsd_exporter/commit/eb1e99a53a8a32490fa18d03a001313c96a34093))

## [0.4.1](https://github.com/thedebuggedlife/apcupsd_exporter/compare/v0.4.0...v0.4.1) (2026-11-01)


### Bug Fixes

* **deps:** release the distroless base image update ([#19](https://github.com/thedebuggedlife/apcupsd_exporter/issues/19)) ([426ee02](https://github.com/thedebuggedlife/apcupsd_exporter/commit/426ee02fa4c8a66652cfaf403e3485b45c6834ca))
