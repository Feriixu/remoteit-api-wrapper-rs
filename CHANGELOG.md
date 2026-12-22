# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.14.5] - 2026-12-22

### Changed

- Update direct dependencies and refresh the library and example lockfiles. The `native-tls-vendored` feature now builds OpenSSL 4.1 instead of OpenSSL 3.6.

## [0.14.4] - 2026-11-24

### Changed

- Update direct dependencies and refresh the tracked lockfiles, including `dirs` 6 to 7 for the optional credentials loader. The `home_dir` call used by this crate is unaffected by the `dirs` 7 Windows `preference_dir` behavior change.

[Unreleased]: https://github.com/Feriixu/remoteit-api-wrapper-rs/compare/v0.14.5...HEAD
[0.14.5]: https://github.com/Feriixu/remoteit-api-wrapper-rs/compare/v0.14.4...v0.14.5
[0.14.4]: https://github.com/Feriixu/remoteit-api-wrapper-rs/compare/0145656...v0.14.4
