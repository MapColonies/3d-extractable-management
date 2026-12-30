# Changelog

## [1.2.12](https://github.com/MapColonies/3d-extractable-management/compare/v1.2.11...v1.2.12) (2026-12-30)


### Helm Changes

* allow DELETE in nginx CORS preflight ([#108](https://github.com/MapColonies/3d-extractable-management/issues/108)) ([cab8f49](https://github.com/MapColonies/3d-extractable-management/commit/cab8f4948e77854809fcb7d3c3fed8e444a79e0c))
* bump nginx to 2.6.1 to keep CORS headers on error responses ([#110](https://github.com/MapColonies/3d-extractable-management/issues/110)) ([357c044](https://github.com/MapColonies/3d-extractable-management/commit/357c044bc4deb0c3763f1585953ffd48e6547cb1))

## [1.2.11](https://github.com/MapColonies/3d-extractable-management/compare/v1.2.10...v1.2.11) (2026-11-22)


### Helm Changes

* set cpu limit to 4x request (MAPCO-11865) ([#104](https://github.com/MapColonies/3d-extractable-management/issues/104)) ([d1f0b9f](https://github.com/MapColonies/3d-extractable-management/commit/d1f0b9f854a461a0b20da63b5fb6b6b4728e7c87))

## [1.2.10](https://github.com/MapColonies/3d-extractable-management/compare/v1.2.9...v1.2.10) (2026-10-20)


### Code Refactoring

* support certificate optional (MAPCO-10935) ([#102](https://github.com/MapColonies/3d-extractable-management/issues/102)) ([c654e78](https://github.com/MapColonies/3d-extractable-management/commit/c654e784b4d184a3038c4b1acfb8cfb2e9fa3a80))

## [1.2.9](https://github.com/MapColonies/3d-extractable-management/compare/v1.2.8...v1.2.9) (2026-08-05)


### Helm Changes

* update ngixn version ([#99](https://github.com/MapColonies/3d-extractable-management/issues/99)) ([66feda8](https://github.com/MapColonies/3d-extractable-management/commit/66feda87cd82e2bf701beb26e8b7033f4f6e8498))

## [1.2.8](https://github.com/MapColonies/3d-extractable-management/compare/v1.2.7...v1.2.8) (2026-07-26)


### Helm Changes

* remove unncessary config files (MAPCO-108780) ([#96](https://github.com/MapColonies/3d-extractable-management/issues/96)) ([e7839d0](https://github.com/MapColonies/3d-extractable-management/commit/e7839d0fe9584f3fc95b3f382e321fe64c8879d1))

## [1.2.7](https://github.com/MapColonies/3d-extractable-management/compare/v1.2.6...v1.2.7) (2026-06-24)


### Helm Changes

* upgrade nginx version (MAPCO-10878) ([#93](https://github.com/MapColonies/3d-extractable-management/issues/93)) ([94ecce4](https://github.com/MapColonies/3d-extractable-management/commit/94ecce49f1df8ee9a7e0b9f9d03bec7801b48668))

## [1.2.6](https://github.com/MapColonies/3d-extractable-management/compare/v1.2.5...v1.2.6) (2026-04-09)


### Helm Changes

* fix deploy docker tag with v ([#87](https://github.com/MapColonies/3d-extractable-management/issues/87)) ([01a8224](https://github.com/MapColonies/3d-extractable-management/commit/01a82246bded13108b6d2d382056af776b67c0c3))
* fix release-please configuration ([#88](https://github.com/MapColonies/3d-extractable-management/issues/88)) ([7239341](https://github.com/MapColonies/3d-extractable-management/commit/723934133b928f9842e5246b3c6689b3cae11966))

## [1.2.5](https://github.com/MapColonies/3d-extractable-management/compare/v1.2.4...v1.2.5) (2026-03-31)


### Bug Fixes

* change the proxy_read_timeout duration ([#85](https://github.com/MapColonies/3d-extractable-management/issues/85)) ([bc2badf](https://github.com/MapColonies/3d-extractable-management/commit/bc2badf9003d1a5d9f9cd3a30e16ee9c73191898))

## [1.2.4](https://github.com/MapColonies/3d-extractable-management/compare/v1.2.3...v1.2.4) (2026-03-29)


### Bug Fixes

* fix record exists status (MAPCO-10338) ([#80](https://github.com/MapColonies/3d-extractable-management/issues/80)) ([8aa4d63](https://github.com/MapColonies/3d-extractable-management/commit/8aa4d635f411e98651a0bc0aa850eb83d21c4bdf))
* if record already exists expecet 400 ([dee4cee](https://github.com/MapColonies/3d-extractable-management/commit/dee4cee82ff17bf4fa81adbe217bc1671aea4b9f))
* remove note ([#82](https://github.com/MapColonies/3d-extractable-management/issues/82)) ([f211cc2](https://github.com/MapColonies/3d-extractable-management/commit/f211cc25138e7e8e7dea36c5fb2ada844f719e1e))

## [1.2.3](https://github.com/MapColonies/3d-extractable-management/compare/v1.2.2...v1.2.3) (2026-03-29)


### Bug Fixes

* added ssl configuration to migrations handler (MAPCO-10130) ([#77](https://github.com/MapColonies/3d-extractable-management/issues/77)) ([f9eea51](https://github.com/MapColonies/3d-extractable-management/commit/f9eea513e2114adaceac8626ab2a623bec94cb3d))

## [1.2.2](https://github.com/MapColonies/3d-extractable-management/compare/v1.2.1...v1.2.2) (2026-03-25)


### Bug Fixes

* limit the max distance (MAPCO-10313) ([#75](https://github.com/MapColonies/3d-extractable-management/issues/75)) ([ac78ece](https://github.com/MapColonies/3d-extractable-management/commit/ac78ece2090876a5d700d0c5d677ab83dfec60b4))

## [1.2.1](https://github.com/MapColonies/3d-extractable-management/compare/v1.2.0...v1.2.1) (2026-03-24)


### Bug Fixes

* change intersect to bbox (MAPCO-10202) ([#73](https://github.com/MapColonies/3d-extractable-management/issues/73)) ([9129cd6](https://github.com/MapColonies/3d-extractable-management/commit/9129cd6ea31f43e9278ddfb8f4f56774c9fca735))

## [1.2.0](https://github.com/MapColonies/3d-extractable-management/compare/v1.1.4...v1.2.0) (2026-03-24)


### Features

* add get records by coordinate API (MAPCO-10202) ([#72](https://github.com/MapColonies/3d-extractable-management/issues/72)) ([d67bad1](https://github.com/MapColonies/3d-extractable-management/commit/d67bad1ab704ecb06a998bd1c9a56a6f519e9695))


### Bug Fixes

* added fixed migrations.Dockerfile (MAPCO-10130) ([#70](https://github.com/MapColonies/3d-extractable-management/issues/70)) ([9171ba8](https://github.com/MapColonies/3d-extractable-management/commit/9171ba815fd741135f09a20b5e7f8a0395c7d4c2))
* fix NODE_EXTRA_CA_CERTS ([#67](https://github.com/MapColonies/3d-extractable-management/issues/67)) ([95c16b8](https://github.com/MapColonies/3d-extractable-management/commit/95c16b88124fc8d5a8673db03a06fe3e775e42e0))

## [1.1.4](https://github.com/MapColonies/3d-extractable-management/compare/v1.1.3...v1.1.4) (2026-03-05)


### Bug Fixes

* add logs (MAPCO-9548) ([#65](https://github.com/MapColonies/3d-extractable-management/issues/65)) ([50c4b2e](https://github.com/MapColonies/3d-extractable-management/commit/50c4b2e54aebac819ff83be6e000613f44eda38c))

## [1.1.3](https://github.com/MapColonies/3d-extractable-management/compare/v1.1.2...v1.1.3) (2026-02-26)


### Bug Fixes

* change validation return context and changed status to not found on other side (MAPCO-10006) ([#60](https://github.com/MapColonies/3d-extractable-management/issues/60)) ([522faac](https://github.com/MapColonies/3d-extractable-management/commit/522faac6e8fa19a05fdfafdb38982045faaf089a))

## [1.1.2](https://github.com/MapColonies/3d-extractable-management/compare/v1.1.1...v1.1.2) (2026-02-26)


### Bug Fixes

* fix multisite validation when creating a new record ([#58](https://github.com/MapColonies/3d-extractable-management/issues/58)) ([18d1bce](https://github.com/MapColonies/3d-extractable-management/commit/18d1bce73776fdd731e40e197f56439a4823c567))
* fix the audit creation in delete ([#57](https://github.com/MapColonies/3d-extractable-management/issues/57)) ([437dfcf](https://github.com/MapColonies/3d-extractable-management/commit/437dfcf48803ad2e716a7ff7967c9acf38690035))

## [1.1.1](https://github.com/MapColonies/3d-extractable-management/compare/v1.1.0...v1.1.1) (2026-02-25)


### Bug Fixes

* fix chart name (MAPCO-9559) ([#51](https://github.com/MapColonies/3d-extractable-management/issues/51)) ([e3a29e0](https://github.com/MapColonies/3d-extractable-management/commit/e3a29e078053e94d29fb42a163cd58abd6c40d9f))

## [1.1.0](https://github.com/MapColonies/3d-extractable-management/compare/v1.0.1...v1.1.0) (2026-02-25)


### Features

* added token to external service route validation request (MAPCO-9992) ([#48](https://github.com/MapColonies/3d-extractable-management/issues/48)) ([9159365](https://github.com/MapColonies/3d-extractable-management/commit/9159365fe6aa3197bf2a3f874b60c6bee1a5ae8d))


### Bug Fixes

* fix build and push (MAPCO-9559) ([#49](https://github.com/MapColonies/3d-extractable-management/issues/49)) ([ffc25f5](https://github.com/MapColonies/3d-extractable-management/commit/ffc25f5b074142fa7b9fc5f7653d28cee924b75d))

## [1.0.1](https://github.com/MapColonies/3d-extractable-management/compare/v1.0.0...v1.0.1) (2026-02-25)


### Bug Fixes

* add domain (MAPCO-9559) ([#46](https://github.com/MapColonies/3d-extractable-management/issues/46)) ([4370a55](https://github.com/MapColonies/3d-extractable-management/commit/4370a55c26f924e28160bf843af193ea8a4569a3))

## 1.0.0 (2026-02-24)


### Features

* Add corrs support and fix users secret (MAPCO-9559) ([#40](https://github.com/MapColonies/3d-extractable-management/issues/40)) ([68e1845](https://github.com/MapColonies/3d-extractable-management/commit/68e1845d4b59fcf73878b21b9aa7d2466c8c9415))
* added first implemantation of openapi ([ca90e5d](https://github.com/MapColonies/3d-extractable-management/commit/ca90e5dfcb75b650fcd6893ccc698abb4d2318ca))
* added first implementation of openapi (MAPCO-9550) ([f9a1aea](https://github.com/MapColonies/3d-extractable-management/commit/f9a1aea70d617226beee864eb35639e66c0db65c))
* added remarks to delete record and audit-log (MAPCO-9897, MAPCO-9898) ([#42](https://github.com/MapColonies/3d-extractable-management/issues/42)) ([d791d2b](https://github.com/MapColonies/3d-extractable-management/commit/d791d2bb78e68e1b9c378253eb1f7189de3e3c03))
* added user auth configuration with deployment (MAPCO-9551, MAPCO-9557) ([#17](https://github.com/MapColonies/3d-extractable-management/issues/17)) ([3226ab7](https://github.com/MapColonies/3d-extractable-management/commit/3226ab7a57c0f166ba56fcb1962f961fd81e3b12))
* added validation against external services (MAPCO-9708, MAPCO-9824) ([#22](https://github.com/MapColonies/3d-extractable-management/issues/22)) ([1fb9297](https://github.com/MapColonies/3d-extractable-management/commit/1fb92977c7f341b080c2464661cd7c2fe086415c))
* adding getRecords ([db74d96](https://github.com/MapColonies/3d-extractable-management/commit/db74d9667b4b4bcdb4746bfeba20e76ac1fb1b77))
* nginx and authentication support (MAPCO-9559) ([#18](https://github.com/MapColonies/3d-extractable-management/issues/18)) ([ae9d004](https://github.com/MapColonies/3d-extractable-management/commit/ae9d004a8ef6ede939f755b1b4d0dc82ff862e93))
* typeorm with migrations and connection to openapi (MAPCO-9555, MAPCO-9556) ([#20](https://github.com/MapColonies/3d-extractable-management/issues/20)) ([3a47784](https://github.com/MapColonies/3d-extractable-management/commit/3a47784e8a2bc80261466ae00c90e0da1e5c2d15))


### Bug Fixes

* Fix cors in nGinx (MAPCO-9559) ([#44](https://github.com/MapColonies/3d-extractable-management/issues/44)) ([d7c81b6](https://github.com/MapColonies/3d-extractable-management/commit/d7c81b62a0a520494e8582ad5c8fb1af6f7984f5))
* fix docker build ([#24](https://github.com/MapColonies/3d-extractable-management/issues/24)) ([a9cc497](https://github.com/MapColonies/3d-extractable-management/commit/a9cc497d445a0eafb7c2eaa98d760f47ad876ce3))
* fix install ([#21](https://github.com/MapColonies/3d-extractable-management/issues/21)) ([5fa22ba](https://github.com/MapColonies/3d-extractable-management/commit/5fa22bac0a5aed07aa79062248cf344e7c08cac1))
* fixing container issues ([d79225b](https://github.com/MapColonies/3d-extractable-management/commit/d79225bc6caaac83cc4789f6ed7a3ec30e9a8bf2))
* fixing container issues ([e532158](https://github.com/MapColonies/3d-extractable-management/commit/e532158cd52b31015a9706142d84b03192b84425))
