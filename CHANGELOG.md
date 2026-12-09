# Changelog

All notable changes to Gondola are written in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and Gondola uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]


## [0.4.1] - 2026-12-09

### Fixed

- Passthrough no longer copies Sass files raw while `sass` is on in gondola.yaml. A `.scss` or `.sass` file that a passthrough pattern matches is now compiled if it is an entry point and left out otherwise (partials, files outside the content directory). So `passthrough: [assets/]` copies your fonts and scripts and compiles the stylesheets next to them. With `sass: false`, Sass files are still copied like any other file. Up to 0.4.0 the stylesheets were copied as they were and no CSS was written. 

## [0.4.0] - 2026-11-03

First public release.

[Unreleased]: https://github.com/luciaduck/gondola/compare/v0.4.1...HEAD
[0.4.1]: https://github.com/luciaduck/gondola/compare/v0.4.0...v0.4.1
