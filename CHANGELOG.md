# Changelog

Notable changes to go-tricount, library and command line. Format per
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), versions per
[Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.2.2] - 2026-12-14

### Fixed

- `GetTricount` no longer fails on a tricount with gallery photos. The
  registry payload sends gallery entries without the
  `{"RegistryGalleryAttachment": ...}` wrapper the rest of the API uses.
- `GalleryAttachment.UUID` is the gallery entry's uuid, which
  `DeleteGalleryAttachment` takes. It used to be the stored file's uuid, which
  the delete endpoint rejects with a 404 saying the photo is already removed.

## [0.2.1] - 2026-12-14

### Fixed

- The default User-Agent claims app 14.10.1 (build 4160). Since late
  November 2026 the API answers every request from build 3174 with
  `http 422: Please update your app`.

## [0.2.0] - 2026-10-16

### Added

- `tricount-cli add`, `pay` and `remove`: an expense, a reimbursement, a
  deletion by transaction id. `--split` takes names or `name=shares`,
  `--exact` takes `name=amount`; `--category` is an app category when it
  names one, else a custom label; `--uuid` makes a retry safe. Flags go
  before or after the positionals.
- `tricount-cli use` sets the default tricount; `use` alone reports it,
  `use --unset` forgets it. Stored beside `credentials.json`.
- One rule for every command: an explicit id or title, else the `use`
  setting, else the only tricount followed. Otherwise the command stops and
  lists the candidates.
- The read commands take a title as well as an id, and nothing when one
  tricount is followed. `link` takes the member alone.
- Ctrl-C and SIGTERM cancel the request in flight.

### Changed

- Requires Go 1.26, the oldest release still supported.

### Documented

- An entry UUID is spent for good, in every tricount; derive keys from the
  tricount id too.
- `DeleteTricount` only archives. Nothing destroys a tricount or revokes a
  sharing token.
- `GetTricountByID` sees only followed tricounts; `GetTricount` finds the
  rest by token.

## [0.1.0] - 2026-09-16

Initial release: the client, exact decimal amounts, and a read-only
`tricount-cli`.

[Unreleased]: https://github.com/federicobond/go-tricount/compare/v0.2.2...HEAD
[0.2.2]: https://github.com/federicobond/go-tricount/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/federicobond/go-tricount/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/federicobond/go-tricount/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/federicobond/go-tricount/releases/tag/v0.1.0
