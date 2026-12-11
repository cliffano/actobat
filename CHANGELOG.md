# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Unreleased

## 1.7.0 - 2026-12-11
### Added
- Add apt update prior to installing extra apts

### Changed
- Pin GitHub Actions to commit SHAs
- Upgrade cliffano/studio to 4.1.1

## 1.6.0 - 2026-11-23
### Added
- Add CodeQL code scanning workflow and Code Scanning Status badge

### Changed
- Restrict GitHub Actions workflows token permissions to contents read
- Switch release workflows runner to ubuntu-slim

## 1.5.0 - 2026-10-17
### Removed
- Remove requirements.txt from dotfiles list since dependencies evolve with the action

## 1.4.0 - 2026-10-17
### Changed
- Upgrade Ubuntu to 26.04
- Upgrade cliffano/studio to 4.0.0

## 1.3.0 - 2026-09-14
### Added
- Add update-examples capability.
- Re-add release targets as part of MAKEITSO

### Changed
- Parameterise UPDATE_GH_ID

## 1.2.0 - 2026-07-25
### Changed
- Replace Copilot Instructions with AGENTS.md
- Move reports generation from docs/ to stage/gh-pages/

### Removed
- Remove release targets

## 1.1.0 - 2026-07-19
### Added
- Add x-post-update-dotfiles run hook

## 1.0.2 - 2026-07-19
### Fixed
- Fix incorrect API documentation path

## 1.0.1 - 2026-07-18
### Fixed
- Fix dotfiles update to include files under .github/
- Fix incorrect docs target being called from ci
- Fix doc report generation OS error
- Fix empty yamllint report when there's no issue found

## 1.0.0 - 2026-07-18
### Added
- Add DEVELOPERS_GUIDE and BUILD_REPORTS markers
- Add build reports publishing to CI workflow
- Add doc target using Action Docs

### Changed
- Shift dependency management to pip-tools

## 0.11.0 - 2026-07-17
### Changed
- Shift version setting to action.yml as custom property
- Shift test verifications to test workflow

### Fixed
- Fix example CI workflow to simply call ci target
- Fix failing message outputs verification

## 0.10.0 - 2026-07-16
### Added
- Initial version
