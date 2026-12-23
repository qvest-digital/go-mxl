# Changelog

## [1.1.0-rc.23](https://github.com/qvest-digital/go-mxl/compare/v1.1.0-rc.22...v1.1.0-rc.23) (2026-12-23)


### Bug Fixes

* **docker:** ship the Base64.hpp MIT notice ([#139](https://github.com/qvest-digital/go-mxl/issues/139)) ([aa9f1a4](https://github.com/qvest-digital/go-mxl/commit/aa9f1a49eb75de4e747f83ce0e5ec4ca54acacc5))


### Dependencies

* **actions:** update oras-project/setup-oras action to v2.0.5 ([#141](https://github.com/qvest-digital/go-mxl/issues/141)) ([33c1629](https://github.com/qvest-digital/go-mxl/commit/33c1629eab9984c9eb1f6cc8231846b58dcf65d3))
* **docker:** update dependency go to v1.27.5 ([#144](https://github.com/qvest-digital/go-mxl/issues/144)) ([f5ad4ad](https://github.com/qvest-digital/go-mxl/commit/f5ad4ad566055039f1a7e34c4e2136570d25bc12))
* **docker:** update dependency linux-rdma/rdma-core to v64.1 ([#145](https://github.com/qvest-digital/go-mxl/issues/145)) ([0e4c89a](https://github.com/qvest-digital/go-mxl/commit/0e4c89afa937d934f50fbc0d0b7ba332e946f930))
* **docker:** update dependency linux-rdma/rdma-core to v66 ([#147](https://github.com/qvest-digital/go-mxl/issues/147)) ([3d3eee5](https://github.com/qvest-digital/go-mxl/commit/3d3eee557bdb41ba2bd4bc033854a6a360e797f7))
* **docker:** update dependency ofiwg/libfabric to v2.8.0 ([#146](https://github.com/qvest-digital/go-mxl/issues/146)) ([ca02fd5](https://github.com/qvest-digital/go-mxl/commit/ca02fd5aa4338afc1e230443a115ffd5863677ca))


### Continuous Integration

* **renovate:** track Go, rdma-core and libfabric in the image ([#143](https://github.com/qvest-digital/go-mxl/issues/143)) ([6e1197a](https://github.com/qvest-digital/go-mxl/commit/6e1197ae82e8da146eeba19349da3e3be5b15cdb))

## [1.1.0-rc.22](https://github.com/qvest-digital/go-mxl/compare/v1.1.0-rc.21...v1.1.0-rc.22) (2026-12-16)


### Bug Fixes

* **docker:** ship Go 1.26.12 and shadow 4.17.5 ([#137](https://github.com/qvest-digital/go-mxl/issues/137)) ([7f47d20](https://github.com/qvest-digital/go-mxl/commit/7f47d20ef857b151ee02e8ad767a86d1c5b20f8e))

## [1.1.0-rc.21](https://github.com/qvest-digital/go-mxl/compare/v1.1.0-rc.20...v1.1.0-rc.21) (2026-12-09)


### Bug Fixes

* **docker:** ship licenses of built components ([#135](https://github.com/qvest-digital/go-mxl/issues/135)) ([c82cae0](https://github.com/qvest-digital/go-mxl/commit/c82cae0dab655230cfbb19cf155d9f9247838f87))


### Dependencies

* **actions:** update github actions ([#129](https://github.com/qvest-digital/go-mxl/issues/129)) ([645481a](https://github.com/qvest-digital/go-mxl/commit/645481aa4729ad6b1982a487b40d6acce9bd6b66))

## [1.1.0-rc.20](https://github.com/qvest-digital/go-mxl/compare/v1.1.0-rc.19...v1.1.0-rc.20) (2026-12-09)


### Bug Fixes

* **docker:** ship glibc deb13u6 in the runtime ([d2d61bb](https://github.com/qvest-digital/go-mxl/commit/d2d61bb438002aa40c59c6f0dc7779aaa8459634))
* **docker:** ship OpenSSL 3.5.10 in the runtime ([d2d61bb](https://github.com/qvest-digital/go-mxl/commit/d2d61bb438002aa40c59c6f0dc7779aaa8459634))
* **docker:** ship shadow deb13u1 in the runtime ([d2d61bb](https://github.com/qvest-digital/go-mxl/commit/d2d61bb438002aa40c59c6f0dc7779aaa8459634))


### Continuous Integration

* release with the DMF Access app token ([#132](https://github.com/qvest-digital/go-mxl/issues/132)) ([f54914b](https://github.com/qvest-digital/go-mxl/commit/f54914b7a096bb31d3a6db43f5209a44c412f47a))

## [1.1.0-rc.19](https://github.com/qvest-digital/go-mxl/compare/v1.1.0-rc.18...v1.1.0-rc.19) (2026-12-02)


### Bug Fixes

* **docker:** ship libzstd1 deb13u1 ([9567f99](https://github.com/qvest-digital/go-mxl/commit/9567f9919244d9b82f6f18be4e80764496450444))
* **docker:** ship libzstd1 deb13u1 in the runtime image ([#130](https://github.com/qvest-digital/go-mxl/issues/130)) ([9567f99](https://github.com/qvest-digital/go-mxl/commit/9567f9919244d9b82f6f18be4e80764496450444))

## [1.1.0-rc.18](https://github.com/qvest-digital/go-mxl/compare/v1.1.0-rc.17...v1.1.0-rc.18) (2026-11-19)


### Bug Fixes

* **docker:** ship Go 1.26.11 ([#127](https://github.com/qvest-digital/go-mxl/issues/127)) ([06aa665](https://github.com/qvest-digital/go-mxl/commit/06aa6651d82f5a9ccf9910f8952f9b50cca4f6b3))

## [1.1.0-rc.17](https://github.com/qvest-digital/go-mxl/compare/v1.1.0-rc.16...v1.1.0-rc.17) (2026-11-16)


### Build System

* **docker:** pin vcpkg and check tarball checksums ([#125](https://github.com/qvest-digital/go-mxl/issues/125)) ([f75d076](https://github.com/qvest-digital/go-mxl/commit/f75d076da8272cd8d1860acd2ccab790878291bf))
* **docker:** pin vcpkg, check tarball checksums ([f75d076](https://github.com/qvest-digital/go-mxl/commit/f75d076da8272cd8d1860acd2ccab790878291bf))

## [1.1.0-rc.16](https://github.com/qvest-digital/go-mxl/compare/v1.1.0-rc.15...v1.1.0-rc.16) (2026-11-16)


### Miscellaneous

* **deps:** update docker/dockerfile docker tag to v1.28 ([#90](https://github.com/qvest-digital/go-mxl/issues/90)) ([f2ffc2f](https://github.com/qvest-digital/go-mxl/commit/f2ffc2fcf8aa6dcd4cbc07396334c2505f31c93b))
* **deps:** update docker/dockerfile docker tag to v1.29 ([#124](https://github.com/qvest-digital/go-mxl/issues/124)) ([7a824d3](https://github.com/qvest-digital/go-mxl/commit/7a824d33385dd0075796c356ffa03bfc5583833c))

## [1.1.0-rc.15](https://github.com/qvest-digital/go-mxl/compare/v1.1.0-rc.14...v1.1.0-rc.15) (2026-11-13)


### Features

* **docker:** record source-built components in the SBOM ([#122](https://github.com/qvest-digital/go-mxl/issues/122)) ([c567792](https://github.com/qvest-digital/go-mxl/commit/c567792a7a9b3a20919d07fb5f2632c8713376a9))


### Bug Fixes

* **docker:** ship Go 1.26.10 and zlib deb13u1 ([#120](https://github.com/qvest-digital/go-mxl/issues/120)) ([4032226](https://github.com/qvest-digital/go-mxl/commit/40322266937909c904297eaa550321ee4dd9d1e1))

## [1.1.0-rc.14](https://github.com/qvest-digital/go-mxl/compare/v1.1.0-rc.13...v1.1.0-rc.14) (2026-11-09)


### Dependencies

* **libmxl:** build qvest-digital/mxl 121615e, upstream 05b06b1 + fixes ([#118](https://github.com/qvest-digital/go-mxl/issues/118)) ([f5d3330](https://github.com/qvest-digital/go-mxl/commit/f5d33304310040e6636c2fd24c6ddcf7af3bde3c))

## [1.1.0-rc.13](https://github.com/qvest-digital/go-mxl/compare/v1.1.0-rc.12...v1.1.0-rc.13) (2026-11-05)


### Dependencies

* **libmxl:** build qvest-digital/mxl f1033fa, upstream 6e654e2 + fixes ([0cfc7a0](https://github.com/qvest-digital/go-mxl/commit/0cfc7a066b8b2502c20b89cf56db59ba16c88d4a))

## [1.1.0-rc.12](https://github.com/qvest-digital/go-mxl/compare/v1.1.0-rc.11...v1.1.0-rc.12) (2026-11-05)


### Features

* **examples:** add -options to write-samples ([#114](https://github.com/qvest-digital/go-mxl/issues/114)) ([5dd5d1a](https://github.com/qvest-digital/go-mxl/commit/5dd5d1ae0472bcea07d8662bb885969248dd7c9a))


### Dependencies

* **libmxl:** build qvest-digital/mxl e28eed9, upstream 6e654e2 + fixes ([58009ac](https://github.com/qvest-digital/go-mxl/commit/58009ac30b8df11fad4d11215d713d9e22c9afc6))

## [1.1.0-rc.11](https://github.com/qvest-digital/go-mxl/compare/v1.1.0-rc.10...v1.1.0-rc.11) (2026-11-05)


### ⚠ BREAKING CHANGES

* **fabrics:** drop fork-only initiator API

### Dependencies

* **libmxl:** build qvest-digital/mxl b3c5fd4, upstream 6e654e2 + fixes ([4a0b9c0](https://github.com/qvest-digital/go-mxl/commit/4a0b9c07c7883412d162cc2c463b2a775faa49bb))


### Code Refactoring

* **fabrics:** drop fork-only initiator API ([4a0b9c0](https://github.com/qvest-digital/go-mxl/commit/4a0b9c07c7883412d162cc2c463b2a775faa49bb))

## [1.1.0-rc.10](https://github.com/qvest-digital/go-mxl/compare/v1.1.0-rc.9...v1.1.0-rc.10) (2026-10-31)


### Features

* **docker:** make the libfabric verbs ACK timeout configurable ([#108](https://github.com/qvest-digital/go-mxl/issues/108)) ([5729fb9](https://github.com/qvest-digital/go-mxl/commit/5729fb9e8d2dd987a263e5d021f404ba6f07ddb9))
* **fabrics:** add Initiator.TargetStats ([#107](https://github.com/qvest-digital/go-mxl/issues/107)) ([a504b22](https://github.com/qvest-digital/go-mxl/commit/a504b22dc1e82da00677c4a4588b37d5dc511579))

## [1.1.0-rc.9](https://github.com/qvest-digital/go-mxl/compare/v1.1.0-rc.8...v1.1.0-rc.9) (2026-10-28)


### Features

* **fabrics:** add Initiator.TargetState ([a6e7aa3](https://github.com/qvest-digital/go-mxl/commit/a6e7aa3a7e8e18f608813e9f41d96fd6ba791e43))


### Bug Fixes

* **mxl:** close a writer without resolving its removed flow's name ([#104](https://github.com/qvest-digital/go-mxl/issues/104)) ([f1b4422](https://github.com/qvest-digital/go-mxl/commit/f1b44227766c8a5def7b7db5080c59b8f108d20d))
* **mxl:** lock and stat the flow guard without Fd ([a6e7aa3](https://github.com/qvest-digital/go-mxl/commit/a6e7aa3a7e8e18f608813e9f41d96fd6ba791e43))


### Dependencies

* **libmxl:** report an initiator target's state ([a6e7aa3](https://github.com/qvest-digital/go-mxl/commit/a6e7aa3a7e8e18f608813e9f41d96fd6ba791e43))

## [1.1.0-rc.8](https://github.com/qvest-digital/go-mxl/compare/v1.1.0-rc.7...v1.1.0-rc.8) (2026-10-28)


### Dependencies

* **libmxl:** keep an RC target listening on its published address ([#102](https://github.com/qvest-digital/go-mxl/issues/102)) ([b3ef212](https://github.com/qvest-digital/go-mxl/commit/b3ef21286259369d0ea660080f4b054aa7f21b08))

## [1.1.0-rc.7](https://github.com/qvest-digital/go-mxl/compare/v1.1.0-rc.6...v1.1.0-rc.7) (2026-10-22)


### Features

* **mxl:** report event flows in FlowConfig ([dab3756](https://github.com/qvest-digital/go-mxl/commit/dab3756ecc1dc908ec84590f1d9bac6b8dd9fba5))


### Dependencies

* **libmxl:** build against upstream main 4c05242 ([dab3756](https://github.com/qvest-digital/go-mxl/commit/dab3756ecc1dc908ec84590f1d9bac6b8dd9fba5))


### Build System

* **docker:** add clang-scan-deps to the builder ([dab3756](https://github.com/qvest-digital/go-mxl/commit/dab3756ecc1dc908ec84590f1d9bac6b8dd9fba5))

## [1.1.0-rc.6](https://github.com/qvest-digital/go-mxl/compare/v1.1.0-rc.5...v1.1.0-rc.6) (2026-09-29)


### Dependencies

* **libmxl:** log retried fabrics calls at debug ([#95](https://github.com/qvest-digital/go-mxl/issues/95)) ([96e550f](https://github.com/qvest-digital/go-mxl/commit/96e550f01a393ce59920db6b0f0cb90ac67cabeb))

## [1.1.0-rc.5](https://github.com/qvest-digital/go-mxl/compare/v1.1.0-rc.4...v1.1.0-rc.5) (2026-09-29)


### Dependencies

* **libmxl:** build against upstream main with the EFA fixes ([#93](https://github.com/qvest-digital/go-mxl/issues/93)) ([600fb15](https://github.com/qvest-digital/go-mxl/commit/600fb15854d6230ecde64ed27e51cf0e892d45c6))

## [1.1.0-rc.4](https://github.com/qvest-digital/go-mxl/compare/v1.1.0-rc.3...v1.1.0-rc.4) (2026-09-06)


### Dependencies

* **libmxl:** size a connectionless initiator's completion queue ([#91](https://github.com/qvest-digital/go-mxl/issues/91)) ([5603c8e](https://github.com/qvest-digital/go-mxl/commit/5603c8e17809d076fd4494db24259997ecba9d22))

## [1.1.0-rc.3](https://github.com/qvest-digital/go-mxl/compare/v1.1.0-rc.2...v1.1.0-rc.3) (2026-09-05)


### Dependencies

* **libmxl:** build against the receive-window fix ([#88](https://github.com/qvest-digital/go-mxl/issues/88)) ([09120dc](https://github.com/qvest-digital/go-mxl/commit/09120dc0e4d450a1de96ead7893a322948869e16))

## [1.1.0-rc.2](https://github.com/qvest-digital/go-mxl/compare/v1.1.0-rc.1...v1.1.0-rc.2) (2026-09-03)


### Build System

* **docker:** bump libmxl, libfabric, rdma-core ([#86](https://github.com/qvest-digital/go-mxl/issues/86)) ([8a61954](https://github.com/qvest-digital/go-mxl/commit/8a61954977b7cdb73ff7746816a129989c32c217))

## [1.1.0-rc.1](https://github.com/qvest-digital/go-mxl/compare/v1.0.0-rc.15...v1.1.0-rc.1) (2026-08-13)


### Features

* build against libmxl 1.1.0-rc1 ([#84](https://github.com/qvest-digital/go-mxl/issues/84)) ([72cc7e2](https://github.com/qvest-digital/go-mxl/commit/72cc7e228c084b0d1291fbbc0c3f5a8e7c210d73))
* **fabrics:** surface MXL_ERR_INTERRUPTED as ErrInterrupted ([#82](https://github.com/qvest-digital/go-mxl/issues/82)) ([0ab8666](https://github.com/qvest-digital/go-mxl/commit/0ab8666a5c02212423c62ae02a283c5ab192225a))

## [1.0.0-rc.15](https://github.com/qvest-digital/go-mxl/compare/v1.0.0-rc.14...v1.0.0-rc.15) (2026-08-11)


### Features

* **mxl:** name the fabrics half of mxlStatus ([#79](https://github.com/qvest-digital/go-mxl/issues/79)) ([f6cefa7](https://github.com/qvest-digital/go-mxl/commit/f6cefa750be4b0d9c2de0131d973161c6c7c01c5))

## [1.0.0-rc.14](https://github.com/qvest-digital/go-mxl/compare/v1.0.0-rc.13...v1.0.0-rc.14) (2026-08-05)


### Features

* **fabrics:** expose the interface attr document ([#77](https://github.com/qvest-digital/go-mxl/issues/77)) ([71724de](https://github.com/qvest-digital/go-mxl/commit/71724dec4fdf6f1fa169adeaeef26ffe8d4ba214))


### Miscellaneous

* **deps:** update debian docker tag to trixie-20260713 ([#69](https://github.com/qvest-digital/go-mxl/issues/69)) ([7f411a6](https://github.com/qvest-digital/go-mxl/commit/7f411a690f8219482a85c3279a25e55161cd6174))
* **deps:** update docker/dockerfile docker tag to v1.26 ([#70](https://github.com/qvest-digital/go-mxl/issues/70)) ([4f105db](https://github.com/qvest-digital/go-mxl/commit/4f105db7ac1f80d2ed933364b318cb377ca662c4))

## [1.0.0-rc.13](https://github.com/qvest-digital/go-mxl/compare/v1.0.0-rc.12...v1.0.0-rc.13) (2026-08-04)


### Features

* **fabrics:** wrap interface enumeration ([#75](https://github.com/qvest-digital/go-mxl/issues/75)) ([f68b91a](https://github.com/qvest-digital/go-mxl/commit/f68b91ac952f5518374a96482bffbabda9099da7))

## [1.0.0-rc.12](https://github.com/qvest-digital/go-mxl/compare/v1.0.0-rc.11...v1.0.0-rc.12) (2026-08-04)


### Bug Fixes

* **fabrics:** default the transfer capability on setup ([#73](https://github.com/qvest-digital/go-mxl/issues/73)) ([d48cf69](https://github.com/qvest-digital/go-mxl/commit/d48cf6932626056be00eab50a001f98578c7d01d))

## [1.0.0-rc.11](https://github.com/qvest-digital/go-mxl/compare/v1.0.0-rc.10...v1.0.0-rc.11) (2026-08-04)


### Features

* **mxl:** add Writer.Detach ([#71](https://github.com/qvest-digital/go-mxl/issues/71)) ([50385a9](https://github.com/qvest-digital/go-mxl/commit/50385a9838ce4fc26235230802721eb57792f07e))

## [1.0.0-rc.10](https://github.com/qvest-digital/go-mxl/compare/v1.0.0-rc.9...v1.0.0-rc.10) (2026-07-03)


### Features

* **fabrics:** track libmxl-fabrics 1.1.0-beta-1 ([#62](https://github.com/qvest-digital/go-mxl/issues/62)) ([188d8c9](https://github.com/qvest-digital/go-mxl/commit/188d8c9e4834cd07045ef154195202ec551da726))


### Dependencies

* **actions:** update github actions to v7 ([#65](https://github.com/qvest-digital/go-mxl/issues/65)) ([1c282f7](https://github.com/qvest-digital/go-mxl/commit/1c282f729a1265a310670ee3e134b033be34fd86))


### Continuous Integration

* add ci-summary branch-protection gate ([#61](https://github.com/qvest-digital/go-mxl/issues/61)) ([9044401](https://github.com/qvest-digital/go-mxl/commit/9044401e99df3bdefcb6c721788fc04c2b289716))
* align release-please/renovate with mxl-k8s ([#60](https://github.com/qvest-digital/go-mxl/issues/60)) ([ae67c80](https://github.com/qvest-digital/go-mxl/commit/ae67c801591b050b51f6efce673a7b71682eec21))


### Miscellaneous

* **deps:** update debian docker tag to trixie-20260623 ([#63](https://github.com/qvest-digital/go-mxl/issues/63)) ([ad4c24f](https://github.com/qvest-digital/go-mxl/commit/ad4c24f310d81f73ce3157039ddef57fdb214b8f))
* **deps:** update docker/dockerfile docker tag to v1.25 ([#66](https://github.com/qvest-digital/go-mxl/issues/66)) ([47ee0e5](https://github.com/qvest-digital/go-mxl/commit/47ee0e5f74300f68566b34421a057834d967ce62))
* gitignore and untrack graphify-out ([#58](https://github.com/qvest-digital/go-mxl/issues/58)) ([3d3ec53](https://github.com/qvest-digital/go-mxl/commit/3d3ec53d0dfb65380e4b0c47950c4eee3c452405))

## [1.0.0-rc.9](https://github.com/qvest-digital/go-mxl/compare/v1.0.0-rc.8...v1.0.0-rc.9) (2026-06-01)


### Features

* **fabrics:** add sample read/transfer methods ([#54](https://github.com/qvest-digital/go-mxl/issues/54)) ([191c94e](https://github.com/qvest-digital/go-mxl/commit/191c94e81fe6040fb9567436406d4004a029477e))


### Bug Fixes

* **libmxl:** pin upstream dmf-mxl revision ([#52](https://github.com/qvest-digital/go-mxl/issues/52)) ([464bbb6](https://github.com/qvest-digital/go-mxl/commit/464bbb65b1df73a8d7a402311d96f0fceebd6b95))

## [1.0.0-rc.8](https://github.com/qvest-digital/go-mxl/compare/v1.0.0-rc.7...v1.0.0-rc.8) (2026-05-27)


### Bug Fixes

* **docker:** install libibverbs.d under prefix ([#49](https://github.com/qvest-digital/go-mxl/issues/49)) ([f7dacfc](https://github.com/qvest-digital/go-mxl/commit/f7dacfc645a8504e77773a64234d16b6e4e72a55))

## [1.0.0-rc.7](https://github.com/qvest-digital/go-mxl/compare/v1.0.0-rc.6...v1.0.0-rc.7) (2026-05-27)


### Bug Fixes

* **fabrics:** match mxl.StatusErrNotReady under ErrNotReady ([#46](https://github.com/qvest-digital/go-mxl/issues/46)) ([29f89e4](https://github.com/qvest-digital/go-mxl/commit/29f89e43d50999f39faba3e70adfb1294ca5ec85))


### Build System

* **docker:** build libfabric+rdma-core upstream ([#47](https://github.com/qvest-digital/go-mxl/issues/47)) ([ba94687](https://github.com/qvest-digital/go-mxl/commit/ba94687d5d58368f56d3458fb064be2f77085691))

## [1.0.0-rc.6](https://github.com/qvest-digital/go-mxl/compare/v1.0.0-rc.5...v1.0.0-rc.6) (2026-05-27)


### Build System

* **docker:** ship EFA-capable libfabric from aws-efa-installer ([#43](https://github.com/qvest-digital/go-mxl/issues/43)) ([e9828d0](https://github.com/qvest-digital/go-mxl/commit/e9828d0b42e678bf9da43ad3c9fc026e34711d94))


### Miscellaneous

* **config:** migrate config renovate.json ([#39](https://github.com/qvest-digital/go-mxl/issues/39)) ([c9211a8](https://github.com/qvest-digital/go-mxl/commit/c9211a89e1dff772201e2a6c1a12389b4e121389))
* **deps:** update debian docker tag to trixie-20260518 ([#40](https://github.com/qvest-digital/go-mxl/issues/40)) ([e367bee](https://github.com/qvest-digital/go-mxl/commit/e367bee6443ea5c7e43e456b2275e18254ae8ac2))
* ignore .omc/ except skills/ ([#42](https://github.com/qvest-digital/go-mxl/issues/42)) ([4efe9c4](https://github.com/qvest-digital/go-mxl/commit/4efe9c457c359070939f56215bdca2abb2d2aaef))

## [1.0.0-rc.5](https://github.com/qvest-digital/go-mxl/compare/v1.0.0-rc.4...v1.0.0-rc.5) (2026-05-17)


### Build System

* **libmxl:** bump pin to qvest-digital/mxl-dmf-demo@5703b41 ([#36](https://github.com/qvest-digital/go-mxl/issues/36)) ([b1e5011](https://github.com/qvest-digital/go-mxl/commit/b1e50114bc976a6f37c478f75e6fcf04f73f617d))

## [1.0.0-rc.4](https://github.com/qvest-digital/go-mxl/compare/v1.0.0-rc.3...v1.0.0-rc.4) (2026-05-17)


### Continuous Integration

* **deps:** update github actions ([#33](https://github.com/qvest-digital/go-mxl/issues/33)) ([3e32a3d](https://github.com/qvest-digital/go-mxl/commit/3e32a3def4d2b509f21e34f549f7ce1acf74d446))
* **devcontainer:** two configs reusing docker/Dockerfile ([#34](https://github.com/qvest-digital/go-mxl/issues/34)) ([5e6db97](https://github.com/qvest-digital/go-mxl/commit/5e6db970ab61266697dfbf3f1fabfeae2f91dd39))
* **docker:** always tag main's HEAD with :dev ([#29](https://github.com/qvest-digital/go-mxl/issues/29)) ([472d095](https://github.com/qvest-digital/go-mxl/commit/472d095f67452c62719bd702ea64c15cb60aa66e))
* matrix build of linux/amd64 + linux/arm64 docker images ([#32](https://github.com/qvest-digital/go-mxl/issues/32)) ([9bd7375](https://github.com/qvest-digital/go-mxl/commit/9bd73757407f50f7e874a2ab03fd928ddccd4a54))
* **release-please:** include build, ci, chore in release changelog ([#30](https://github.com/qvest-digital/go-mxl/issues/30)) ([3324b90](https://github.com/qvest-digital/go-mxl/commit/3324b90065df1f0c319c499762b1f5bac62f5f9f))


### Miscellaneous

* **deps:** update docker/dockerfile docker tag to v1.24 ([#24](https://github.com/qvest-digital/go-mxl/issues/24)) ([e8c7c95](https://github.com/qvest-digital/go-mxl/commit/e8c7c954f03c1158ad3f065c0e91e94c7bc03186))

## [1.0.0-rc.3](https://github.com/qvest-digital/go-mxl/compare/v1.0.0-rc.2...v1.0.0-rc.3) (2026-05-16)


### Continuous Integration

* detect release tags via git tag --points-at, drop workflow_dispatch ([#26](https://github.com/qvest-digital/go-mxl/issues/26)) ([6ac58da](https://github.com/qvest-digital/go-mxl/commit/6ac58da462008102f057af6a5cd8beb10c51dae0))

## [1.0.0-rc.2](https://github.com/qvest-digital/go-mxl/compare/v1.0.0-rc.1...v1.0.0-rc.2) (2026-05-16)


### Continuous Integration

* dispatch ci.yml on the tag release-please creates ([#25](https://github.com/qvest-digital/go-mxl/issues/25)) ([6603900](https://github.com/qvest-digital/go-mxl/commit/660390052b9f262491b70f1959035455c86b475e))

## [1.0.0-rc.1](https://github.com/qvest-digital/go-mxl/compare/v1.0.0-rc.0...v1.0.0-rc.1) (2026-05-16)


### Continuous Integration

* **docker:** publish prerelease tags as :pre and :&lt;version&gt; ([#22](https://github.com/qvest-digital/go-mxl/issues/22)) ([e1c7704](https://github.com/qvest-digital/go-mxl/commit/e1c7704b2f7c1a0aefeb405e208d9d1a32f22e75))


### Miscellaneous

* **deps:** update debian docker tag to trixie-20260505 ([#8](https://github.com/qvest-digital/go-mxl/issues/8)) ([e330e97](https://github.com/qvest-digital/go-mxl/commit/e330e970babfa8ec61e31145e22775233f9d9f4b))
* **deps:** update docker/dockerfile docker tag to v1.23 ([#12](https://github.com/qvest-digital/go-mxl/issues/12)) ([4002a05](https://github.com/qvest-digital/go-mxl/commit/4002a05fe3c3a58f86c21d268c13da682d127805))

## 1.0.0-rc.0 (2026-05-16)


### Features

* add cgo preamble, status type and package docs ([8222fb2](https://github.com/qvest-digital/go-mxl/commit/8222fb28928fd358fe1bc9798563c3593cb64719))
* add examples for the public API ([1dc6ec3](https://github.com/qvest-digital/go-mxl/commit/1dc6ec33c36a5bc57e8e8b21c9ab177316f53125))
* add Instance, time helpers, FlowInfo ([64fb1b1](https://github.com/qvest-digital/go-mxl/commit/64fb1b1fa5e43dd624f83214057814a6e74d9b9c))
* add Reader, Grain and SamplesReader ([ade830b](https://github.com/qvest-digital/go-mxl/commit/ade830baaa6e5c2cfd1f80eb2e739712612b72e7))
* add Writer and SyncGroup ([ae8f41c](https://github.com/qvest-digital/go-mxl/commit/ae8f41cb0eaec9daa260a554ef22462154810e3b))
* **docker:** builder + runtime base images ([#7](https://github.com/qvest-digital/go-mxl/issues/7)) ([8dab02b](https://github.com/qvest-digital/go-mxl/commit/8dab02b6d92646fd2d8349008693ec346cb3a873))
* **fabrics:** wrap libmxl-fabrics C API ([#6](https://github.com/qvest-digital/go-mxl/issues/6)) ([0291363](https://github.com/qvest-digital/go-mxl/commit/0291363bedc833e6863fc2f644a3570a9949b4f1))
* tests for mxl, fabrics, and a fabrics example pair ([#17](https://github.com/qvest-digital/go-mxl/issues/17)) ([432b5b1](https://github.com/qvest-digital/go-mxl/commit/432b5b1178317a650536d70ed11fb7810a87739d))


### Code Refactoring

* move package under mxl/ subdir ([0492b38](https://github.com/qvest-digital/go-mxl/commit/0492b38c495b297d1f8d18c6b4659ab426cb1082))
