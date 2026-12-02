# Change Log for OXID developer tools component

## v2.8.0 - Unreleased

### Changed
- `oe:theme:activate` console command is provided by the shop

### Removed
- PHP v8.3 support

## v2.7.0 - 2026-10-06

### Changed
- Console commands return consistent exit codes on success (0) and failure (1)
- Console commands output now uses SymfonyStyle for consistent formatting

## v2.6.0 - 2026-04-08

### Added
- PHP v8.5 support

### Removed
- PHP v8.2 support

## v2.5.0 - 2025-04-10

### Added
- PHPUnit v11 support

### Removed
- PHPUnit v10 support

## v2.4.1 - 2024-10-14

### Added
- Debug output for database reset command

## v2.4.0 - 2024-03-15

### Added
- PHPUnit v10 support

### Removed
- PHPUnit v9 support

### Deprecated
- Theme activation command

### Changed
- License update

## v2.3.0 - 2023-04-20

### Removed
- Dependency to webmozart/path-util

## v2.2.0 - 2023-02-20

### Added
- Add command to activate theme

## v2.1.0 - 2022-10-28

### Added
- Added database reset command

## v2.0.0 - 2021-07-06

### Added
- Compatibility with OXID 7

### Fixed
- Module path issue in codeception
