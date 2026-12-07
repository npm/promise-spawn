# Changelog

## [9.0.3](https://github.com/npm/promise-spawn/compare/v9.0.2...v9.0.3) (2026-12-07)
### Bug Fixes
* [`4be38e4`](https://github.com/npm/promise-spawn/commit/4be38e4c1a6dc0dd031623eb70d5e00d5184717f) [#184](https://github.com/npm/promise-spawn/pull/184) resolve shell from trusted parent PATH (v9 backport of #163) (#184) (@pujitha-msft)
### Chores
* [`ec32355`](https://github.com/npm/promise-spawn/commit/ec32355eea9d199b0bdc54acd56e59999474d92e) [#181](https://github.com/npm/promise-spawn/pull/181) bump @npmcli/template-oss from 4.28.0 to 5.2.1 (#181) (@dependabot[bot], @martinrrm, @Copilot)

## [9.0.2](https://github.com/npm/promise-spawn/compare/v9.0.1...v9.0.2) (2026-10-27)
### Bug Fixes
* [`1652baf`](https://github.com/npm/promise-spawn/commit/1652bafdeac6a73100228d45855f2b9a83575fe4) [#172](https://github.com/npm/promise-spawn/pull/172) shell: decode escaped Windows executable tokens (@martinrrm, @Copilot)
### Chores
* [`a5e248a`](https://github.com/npm/promise-spawn/commit/a5e248a3b8f15012d481e9d6c658d183393d4a3d) [#172](https://github.com/npm/promise-spawn/pull/172) test: normalize workflow line endings on Windows (@martinrrm, @Copilot)
* [`8d78fe3`](https://github.com/npm/promise-spawn/commit/8d78fe3a54869ba1938b695270cf63f1339b8cd4) [#172](https://github.com/npm/promise-spawn/pull/172) configure v9 maintenance releases (@martinrrm, @Copilot)

## [9.0.1](https://github.com/npm/promise-spawn/compare/v9.0.0...v9.0.1) (2025-11-13)
### Dependencies
* [`8118181`](https://github.com/npm/promise-spawn/commit/8118181eee920f51786b3338f25e06beb4acfd58) [#148](https://github.com/npm/promise-spawn/pull/148) bump which from 5.0.0 to 6.0.0 (#148) (@dependabot[bot])
### Chores
* [`9a474fe`](https://github.com/npm/promise-spawn/commit/9a474fee2f65e7bddcce1c5640d70d54beb22067) [#146](https://github.com/npm/promise-spawn/pull/146) bump @npmcli/eslint-config from 5.1.0 to 6.0.0 (#146) (@dependabot[bot])
* [`70cf3ad`](https://github.com/npm/promise-spawn/commit/70cf3add3237e594656d5905425506f68b2a67a5) [#147](https://github.com/npm/promise-spawn/pull/147) bump @npmcli/template-oss from 4.27.1 to 4.28.0 (#147) (@dependabot[bot], @npm-cli-bot)

## [9.0.0](https://github.com/npm/promise-spawn/compare/v8.0.3...v9.0.0) (2025-10-23)
### ⚠️ BREAKING CHANGES
* `@npmcli/promise-spawn` now supports node `^20.17.0 || >=22.9.0`
### Bug Fixes
* [`83b6f8e`](https://github.com/npm/promise-spawn/commit/83b6f8e2091bd23fb01f685f31382e7cb9338c64) [#144](https://github.com/npm/promise-spawn/pull/144) align to npm 11 node engine range (@owlstronaut)
### Chores
* [`cb2d875`](https://github.com/npm/promise-spawn/commit/cb2d875635abb407069fa703bdb81e3bb3e1c748) [#144](https://github.com/npm/promise-spawn/pull/144) remove unneeded eslint ignore (@owlstronaut)
* [`17d2584`](https://github.com/npm/promise-spawn/commit/17d25844a3ee5581598bf1fa5ef8141b70d0e9a2) [#144](https://github.com/npm/promise-spawn/pull/144) template-oss-apply (@owlstronaut)
* [`078277b`](https://github.com/npm/promise-spawn/commit/078277be0eeb0389d14c7da7d55abe94cb7c0249) [#143](https://github.com/npm/promise-spawn/pull/143) bump @npmcli/template-oss from 4.27.0 to 4.27.1 (#143) (@dependabot[bot], @npm-cli-bot)

## [8.0.3](https://github.com/npm/promise-spawn/compare/v8.0.2...v8.0.3) (2025-08-28)
### Bug Fixes
* [`c12e015`](https://github.com/npm/promise-spawn/commit/c12e015b87ea8027185bfdffd3d374854496401c) [#137](https://github.com/npm/promise-spawn/pull/137) fallback for missing process.env.ComSpec on Windows (#137) (@SongMinQQ)
### Chores
* [`ddef6b2`](https://github.com/npm/promise-spawn/commit/ddef6b2aea4c445ade1b5f76495d17fb39a6c4fe) [#133](https://github.com/npm/promise-spawn/pull/133) postinstall workflow updates (#133) (@owlstronaut)
* [`32390d6`](https://github.com/npm/promise-spawn/commit/32390d62af0be68e2d7ad37da753fb00007fd4bd) [#136](https://github.com/npm/promise-spawn/pull/136) bump @npmcli/template-oss from 4.24.4 to 4.25.0 (#136) (@dependabot[bot], @npm-cli-bot)

## [8.0.2](https://github.com/npm/promise-spawn/compare/v8.0.1...v8.0.2) (2024-10-18)
### Bug Fixes
* [`5ecf301`](https://github.com/npm/promise-spawn/commit/5ecf3016c8252a35f7b84fe7e63ca1f97e3ce6d7) [#128](https://github.com/npm/promise-spawn/pull/128) open URL in browser on WSL (#128) (@mbtools, @wraithgar)
### Chores
* [`ef4ba09`](https://github.com/npm/promise-spawn/commit/ef4ba0994104927011160f1ef4e7256335e16544) [#127](https://github.com/npm/promise-spawn/pull/127) bump @npmcli/template-oss from 4.23.3 to 4.23.4 (#127) (@dependabot[bot], @npm-cli-bot)

## [8.0.1](https://github.com/npm/promise-spawn/compare/v8.0.0...v8.0.1) (2024-10-02)
### Dependencies
* [`606edd3`](https://github.com/npm/promise-spawn/commit/606edd301ac120f4bc4e710846b2581659f12eaf) [#124](https://github.com/npm/promise-spawn/pull/124) bump `which@5.0.0`

## [8.0.0](https://github.com/npm/promise-spawn/compare/v7.0.2...v8.0.0) (2024-09-03)
### ⚠️ BREAKING CHANGES
* `@npmcli/promise-spawn` now supports node `^18.17.0 || >=20.5.0`
### Bug Fixes
* [`eeaf662`](https://github.com/npm/promise-spawn/commit/eeaf66200f401ff3c53d99c152c56b0e9b20fab2) [#122](https://github.com/npm/promise-spawn/pull/122) align to npm 10 node engine range (@hashtagchris)
### Chores
* [`392dc76`](https://github.com/npm/promise-spawn/commit/392dc767061f672fc44063227a9454511cffd2ec) [#122](https://github.com/npm/promise-spawn/pull/122) run template-oss-apply (@hashtagchris)
* [`9ed7cbe`](https://github.com/npm/promise-spawn/commit/9ed7cbeac0089ae0a4386cb5a2bab83c733d46bd) [#120](https://github.com/npm/promise-spawn/pull/120) bump @npmcli/eslint-config from 4.0.5 to 5.0.0 (@dependabot[bot])
* [`63cc0e6`](https://github.com/npm/promise-spawn/commit/63cc0e6636cd99699ec953b5943003ceed938f4e) [#121](https://github.com/npm/promise-spawn/pull/121) postinstall for dependabot template-oss PR (@hashtagchris)
* [`a784586`](https://github.com/npm/promise-spawn/commit/a784586feba3d93f03abcc1c49563b0d546e6407) [#121](https://github.com/npm/promise-spawn/pull/121) bump @npmcli/template-oss from 4.23.1 to 4.23.3 (@dependabot[bot])

## [7.0.2](https://github.com/npm/promise-spawn/compare/v7.0.1...v7.0.2) (2024-05-04)

### Bug Fixes

* [`4912015`](https://github.com/npm/promise-spawn/commit/491201572c19d4f85c2461df9e05638f6d5397a2) [#102](https://github.com/npm/promise-spawn/pull/102) reject with error from parent context on close (#102) (@lukekarrys)

### Chores

* [`09872d7`](https://github.com/npm/promise-spawn/commit/09872d77491cf40c0b7702bf2acb426c8a55eeb7) [#105](https://github.com/npm/promise-spawn/pull/105) linting: no-unused-vars (@lukekarrys)
* [`70f0eb7`](https://github.com/npm/promise-spawn/commit/70f0eb7329adf97fdacb4a01ee656dbde1653634) [#105](https://github.com/npm/promise-spawn/pull/105) bump @npmcli/template-oss to 4.22.0 (@lukekarrys)
* [`82ae2a7`](https://github.com/npm/promise-spawn/commit/82ae2a704bc01758492cd791255d415c36e4cf0b) [#105](https://github.com/npm/promise-spawn/pull/105) postinstall for dependabot template-oss PR (@lukekarrys)
* [`2855879`](https://github.com/npm/promise-spawn/commit/2855879bc22b3a1b6b25762bc4816799839e0a92) [#104](https://github.com/npm/promise-spawn/pull/104) bump @npmcli/template-oss from 4.21.3 to 4.21.4 (@dependabot[bot])

## [7.0.1](https://github.com/npm/promise-spawn/compare/v7.0.0...v7.0.1) (2023-12-21)

### Bug Fixes

* [`46fad5a`](https://github.com/npm/promise-spawn/commit/46fad5a1dec6fe7ad182373d9c0a651d18ff3231) [#98](https://github.com/npm/promise-spawn/pull/98) parse `options.env` more similarly to `process.env` (#98) (@thecodrr)

### Chores

* [`d3ba687`](https://github.com/npm/promise-spawn/commit/d3ba6875797c87ca4c044dbff9a8c5de849cbcca) [#97](https://github.com/npm/promise-spawn/pull/97) postinstall for dependabot template-oss PR (@lukekarrys)
* [`cf18492`](https://github.com/npm/promise-spawn/commit/cf1849244ba7e8f0b3e51752a86ddb097ddc8c74) [#97](https://github.com/npm/promise-spawn/pull/97) bump @npmcli/template-oss from 4.21.1 to 4.21.3 (@dependabot[bot])
* [`c72524e`](https://github.com/npm/promise-spawn/commit/c72524e4c4f58965ee7b64ea5cc981a7fb649889) [#95](https://github.com/npm/promise-spawn/pull/95) postinstall for dependabot template-oss PR (@lukekarrys)
* [`8102197`](https://github.com/npm/promise-spawn/commit/810219764b55cd98f9e9f66f767e0a10afbd6b73) [#95](https://github.com/npm/promise-spawn/pull/95) bump @npmcli/template-oss from 4.19.0 to 4.21.1 (@dependabot[bot])
* [`3d54f38`](https://github.com/npm/promise-spawn/commit/3d54f38ef9e21ab527adcf5e9db71a19ae6c9663) [#76](https://github.com/npm/promise-spawn/pull/76) postinstall for dependabot template-oss PR (@lukekarrys)
* [`ca63a18`](https://github.com/npm/promise-spawn/commit/ca63a18479877f4964706c0417a36deddfaf9ff4) [#76](https://github.com/npm/promise-spawn/pull/76) bump @npmcli/template-oss from 4.18.1 to 4.19.0 (@dependabot[bot])
* [`e3e359f`](https://github.com/npm/promise-spawn/commit/e3e359f1362bc8e9b05b1623c656bb47df685ae2) [#74](https://github.com/npm/promise-spawn/pull/74) postinstall for dependabot template-oss PR (@lukekarrys)
* [`cc8e9c9`](https://github.com/npm/promise-spawn/commit/cc8e9c94d311723fbf3dbee7f2d7371f95578e25) [#74](https://github.com/npm/promise-spawn/pull/74) bump @npmcli/template-oss from 4.18.0 to 4.18.1 (@dependabot[bot])

## [7.0.0](https://github.com/npm/promise-spawn/compare/v6.0.2...v7.0.0) (2023-08-30)

### ⚠️ BREAKING CHANGES

* support for node 14 has been removed

### Bug Fixes

* [`bc0bb5f`](https://github.com/npm/promise-spawn/commit/bc0bb5f6183743b4253608275b1dbf7b9cc67f6c) [#71](https://github.com/npm/promise-spawn/pull/71) drop node14 support (@wraithgar)

### Dependencies

* [`e8606c7`](https://github.com/npm/promise-spawn/commit/e8606c7d0b068cd3d67b6f0bdc7605609a1dc321) [#71](https://github.com/npm/promise-spawn/pull/71) bump which from 3.0.1 to 4.0.0

## [6.0.2](https://github.com/npm/promise-spawn/compare/v6.0.1...v6.0.2) (2022-12-12)

### Bug Fixes

* [`38f272a`](https://github.com/npm/promise-spawn/commit/38f272ab994c8896e5c36efa96c5d1ec0ece3161) [#56](https://github.com/npm/promise-spawn/pull/56) correctly identify more wsl distributions, closes npm/cli#5903 (#56) (@nlf)

## [6.0.1](https://github.com/npm/promise-spawn/compare/v6.0.0...v6.0.1) (2022-11-01)

### Dependencies

* [`b9b7a78`](https://github.com/npm/promise-spawn/commit/b9b7a788abc5cdc0b63be3f4d241ad723ef82676) [#50](https://github.com/npm/promise-spawn/pull/50) `which@3.0.0` (#50)

## [6.0.0](https://github.com/npm/promise-spawn/compare/v5.0.0...v6.0.0) (2022-11-01)

### ⚠️ BREAKING CHANGES

* stdout and stderr will now be returned as strings by default, for buffers set stdioString to false
* when the `shell` option is set provided arguments will automatically be escaped

### Features

* [`6ab90b8`](https://github.com/npm/promise-spawn/commit/6ab90b886751c6c060bb8e4e05962185b41b648d) [#48](https://github.com/npm/promise-spawn/pull/48) switch stdioString default to true (#48) (@nlf)
* [`a854057`](https://github.com/npm/promise-spawn/commit/a854057456532fd9cfe1b38d88bc367760139ae1) [#47](https://github.com/npm/promise-spawn/pull/47) add open method for using system default apps to open arguments (#47) (@nlf)
* [`723fc32`](https://github.com/npm/promise-spawn/commit/723fc3200958c4b7b98328ee02269506fba253ba) [#44](https://github.com/npm/promise-spawn/pull/44) implement argument escaping when the `shell` option is set (@nlf)

## [5.0.0](https://github.com/npm/promise-spawn/compare/v4.0.0...v5.0.0) (2022-10-26)

### ⚠️ BREAKING CHANGES

* leading and trailing whitespace is no longer preserved when stdioStrings is set
* this module no longer attempts to infer a uid and gid for processes

### Features

* [`422e1b6`](https://github.com/npm/promise-spawn/commit/422e1b6005baa7ca3d5cd70180e3fbea0cf07dd9) [#40](https://github.com/npm/promise-spawn/pull/40) remove infer-owner (#40) (@nlf, @wraithgar)

### Bug Fixes

* [`0f3dc07`](https://github.com/npm/promise-spawn/commit/0f3dc07469226faec67550ebebad9abdfd5b63a9) [#42](https://github.com/npm/promise-spawn/pull/42) trim stdio strings before returning when stdioStrings is set (#42) (@nlf)

## [4.0.0](https://github.com/npm/promise-spawn/compare/v3.0.0...v4.0.0) (2022-10-10)

### ⚠️ BREAKING CHANGES

* `@npmcli/promise-spawn` is now compatible with the following semver range for node: `^14.17.0 || ^16.13.0 || >=18.0.0`

### Features

* [`4fba970`](https://github.com/npm/promise-spawn/commit/4fba970efe7ad586cd3c4a817fc10d364dee7421) [#29](https://github.com/npm/promise-spawn/pull/29) postinstall for dependabot template-oss PR (@lukekarrys)

## [3.0.0](https://github.com/npm/promise-spawn/compare/v2.0.1...v3.0.0) (2022-04-05)


### ⚠ BREAKING CHANGES

* this will drop support for node 10 and non-LTS versions of node 12 and node 14

### Bug Fixes

* put infer-owner back in ([#12](https://github.com/npm/promise-spawn/issues/12)) ([cb4a487](https://github.com/npm/promise-spawn/commit/cb4a4879e00deb6f5527d5b193a1d647a28a1cb4))


### Dependencies

* @npmcli/template-oss@3.2.2 ([#10](https://github.com/npm/promise-spawn/issues/10)) ([ad35767](https://github.com/npm/promise-spawn/commit/ad357670149ad5ab7993002ea8a82bc85f9deeaa))
