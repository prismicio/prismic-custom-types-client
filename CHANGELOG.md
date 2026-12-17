# Changelog

All notable changes to this project will be documented in this file. See [standard-version](https://github.com/conventional-changelog/standard-version) for commit guidelines.

## [2.2.0](https://github.com/prismicio/prismic-custom-types-client/compare/v2.1.0...v2.2.0) (2026-12-17)


### Features

* support any Prismic host with the host option ([#24](https://github.com/prismicio/prismic-custom-types-client/issues/24)) ([12dfd48](https://github.com/prismicio/prismic-custom-types-client/commit/12dfd48928d7238b996922a2448712e022a8d8d0))


### Bug Fixes

* adapt to msw v3 ([bf914c7](https://github.com/prismicio/prismic-custom-types-client/commit/bf914c748488908b66c0a9ccb7a099132ed43bc4))

## [2.1.0](https://github.com/prismicio/prismic-custom-types-client/compare/v2.0.0...v2.1.0) (2024-06-20)

### Features

- support groups in groups ([#16](https://github.com/prismicio/prismic-custom-types-client/issues/16)) ([a215f71](https://github.com/prismicio/prismic-custom-types-client/commit/a215f7199571264d22ca1c2e17d8aeb57382688b))

### Documentation

- update `CONTRIBUTING.md` ([#17](https://github.com/prismicio/prismic-custom-types-client/issues/17)) ([c99d467](https://github.com/prismicio/prismic-custom-types-client/commit/c99d467c9738f8b87ac76f48ac76a179b9184bc1))

## [2.1.0-alpha.0](https://github.com/prismicio/prismic-custom-types-client/compare/v2.0.0...v2.1.0-alpha.0) (2024-06-06)

### Features

- support groups in groups ([e49feea](https://github.com/prismicio/prismic-custom-types-client/commit/e49feea8f90d931f99a93e068fa3d83c3315b858))

## [2.0.0](https://github.com/prismicio/prismic-custom-types-client/compare/v1.1.0...v2.0.0) (2024-06-04)

### ⚠ BREAKING CHANGES

- **bulk-update:** drop support for bulk endpoint

### Features

- **bulk-update:** replace bulk by bulk-update endpoint ([#15](https://github.com/prismicio/prismic-custom-types-client/issues/15)) ([477d2f7](https://github.com/prismicio/prismic-custom-types-client/commit/477d2f7dbeedede713f54de0902681ace930aee0))
- pass arbitrary options to `fetch()` with the `fetchOptions` parameter ([#9](https://github.com/prismicio/prismic-custom-types-client/issues/9)) ([ae76fe8](https://github.com/prismicio/prismic-custom-types-client/commit/ae76fe8e6fcd84f2e79745e57f687625325d0a94))
- support bulk transactions ([#10](https://github.com/prismicio/prismic-custom-types-client/issues/10)) ([38968f7](https://github.com/prismicio/prismic-custom-types-client/commit/38968f779b00ce8d62495438c14b87b2fe3c8f13))

### Bug Fixes

- make `@prismicio/client` a peer dependency ([#14](https://github.com/prismicio/prismic-custom-types-client/issues/14)) ([99d2b67](https://github.com/prismicio/prismic-custom-types-client/commit/99d2b675f7e974cff7ad1ea74f8f4f3c37884e98))
- replace `@prismicio/types` with `@prismicio/client` ([#11](https://github.com/prismicio/prismic-custom-types-client/issues/11)) ([77474e6](https://github.com/prismicio/prismic-custom-types-client/commit/77474e63f6907639f3f3ed8c7a9cee80116e8692))

### Chore

- **deps:** update all dependencies ([#12](https://github.com/prismicio/prismic-custom-types-client/issues/12)) ([2c5330e](https://github.com/prismicio/prismic-custom-types-client/commit/2c5330e41c921f7d536db4a84c021ffd4776ed74))
- **release:** 1.2.0 ([c662c3f](https://github.com/prismicio/prismic-custom-types-client/commit/c662c3f57464653e654ae4e48d6506b6c44ba6c0))
- **release:** 1.3.0 ([bd7f977](https://github.com/prismicio/prismic-custom-types-client/commit/bd7f9774e505e39262ab030e66213d88341f19cd))
- **release:** 1.3.1 ([1fff28f](https://github.com/prismicio/prismic-custom-types-client/commit/1fff28fc39e40c672f8002fbcb00af8792f331b3))

## [2.0.0-alpha.1](https://github.com/prismicio/prismic-custom-types-client/compare/v2.0.0-alpha.0...v2.0.0-alpha.1) (2024-05-29)

## [2.0.0-alpha.0](https://github.com/prismicio/prismic-custom-types-client/compare/v1.1.0...v2.0.0-alpha.0) (2024-05-29)

### ⚠ BREAKING CHANGES

- **bulk-update:** drop support for bulk endpoint

### Features

- **bulk-update:** replace bulk by bulk-update endpoint ([abfcd13](https://github.com/prismicio/prismic-custom-types-client/commit/abfcd13b672d6bef7f119af2435db49373886741))
- pass arbitrary options to `fetch()` with the `fetchOptions` parameter ([#9](https://github.com/prismicio/prismic-custom-types-client/issues/9)) ([ae76fe8](https://github.com/prismicio/prismic-custom-types-client/commit/ae76fe8e6fcd84f2e79745e57f687625325d0a94))
- support bulk transactions ([#10](https://github.com/prismicio/prismic-custom-types-client/issues/10)) ([38968f7](https://github.com/prismicio/prismic-custom-types-client/commit/38968f779b00ce8d62495438c14b87b2fe3c8f13))

### Bug Fixes

- make `@prismicio/client` a peer dependency ([#14](https://github.com/prismicio/prismic-custom-types-client/issues/14)) ([99d2b67](https://github.com/prismicio/prismic-custom-types-client/commit/99d2b675f7e974cff7ad1ea74f8f4f3c37884e98))
- replace `@prismicio/types` with `@prismicio/client` ([#11](https://github.com/prismicio/prismic-custom-types-client/issues/11)) ([77474e6](https://github.com/prismicio/prismic-custom-types-client/commit/77474e63f6907639f3f3ed8c7a9cee80116e8692))

### Chore

- **deps:** update all dependencies ([#12](https://github.com/prismicio/prismic-custom-types-client/issues/12)) ([2c5330e](https://github.com/prismicio/prismic-custom-types-client/commit/2c5330e41c921f7d536db4a84c021ffd4776ed74))
- **release:** 1.2.0 ([c662c3f](https://github.com/prismicio/prismic-custom-types-client/commit/c662c3f57464653e654ae4e48d6506b6c44ba6c0))
- **release:** 1.3.0 ([bd7f977](https://github.com/prismicio/prismic-custom-types-client/commit/bd7f9774e505e39262ab030e66213d88341f19cd))
- **release:** 1.3.1 ([1fff28f](https://github.com/prismicio/prismic-custom-types-client/commit/1fff28fc39e40c672f8002fbcb00af8792f331b3))
- **releases:** release alpha as major ([82948fb](https://github.com/prismicio/prismic-custom-types-client/commit/82948fbc887e246244718b37f0d0e230ca5db827))

### [1.3.1](https://github.com/prismicio/prismic-custom-types-client/compare/v1.3.0...v1.3.1) (2024-04-17)

### Bug Fixes

- make `@prismicio/client` a peer dependency ([#14](https://github.com/prismicio/prismic-custom-types-client/issues/14)) ([99d2b67](https://github.com/prismicio/prismic-custom-types-client/commit/99d2b675f7e974cff7ad1ea74f8f4f3c37884e98))

## [1.3.0](https://github.com/prismicio/prismic-custom-types-client/compare/v1.2.0...v1.3.0) (2024-01-27)

### Features

- support bulk transactions ([#10](https://github.com/prismicio/prismic-custom-types-client/issues/10)) ([38968f7](https://github.com/prismicio/prismic-custom-types-client/commit/38968f779b00ce8d62495438c14b87b2fe3c8f13))

### Bug Fixes

- replace `@prismicio/types` with `@prismicio/client` ([#11](https://github.com/prismicio/prismic-custom-types-client/issues/11)) ([77474e6](https://github.com/prismicio/prismic-custom-types-client/commit/77474e63f6907639f3f3ed8c7a9cee80116e8692))

### Chore

- **deps:** update all dependencies ([#12](https://github.com/prismicio/prismic-custom-types-client/issues/12)) ([2c5330e](https://github.com/prismicio/prismic-custom-types-client/commit/2c5330e41c921f7d536db4a84c021ffd4776ed74))

## [1.2.0](https://github.com/prismicio/prismic-custom-types-client/compare/v1.1.0...v1.2.0) (2023-12-05)

### Features

- pass arbitrary options to `fetch()` with the `fetchOptions` parameter ([#9](https://github.com/prismicio/prismic-custom-types-client/issues/9)) ([ae76fe8](https://github.com/prismicio/prismic-custom-types-client/commit/ae76fe8e6fcd84f2e79745e57f687625325d0a94))

## [1.1.0](https://github.com/prismicio/prismic-custom-types-client/compare/v1.1.0-alpha.1...v1.1.0) (2023-03-28)

### Documentation

- typo ([e413fae](https://github.com/prismicio/prismic-custom-types-client/commit/e413fae2ca98dc64e30e8cabde3896191360d7f8))

## [1.1.0-alpha.1](https://github.com/prismicio/prismic-custom-types-client/compare/v1.0.2...v1.1.0-alpha.1) (2023-03-27)

### Features

- support `401 Unauthorized` errors ([937aabd](https://github.com/prismicio/prismic-custom-types-client/commit/937aabd51843e0751c6a40e66f8e2a5d459459bd))

### [1.0.2](https://github.com/prismicio/prismic-custom-types-client/compare/v1.0.1...v1.0.2) (2022-12-19)

### Bug Fixes

- no longer require `/customtypes` in the `endpoint` option ([#6](https://github.com/prismicio/prismic-custom-types-client/issues/6)) ([62f1950](https://github.com/prismicio/prismic-custom-types-client/commit/62f195072f45d89c90777db955f52ad2fd4eea73))

### [1.0.1](https://github.com/prismicio/prismic-custom-types-client/compare/v1.1.0-alpha.0...v1.0.1) (2022-12-15)

### Bug Fixes

- don't append trailing slash twice to endpoint ([8154b96](https://github.com/prismicio/prismic-custom-types-client/commit/8154b962c5c9224a17dc3c746148745e284e493f))

### Chore

- undo class extension ([e70ef49](https://github.com/prismicio/prismic-custom-types-client/commit/e70ef494371a7d16e20bd91881a54ab93c6a00f2))

## [1.1.0-alpha.0](https://github.com/prismicio/prismic-custom-types-client/compare/v1.0.0...v1.1.0-alpha.0) (2022-12-13)

### Features

- allow easier class extension ([e2586c8](https://github.com/prismicio/prismic-custom-types-client/commit/e2586c8a2d49a8c13b7b8ee979b3efcba60cc077))

### Chore

- **deps:** maintain dependencies ([8669412](https://github.com/prismicio/prismic-custom-types-client/commit/866941214355aa3d0587e4b74a0a8194cf4399ac))

## [1.0.0](https://github.com/prismicio/prismic-custom-types-client/compare/v0.0.7...v1.0.0) (2022-09-03)

### ⚠ BREAKING CHANGES

- remove deprecated `getAll()`, `getByID()`, `insert()`, `update()`, and `remove()` methods (#4)

### Features

- remove deprecated `getAll()`, `getByID()`, `insert()`, `update()`, and `remove()` methods ([#4](https://github.com/prismicio/prismic-custom-types-client/issues/4)) ([05dcb18](https://github.com/prismicio/prismic-custom-types-client/commit/05dcb187d4a55fe7f5090b61101020b26867dc5d))

### Bug Fixes

- use narrower type for `FetchLike` ([#3](https://github.com/prismicio/prismic-custom-types-client/issues/3)) ([a62a894](https://github.com/prismicio/prismic-custom-types-client/commit/a62a89460c5bf0d4bd20c9efd9528bf6afa3d94a))

### [0.0.7](https://github.com/prismicio/prismic-custom-types-client/compare/v0.0.6...v0.0.7) (2022-03-17)

### Features

- rename Custom Type-related methods to include "CustomType" ([#2](https://github.com/prismicio/prismic-custom-types-client/issues/2)) ([999b3f7](https://github.com/prismicio/prismic-custom-types-client/commit/999b3f7d6be845c63e7709e6f483123108ce02e7))

### [0.0.6](https://github.com/prismicio/prismic-custom-types-client/compare/v0.0.5...v0.0.6) (2021-09-14)

### Chore

- update @prismicio/types ([91c27d7](https://github.com/prismicio/prismic-custom-types-client/commit/91c27d7720696e61c67936928077f08193eac70c))

### [0.0.5](https://github.com/prismicio/prismic-custom-types-client/compare/v0.0.4...v0.0.5) (2021-09-14)

### Chore

- update dependencies ([bb8c873](https://github.com/prismicio/prismic-custom-types-client/commit/bb8c87314b80c866b49b6cc8a40cb0f1c3c318fd))

### [0.0.4](https://github.com/prismicio/prismic-custom-types-client/compare/v0.0.3...v0.0.4) (2021-08-11)

### Chore

- add eslint-plugin-tsdoc and prettier-plugin-jsdoc ([71a7746](https://github.com/prismicio/prismic-custom-types-client/commit/71a7746ad1b16b097bd8d21b71fe848e19b2caae))
- update dependencies ([74a11fc](https://github.com/prismicio/prismic-custom-types-client/commit/74a11fc3f6e6511dea1543b75f7d3dc92061dd56))

### [0.0.3](https://github.com/prismicio/prismic-custom-types-client/compare/v0.0.2...v0.0.3) (2021-07-14)

### Bug Fixes

- use correct Shared Slices endpoints ([5e073be](https://github.com/prismicio/prismic-custom-types-client/commit/5e073bea48ba970cc9e2bb4bf30b267ed7b399a3))

### Chore

- update dependencies ([fb12098](https://github.com/prismicio/prismic-custom-types-client/commit/fb12098971c727d2b3a335165960d2b16230cf49))

### [0.0.2](https://github.com/prismicio/prismic-custom-types-client/compare/v0.0.1...v0.0.2) (2021-07-13)

### Bug Fixes

- correct return type for getAll ([f6a96a4](https://github.com/prismicio/prismic-custom-types-client/commit/f6a96a4b4faa19af583f1a318abd05faaed28293))

### Chore

- remove private property from package.json ([ee5e207](https://github.com/prismicio/prismic-custom-types-client/commit/ee5e207074a605221af49255f90c4e35535355b3))

### 0.0.1 (2021-07-08)

### Features

- complete implementation with tests ([6e98185](https://github.com/prismicio/prismic-custom-types-client/commit/6e981851f5d5222177ed5ed6d33a6b09193b91c9))
- initial commit ([f08fc82](https://github.com/prismicio/prismic-custom-types-client/commit/f08fc82710ec663e890c6ff339830b4c91998183))

### Documentation

- add examples ([6acafca](https://github.com/prismicio/prismic-custom-types-client/commit/6acafcad9878fa9004bbc8697818d22f3f66bd68))
- add TSDoc ([b8c39c8](https://github.com/prismicio/prismic-custom-types-client/commit/b8c39c89e22af557cca619157091c10767e9d8ae))
- update README wording ([62da71e](https://github.com/prismicio/prismic-custom-types-client/commit/62da71e02216bb6735559c298bb0311c21885b78))

### Chore

- move @prismicio/types to devDependencies ([e8e1623](https://github.com/prismicio/prismic-custom-types-client/commit/e8e162378912ae4392c5c5f550f2e4d1ef7b99bf))
- update dependencies ([5f714a4](https://github.com/prismicio/prismic-custom-types-client/commit/5f714a49de12cafa99843d809a989cf645f7e736))
- update pull request template ([422078a](https://github.com/prismicio/prismic-custom-types-client/commit/422078a39c75ad8c35730013825ec9d384611d18))
