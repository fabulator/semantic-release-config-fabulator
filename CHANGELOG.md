# Change Log
All notable changes to this project will be documented in this file.

## v8.3.0 (2026-12-20)
### Changed
- [dfd8eda](https://github.com/fabulator/semantic-release-config-fabulator/commit/dfd8eda458ac9be1e7a09136c8cc00af20eb6323) Update Node.js to >=26.15.1 (#296)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>

## v8.2.0 (2026-12-11)
### Changed
- [a053541](https://github.com/fabulator/semantic-release-config-fabulator/commit/a05354119e8faec50866297ee4bb1c4687235127) Update Node.js to >=26.15.0 (#294)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>

## v8.1.0 (2026-12-03)
### Changed
- [a69d2bb](https://github.com/fabulator/semantic-release-config-fabulator/commit/a69d2bbd24085d325667b0fe9b7f3cc3465e6083) Update Node.js to >=26.14.0 (#293)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
- [c12c9a5](https://github.com/fabulator/semantic-release-config-fabulator/commit/c12c9a56082cb3c036bc09d4287490eaea15a469) Update dev dependency eslint-config-fabulator to v7  (#292)

* Changed: Update dev dependency eslint-config-fabulator to v7 NO_RELEASE

* Fixed: eslint rules

---------

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
Co-authored-by: Michal Ozogán <michal@ozogan.eu>

## v8.0.2 (2026-11-24)
### Fixed
- [efd7621](https://github.com/fabulator/semantic-release-config-fabulator/commit/efd7621daf65ffc43518d462bd0ea70d397885f9) Ignore commits hidden from changelog when deciding release type (#291)

Commits marked to be hidden from the changelog still affected the version bump,
so a hidden "Changed:" commit turned a "Fixed:"-only release into a minor one.
They are now skipped when deciding the release type, including the BREAKING check.

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

## v8.0.1 (2026-11-24)
### Docs
- [4eae03b](https://github.com/fabulator/semantic-release-config-fabulator/commit/4eae03bcda8e4cc305fac6b3fb7907472a032612) Add usage and commit message rules to README

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

## v8.0.0 (2026-11-24)
### Fixed
- [137c086](https://github.com/fabulator/semantic-release-config-fabulator/commit/137c086ce6ffb3947f2fd39f5b0ceefe6b643e9b) Release push permission in CI and update ESLint to v10 (#288)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>

### chore(deps)
- [8762106](https://github.com/fabulator/semantic-release-config-fabulator/commit/876210621cb24e09bc903c417199e373eb6955dd) changed: update node.js to >=26.13.1 (#284)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>

### Changed
- [a9a9ac1](https://github.com/fabulator/semantic-release-config-fabulator/commit/a9a9ac1cfb8a446f00566900fabec03a362f9ce6) Update all dependencies, require Node 26, migrate to ESLint 9 and enable npm trusted publishing BREAKING (#285)

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
- [98fd68c](https://github.com/fabulator/semantic-release-config-fabulator/commit/98fd68c544944c0ba6f3f6ba979e0355088f9855) Update Github Flow  dependency node to v20.20.2 (#278)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
- [b022582](https://github.com/fabulator/semantic-release-config-fabulator/commit/b022582fbbca62a3ee7e490c30da0509dabff5f2) Update Github Flow  dependency node to v20.20.1 (#277)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
- [9ea730a](https://github.com/fabulator/semantic-release-config-fabulator/commit/9ea730adaa393e6e476cd1f207a6ca510998f300) Update Github Flow  dependency node to v20.20.0 (#275)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
- [e193cd4](https://github.com/fabulator/semantic-release-config-fabulator/commit/e193cd428b1b450f8f7da86e39f46ea696ecf134) Update Github Flow  dependency node to v20.19.6 (#271)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
- [15cd1fc](https://github.com/fabulator/semantic-release-config-fabulator/commit/15cd1fcd4cd1d2c7c9104b59329cc2d53e891e35) Update Github Flow  dependency node to v20.19.5 (#263)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
- [3f40765](https://github.com/fabulator/semantic-release-config-fabulator/commit/3f40765c1b408b193177adb9dd905f76a06eb884) Update Github Flow  dependency node to v20.19.4 (#259)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
- [1eefb61](https://github.com/fabulator/semantic-release-config-fabulator/commit/1eefb610df42b266d7e52a6a462ae91b6cf57b95) Update Github Flow  dependency node to v20.19.3 (#257)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
- [6bfb377](https://github.com/fabulator/semantic-release-config-fabulator/commit/6bfb377b4f2d79941eb33e980345c00e69560938) Update Github Flow  dependency node to v20.19.2 (#251)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
- [8aea405](https://github.com/fabulator/semantic-release-config-fabulator/commit/8aea405fdabff724dde66df44b16695edde7c730) Update Github Flow  dependency node to v20.19.1 (#250)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
- [217fa82](https://github.com/fabulator/semantic-release-config-fabulator/commit/217fa82fb609b7c8f60a026f84214102e4f96850) Update Github Flow  dependency node to v20.19.0 (#244)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
- [c2b5a5c](https://github.com/fabulator/semantic-release-config-fabulator/commit/c2b5a5c96d41f876820c691638d39410b53adf2c) Update Github Flow  dependency node to v20.18.3 (#242)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>

## v7.0.0 (2023-12-16)
### Changed
- [64f0bc9](https://github.com/fabulator/semantic-release-config-fabulator/commit/64f0bc9601a21a6cef237b23c9bd33dbbc3bb74a) Bump release BREAKING
- [19efb17](https://github.com/fabulator/semantic-release-config-fabulator/commit/19efb174d34acd6659e088be2aeae8485b6f5a00) Bump all dependencies BREAKING

## v6.0.1 (2023-07-22)
### Fixed
- [0f6d683](https://github.com/fabulator/semantic-release-config-fabulator/commit/0f6d6839dd0991bced669a0be939e9079610c3f5) Docker release

## v6.0.0 (2023-03-23)
### Changed
- [4533815](https://github.com/fabulator/semantic-release-config-fabulator/commit/4533815a25454d930be9fbf0f932af9fd5288f57) Update dependency execa to v7 BREAKING (#135)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>

## v5.1.1 (2022-12-25)

## v5.1.0 (2022-12-25)
### Changed
- [e8f849c](https://github.com/fabulator/semantic-release-config-fabulator/commit/e8f849c0b3f6b72441a104374bcd2a0093bd235c) Update dependencies

## v5.0.0 (2022-08-20)
### Changed
- [cb8b5e6](https://github.com/fabulator/semantic-release-config-fabulator/commit/cb8b5e616d6041f94e3b4e18c4cce3acf3d911f1) Update dependency commitlint-config-fabulator to v5 BREAKING (#110)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>

## v4.0.0 (2022-08-13)
### Changed
- [dfb387f](https://github.com/fabulator/semantic-release-config-fabulator/commit/dfb387fc2833b3178f7d3e2f78d95a2c22e30e2d) Update dependency luxon to v3 BREAKING (#103)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
- [b4b83f4](https://github.com/fabulator/semantic-release-config-fabulator/commit/b4b83f4578abf5e951a558601005b7c6c0bc830c) Update actions/setup-node action to v3 (#85)  

Co-authored-by: Renovate Bot <bot@renovateapp.com>
- [219eb6a](https://github.com/fabulator/semantic-release-config-fabulator/commit/219eb6a0226eaba1d2e529177556491a1e1dd8be) Update actions/checkout action to v3 (#86)  

Co-authored-by: Renovate Bot <bot@renovateapp.com>

## v3.3.0 (2022-02-06)
### Changed
- [261badf](https://github.com/fabulator/semantic-release-config-fabulator/commit/261badfdcd11ac9ad43a5a3f7046a03c5878be9e) Update dependencies

## v3.2.13 (2022-01-31)
### Fixed
- [cf22770](https://github.com/fabulator/semantic-release-config-fabulator/commit/cf22770ad62fc2f2ddc9b24042bb3e10f1296946) Update lock for security updated

## v3.2.12 (2022-01-24)
### Fixed
- [009a3db](https://github.com/fabulator/semantic-release-config-fabulator/commit/009a3dbef0b374e649307a3477369834c8fc8145) Update lock for security updated

## v3.2.11 (2022-01-17)
### Fixed
- [b65f411](https://github.com/fabulator/semantic-release-config-fabulator/commit/b65f4114461c41e7d4e10e1d49dd701e392f7043) Update lock for security updated

## v3.2.10 (2022-01-10)
### Fixed
- [2344a34](https://github.com/fabulator/semantic-release-config-fabulator/commit/2344a3486cc57a96ded72bf5de273629b787c1f8) Update lock for security updated

## v3.2.9 (2022-01-03)
### Fixed
- [58b06d9](https://github.com/fabulator/semantic-release-config-fabulator/commit/58b06d9ef614d39cdc03df73da8feb811a079ce3) Update lock for security updated

## v3.2.8 (2021-12-27)
### Fixed
- [5cb7220](https://github.com/fabulator/semantic-release-config-fabulator/commit/5cb72206d2194021ae7477d001a5bdf9ff88f6f1) Update lock for security updated

## v3.2.7 (2021-12-20)
### Fixed
- [84bc005](https://github.com/fabulator/semantic-release-config-fabulator/commit/84bc0051a947eda8b7beb937d551305407d04e6a) Update lock for security updated

## v3.2.6 (2021-12-20)
### Fixed
- [a1a49e3](https://github.com/fabulator/semantic-release-config-fabulator/commit/a1a49e35b3fb6ff952e8aa13ae3b7b7f6fb13a88) Update lock for security updated

## v3.2.5 (2021-12-13)
### Fixed
- [f6968ca](https://github.com/fabulator/semantic-release-config-fabulator/commit/f6968ca55c8156c5149cdfeaa0096e97af7a90b2) Update lock for security updated

## v3.2.4 (2021-12-06)
### Fixed
- [4737f42](https://github.com/fabulator/semantic-release-config-fabulator/commit/4737f42a4fa1c65423dcef29c2669e9a352da490) Update lock for security updated

## v3.2.3 (2021-11-29)
### Fixed
- [10ca1bb](https://github.com/fabulator/semantic-release-config-fabulator/commit/10ca1bb37df492245fc5df8aa4fa45a883eaa421) Update lock for security updated

## v3.2.2 (2021-11-29)
### Fixed
- [c7fbdbf](https://github.com/fabulator/semantic-release-config-fabulator/commit/c7fbdbf3fbe6488fe5d6d852199333c662ab505b) Update lock for security updated

## v3.2.1 (2021-11-22)
### Fixed
- [514b68b](https://github.com/fabulator/semantic-release-config-fabulator/commit/514b68b37ec8c59c13b28c1e2825d78a3ffa01e1) Update lock for security updated

## v3.2.0 (2021-11-09)
### Changed
- [bf16b1a](https://github.com/fabulator/semantic-release-config-fabulator/commit/bf16b1ac775d0d935cff47d943cf2b7f5f6a792f) Update packages

## v3.1.0 (2021-11-09)
### Other
- [60dd97d](https://github.com/fabulator/semantic-release-config-fabulator/commit/60dd97d872937b1d27849bfb1979225ea4e83011) WIP

### Changed
- [a023802](https://github.com/fabulator/semantic-release-config-fabulator/commit/a02380222f85cb1ade21e9dc946b6a3d047c29dc) Update packages

## v3.0.6 (2021-11-08)
### Fixed
- [eff9a01](https://github.com/fabulator/semantic-release-config-fabulator/commit/eff9a0183c1e513a7df38198cac866bad0984c75) Update lock for security updated

## v3.0.5 (2021-11-08)
### Fixed
- [ad08d1b](https://github.com/fabulator/semantic-release-config-fabulator/commit/ad08d1b982965ed482e9e6f463c755f8cbfeb302) Update lock for security updated

## v3.0.4 (2021-11-01)
### Fixed
- [bc3c72f](https://github.com/fabulator/semantic-release-config-fabulator/commit/bc3c72f35f53875a2380b837683e1a6b886f771e) Update lock for security updated

## v3.0.3 (2021-10-11)
### Fixed
- [a11f2fb](https://github.com/fabulator/semantic-release-config-fabulator/commit/a11f2fbe42fd28be09ffa60dd2472a943336bbb1) Update lock for security updated

## v3.0.2 (2021-10-04)
### Fixed
- [bfe46a2](https://github.com/fabulator/semantic-release-config-fabulator/commit/bfe46a2a3356dc086123ff0c76162edd85ace73a) Update lock for security updated

## v3.0.1 (2021-10-03)
### Fixed
- [1004be0](https://github.com/fabulator/semantic-release-config-fabulator/commit/1004be050171d4189337ace3a983f92cfd16d888) Update lock for security updated

## v3.0.0 (2021-10-03)
### Other
- [3a8278e](https://github.com/fabulator/semantic-release-config-fabulator/commit/3a8278e1299194923ea028b13a1bc28120a8a914) WIP
- [9737fe2](https://github.com/fabulator/semantic-release-config-fabulator/commit/9737fe23c7749e64e4ac13543d3ef443bb03775c) WIP

### Changed
- [aa680ea](https://github.com/fabulator/semantic-release-config-fabulator/commit/aa680eaf64162d8b481495db6191b14d7b5f9310) Update dependencies BREAKING

## v2.6.2 (2021-07-18)
### Fixed
- [542e4f9](https://github.com/fabulator/semantic-release-config-fabulator/commit/542e4f9f280de20287f6cade6b978a9891f465f5) Update dependencies

## v2.6.1 (2020-09-19)
### Fixed
- [8c336f4](https://github.com/fabulator/semantic-release-config-fabulator/commit/8c336f4140d02e1623cda517b2ab4544cf024424) Security lock update (#39)

Co-authored-by: Renovate Bot <bot@renovateapp.com>

## v2.6.0 (2020-08-01)
### Changed
- [9f5998a](https://github.com/fabulator/semantic-release-config-fabulator/commit/9f5998a7046a4867d8cdf5a3de1a53fcc0c24db6) Update dependencies
- [6723393](https://github.com/fabulator/semantic-release-config-fabulator/commit/6723393984316d1f348bd7ec707f79d226d9abe4) Update dev dependency eslint-config-fabulator to v1.0.2 

## v2.5.0 (2020-07-18)
### Changed
- [282359e](https://github.com/fabulator/semantic-release-config-fabulator/commit/282359e3ed84ed16b67d09cb22e105d68d6f2208) Migrate to eslint-config-fabulator

## v2.4.1 (2020-07-18)
### Fixed
- [ac6b0f8](https://github.com/fabulator/semantic-release-config-fabulator/commit/ac6b0f842045535e940f0fb051b38b3a34a19ba7) Publishing

## v2.4.0 (2020-07-18)
### Changed
- [173c5e3](https://github.com/fabulator/semantic-release-config-fabulator/commit/173c5e35dd5654769d09ec0294ab82f34066aa74) Migrate to semantic-release-config-fabulator

## v2.3.0 (2020-07-08)
### Changed
- [f4a2336](https://github.com/fabulator/semantic-release-config-fabulator/commit/f4a2336d445d0c55522f4bc91e9173d0d4ba8f0d) Update dependency execa to v4.0.3

## v2.2.0 (2020-05-23)
### Changed
- [8ac3827](https://github.com/fabulator/semantic-release-config-fabulator/commit/8ac3827e8978c22c992c8dc60c0eb0507baf12d1) Update dependency execa to v4.0.2

## v2.1.0 (2020-05-16)
### Changed
- [6b36e1c](https://github.com/fabulator/semantic-release-config-fabulator/commit/6b36e1ca1465789cc11e822a51aec2a1be3e3435) Update dependency execa to v4.0.1

## v2.0.0 (2020-05-16)
### Changed
- [f22e70d](https://github.com/fabulator/semantic-release-config-fabulator/commit/f22e70d20ba8dedde3a5b4d70b79a1e16df70392) Update dependency semver to v7 BREAKING (#19)

Co-authored-by: Renovate Bot <bot@renovateapp.com>
- [4b4d32d](https://github.com/fabulator/semantic-release-config-fabulator/commit/4b4d32d01e9015bc6e042db71c672cea8dc5390e) Update dependency execa to v4 BREAKING (#21)

Co-authored-by: Renovate Bot <bot@renovateapp.com>

## v1.26.0 (2020-05-05)
### Changed
- [9a8862a](https://github.com/fabulator/semantic-release-config-fabulator/commit/9a8862aee50e958beda5a0dbda95a8d662988a9a) Update dependency luxon to v1.24.1

## v1.25.0 (2020-04-04)
### Changed
- [9bf7366](https://github.com/fabulator/semantic-release-config-fabulator/commit/9bf7366a3c0dfcf8d63148f304a08a1409936dc4) Update dependency luxon to v1.23.0

## v1.24.0 (2020-03-26)
### Changed
- [90cea9c](https://github.com/fabulator/semantic-release-config-fabulator/commit/90cea9ccd8ee27243d7c594da73ce371c44ed58b) Update dependency luxon to v1.22.2
- [e3b6deb](https://github.com/fabulator/semantic-release-config-fabulator/commit/e3b6deb1bd53c330f23804e4560db9bd2bd03b6d) Update dev dependency @socifi/eslint-config to v2.10.2 

## v1.23.0 (2020-01-28)
### Changed
- [f9c4729](https://github.com/fabulator/semantic-release-config-fabulator/commit/f9c47295f2c9382af85423358c4c335ef56a1356) Update dependency semantic-release to v16.0.4

## v1.22.0 (2020-01-27)
### Changed
- [a9f9bbd](https://github.com/fabulator/semantic-release-config-fabulator/commit/a9f9bbd87237038994506b691aea7714c2db0e0d) Update dependency luxon to v1.22.0

## v1.21.0 (2020-01-23)
### Changed
- [29575a8](https://github.com/fabulator/semantic-release-config-fabulator/commit/29575a8cdfe4af982b1f7f5d887a1d2867da42a5) Update dependency semantic-release to v16.0.3

## v1.20.0 (2020-01-16)
### Changed
- [3c4bf62](https://github.com/fabulator/semantic-release-config-fabulator/commit/3c4bf627a0f7b238ed3f1086bfc5e4fe37d3fda3) Update dependency semantic-release to v16.0.2

## v1.19.0 (2020-01-11)
### Changed
- [32f5419](https://github.com/fabulator/semantic-release-config-fabulator/commit/32f5419552a1c2c2f7c579d6137c72a9ee0ff8e9) Update semantic-release monorepo

## v1.18.0 (2019-12-20)
### Changed
- [e126ae9](https://github.com/fabulator/semantic-release-config-fabulator/commit/e126ae9851c65b7e8bde0b46c944730d12a167ea) Update semantic-release monorepo

## v1.17.0 (2019-12-14)
### Changed
- [7afa58a](https://github.com/fabulator/semantic-release-config-fabulator/commit/7afa58a4d5b58da81ccbfed5311ab4d16504d025) Update dependency semantic-release to v16.0.0-beta.46

## v1.16.0 (2019-12-11)
### Changed
- [7f0c99e](https://github.com/fabulator/semantic-release-config-fabulator/commit/7f0c99e0575296f588f74aec82538c4704321151) Update dependency semantic-release to v16.0.0-beta.45

## v1.15.0 (2019-12-07)
### Changed
- [0fe2a73](https://github.com/fabulator/semantic-release-config-fabulator/commit/0fe2a733b09b8f4e23e4f9bd5efceea275ba643a) Update semantic-release monorepo

## v1.14.0 (2019-11-29)
### Changed
- [960cf81](https://github.com/fabulator/semantic-release-config-fabulator/commit/960cf81ea37b5af439b7597dec2f34ba78841396) Update semantic-release monorepo

## v1.13.0 (2019-11-29)
### Changed
- [cf43cdc](https://github.com/fabulator/semantic-release-config-fabulator/commit/cf43cdcf0ea71f98d5d50976fe0541fa74e9b4e7) Update dependency luxon to v1.21.3

## v1.12.0 (2019-11-26)
### Changed
- [61d3c39](https://github.com/fabulator/semantic-release-config-fabulator/commit/61d3c39457a5231b4f8a553d9a277cc036531860) Update dependency execa to v3.4.0

## v1.11.0 (2019-11-24)
### Changed
- [5914da4](https://github.com/fabulator/semantic-release-config-fabulator/commit/5914da4074ed7005974b7bf3e1a53ec833cbaa0b) Update dependency semantic-release to v16.0.0-beta.36

## v1.10.0 (2019-11-22)
### Changed
- [3bb8b7a](https://github.com/fabulator/semantic-release-config-fabulator/commit/3bb8b7a389dc86a3a64d8d1d21e6402cda74727e) Update semantic-release monorepo

## v1.9.0 (2019-11-19)
### Changed
- [cb00948](https://github.com/fabulator/semantic-release-config-fabulator/commit/cb00948f3e4d204a20aca9443649a51302e40590) Update dependency luxon to v1.21.2

## v1.8.0 (2019-11-13)
### Changed
- [bba83f1](https://github.com/fabulator/semantic-release-config-fabulator/commit/bba83f1393cf6220516b50d4a8ca9875bfc9d82d) Update dependency execa to v3.3.0

## v1.7.0 (2019-11-09)
### Changed
- [fd9c9c0](https://github.com/fabulator/semantic-release-config-fabulator/commit/fd9c9c0dd4b8bcf19b0b282b8d94380956754455) Update semantic-release monorepo

## v1.6.0 (2019-11-06)
### Changed
- [f2e512b](https://github.com/fabulator/semantic-release-config-fabulator/commit/f2e512b88f05c5aa58fff08caa37393a8e1bb8c3) Update dependency luxon to ^1.21.1

## v1.5.0 (2019-11-02)
### Changed
- [da086b7](https://github.com/fabulator/semantic-release-config-fabulator/commit/da086b7b9509c5ac287ea2b1b66c1f81d60f3a93) Update dependency luxon to ^1.21.0

## v1.4.1 (2019-10-26)
### Fixed
- [e1ff7ba](https://github.com/fabulator/semantic-release-config-fabulator/commit/e1ff7bad5a0dbf75f3ac6be14570662766a1ee5c) Revert putting compiled source code to releases. Needs more testing.

## v1.4.0 (2019-10-26)
### Added
- [bbcd431](https://github.com/fabulator/semantic-release-config-fabulator/commit/bbcd43129b8a2828971d2b6c35a80c1d7a1c53e6) EsLinter
- [bbcd431](https://github.com/fabulator/semantic-release-config-fabulator/commit/bbcd43129b8a2828971d2b6c35a80c1d7a1c53e6) Include compiled code in github release.

### Changed
- [3811e28](https://github.com/fabulator/semantic-release-config-fabulator/commit/3811e2855b29697f8b012f92f39e43b90424c866) Nicer looking release title
- [b208610](https://github.com/fabulator/semantic-release-config-fabulator/commit/b20861075f2c0db14a17fcd110511f1175373835) Update dev dependency renovate-config-fabulator to ^1.2.1 

### Fixed
- [3811e28](https://github.com/fabulator/semantic-release-config-fabulator/commit/3811e2855b29697f8b012f92f39e43b90424c866) Remove unnesesary package renovate config.

## [1.3.2] 2019-10-20
### Fixed
- [ab2b936](https://github.com/fabulator/semantic-release-config-fabulator/commit/ab2b9361e360fa92abb5ecb02e967ab288e99f64) Links in changelog.

## [1.3.1] 2019-10-20
### Fixed
- [70af709](https://github.com/fabulator/semantic-release-config-fabulator/commit/70af709e2268f71f17704f6308e6374b271978dc) Do not include merge messages in changelog.

## [1.3.0] 2019-10-20
### Fixed
- [702a6e9](https://github.com/fabulator/semantic-release-config-fabulator/commit/702a6e948ca51c9683f72b292cff1bcdc3718c62) Link in changelog.

### Changed
- [b2bcd92](https://github.com/fabulator/semantic-release-config-fabulator/commit/b2bcd923b814c35041bcfc0b8731f4fac856e0d5) Update repo @socifi/commitlint-config 

## [1.2.0] 2019-10-20
### Merge branch 'master' of github.com
- [91716af](https://github.com/fabulator/semantic-release-config-fabulator/commit/91716af0512fb970b0edb15cd716ff87b055c1c3) fabulator/semantic-release-config-fabulator

### Added
- [838e730](https://github.com/fabulator/semantic-release-config-fabulator/commit/838e7303edac7bf900d2cdd6a93bbc56ce810f81) Link to commits in messages.

## [1.1.7] 2019-10-20
### Fixed
- Handling changelog when merging from branches

## [1.1.6] 2019-10-20
### Fixed
- No release tag for changelog commiting

## [1.1.5] 2019-10-20
### Fixed
- No release tag for changelog commiting

## [1.1.4] 2019-10-20
### Fixed
- Not publish to npm with docker build

## [1.1.3] 2019-10-20
### Fixed
- Not publish to npm with docker build

## [1.1.2] 2019-10-20
### Fixed
- Missing variable in docker config

## [1.1.1] 2019-10-20
### Fixed
- Missing dependency semantic-release-docker

## [1.1.0] 2019-10-20
### Added
- Docker publishing.
- Multiple changelog messages in on commit.

## [1.0.3] 2018-12-22
### Fixed
- Commit message

## [1.0.2] 2018-12-22
### Fixed
- Rename source directory to dir

## [1.0.1] 2018-12-22
### Fixed
- Convert dev dependencies to regular dependency.

## [1.0.0] 2018-12-22
### Added
- New repo :)

## [0.1.0] - 2018-12-22
- Project start
