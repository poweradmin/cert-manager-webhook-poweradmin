# Changelog

## [0.3.6](https://github.com/poweradmin/cert-manager-webhook-poweradmin/compare/v0.3.5...v0.3.6) (2026-12-25)


### Dependency Updates

* bump alpine from 3.24.4 to 3.25.1 in the base-images group across 1 directory ([#200](https://github.com/poweradmin/cert-manager-webhook-poweradmin/issues/200)) ([41c7d14](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/41c7d14e0348a0e3296275c01346652b82e77be0))
* bump cert-manager to v1.22.0 and k8s.io modules to v0.37.4 ([#207](https://github.com/poweradmin/cert-manager-webhook-poweradmin/issues/207)) ([cd2c18f](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/cd2c18fd698dd238593bcd7584b1987d7d97940c))


### Documentation

* limit Secret access to the API key in the install example ([#205](https://github.com/poweradmin/cert-manager-webhook-poweradmin/issues/205)) ([796860e](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/796860e47cf229bf1d64ce48c70002f4c000dcee))

## [0.3.5](https://github.com/poweradmin/cert-manager-webhook-poweradmin/compare/v0.3.4...v0.3.5) (2026-12-24)


### Bug Fixes

* **deps:** update Go and x/net for security fixes ([#202](https://github.com/poweradmin/cert-manager-webhook-poweradmin/issues/202)) ([108ce13](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/108ce1314cd7612a7cd75743bcb9e74977c1a01a))

## [0.3.4](https://github.com/poweradmin/cert-manager-webhook-poweradmin/compare/v0.3.3...v0.3.4) (2026-12-06)


### Bug Fixes

* **helm:** use ECDSA P-256 keys for the webhook CA and serving certificates ([2fed402](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/2fed402c46c0ca3bc181df0f58369dafd3b6d412))


### Documentation

* note the certificate re-issue when upgrading to 0.3.4 ([4f5c5b1](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/4f5c5b1a7797c8f6cfcb53cd8f1e3300d218478a))

## [0.3.3](https://github.com/poweradmin/cert-manager-webhook-poweradmin/compare/v0.3.2...v0.3.3) (2026-11-30)


### Dependency Updates

* bump distroless/static-debian13 from `aafe993` to `8ce6dd8` in the base-images group ([#194](https://github.com/poweradmin/cert-manager-webhook-poweradmin/issues/194)) ([36f8aa8](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/36f8aa8f6e8885d8e0f11af507e2f544b389d39e))
* bump k8s.io modules to v0.37.3 ([#195](https://github.com/poweradmin/cert-manager-webhook-poweradmin/issues/195)) ([dd61539](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/dd615393c3a54e6593ad95f8f539116b6b4b12b5))

## [0.3.2](https://github.com/poweradmin/cert-manager-webhook-poweradmin/compare/v0.3.1...v0.3.2) (2026-11-19)


### Bug Fixes

* **client:** fail clearly on oversized responses and empty record IDs ([203755b](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/203755bea3206274d30407f72c18efb6970f83e2))
* **solver:** validate secret ref and replace disabled duplicate ([4d43609](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/4d436091ac4e7c74b50e554544b8c33333e2ff86))


### Dependency Updates

* refresh golang 1.27.4-alpine digest ([#189](https://github.com/poweradmin/cert-manager-webhook-poweradmin/issues/189)) ([65368f9](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/65368f97f6d8bb4236008ddb936164dd1078b969))


### Documentation

* **chart:** sync values table and add helm render cases ([fe526be](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/fe526be9538954d830aa6bcd446ff6408f8c3aec))

## [0.3.1](https://github.com/poweradmin/cert-manager-webhook-poweradmin/compare/v0.3.0...v0.3.1) (2026-11-15)


### Bug Fixes

* **deps:** bump go to 1.27.4 for GO-2026-6859 ([#186](https://github.com/poweradmin/cert-manager-webhook-poweradmin/issues/186)) ([d54b0be](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/d54b0be044268d07fb18b8150fcb065fa979fcf1))


### Dependency Updates

* bump go.opentelemetry.io/otel/sdk from 1.45.0 to 1.47.0 ([#182](https://github.com/poweradmin/cert-manager-webhook-poweradmin/issues/182)) ([aa81946](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/aa819462234f3d15ba209a6b8b33beab14e08d10))
* bump the base-images group across 1 directory with 3 updates ([#185](https://github.com/poweradmin/cert-manager-webhook-poweradmin/issues/185)) ([f893c33](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/f893c33859fbfd1c3491f1a4825cd6ae2377e383))

## [0.3.0](https://github.com/poweradmin/cert-manager-webhook-poweradmin/compare/v0.2.20...v0.3.0) (2026-10-31)


### ⚠ BREAKING CHANGES

* drop PowerAdmin API v1 support ([#174](https://github.com/poweradmin/cert-manager-webhook-poweradmin/issues/174))

### Features

* drop PowerAdmin API v1 support ([#174](https://github.com/poweradmin/cert-manager-webhook-poweradmin/issues/174)) ([8a70804](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/8a70804197a53bf811f15b92b63efab77d6f36e9))

## [0.2.20](https://github.com/poweradmin/cert-manager-webhook-poweradmin/compare/v0.2.19...v0.2.20) (2026-10-31)


### Dependency Updates

* bump golang.org/x/net to v0.62.0 for CVE-2026-78661 and CVE-2026-97045 ([#175](https://github.com/poweradmin/cert-manager-webhook-poweradmin/issues/175)) ([0cbd043](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/0cbd043fa4a229696297c7d7342f65a035a9b101))

## [0.2.19](https://github.com/poweradmin/cert-manager-webhook-poweradmin/compare/v0.2.18...v0.2.19) (2026-10-31)


### Bug Fixes

* move container base to distroless static-debian13 for tzdata and ca-certificates fixes ([#170](https://github.com/poweradmin/cert-manager-webhook-poweradmin/issues/170)) ([e613004](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/e61300458efd2b914bf29a02df0415e092671835))


### Dependency Updates

* update Go to 1.27.3, cert-manager to v1.21.3 and k8s.io to v0.37.2 ([#172](https://github.com/poweradmin/cert-manager-webhook-poweradmin/issues/172)) ([e429fce](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/e429fce3fc733c645ae20f3265e6b36d9af5aeee))

## [0.2.18](https://github.com/poweradmin/cert-manager-webhook-poweradmin/compare/v0.2.17...v0.2.18) (2026-10-24)


### Dependency Updates

* update Go to 1.26.10 for GO-2026-6809 ([#166](https://github.com/poweradmin/cert-manager-webhook-poweradmin/issues/166)) ([eb931f5](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/eb931f556fa27595545a1067b017ac2d63d6680f))

## [0.2.17](https://github.com/poweradmin/cert-manager-webhook-poweradmin/compare/v0.2.16...v0.2.17) (2026-10-20)


### Features

* deprecate apiVersion v1 and report a clear error on 410 from Poweradmin 4.5.0 ([#162](https://github.com/poweradmin/cert-manager-webhook-poweradmin/issues/162)) ([3890c21](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/3890c2101265aaef294378d8fed148aae1c296cb))


### Dependency Updates

* update Go to 1.26.9 and golang.org/x/net to v0.60.0 ([#163](https://github.com/poweradmin/cert-manager-webhook-poweradmin/issues/163)) ([5cbf0a9](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/5cbf0a9163d7f9f3ee37e317eb68356bcb1aec34))

## [0.2.16](https://github.com/poweradmin/cert-manager-webhook-poweradmin/compare/v0.2.15...v0.2.16) (2026-10-06)


### Dependency Updates

* bump the kubernetes group with 4 updates ([#154](https://github.com/poweradmin/cert-manager-webhook-poweradmin/issues/154)) ([ce58b87](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/ce58b87f8a4566b3fd2c87048018b3b36fa91077))

## [0.2.15](https://github.com/poweradmin/cert-manager-webhook-poweradmin/compare/v0.2.14...v0.2.15) (2026-09-29)


### Dependency Updates

* bump the base-images group with 2 updates ([#152](https://github.com/poweradmin/cert-manager-webhook-poweradmin/issues/152)) ([7171887](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/7171887abfb9c354cb6057a8ae48cd34bc21394a))

## [0.2.14](https://github.com/poweradmin/cert-manager-webhook-poweradmin/compare/v0.2.13...v0.2.14) (2026-09-18)


### Dependency Updates

* bump the base-images group with 2 updates ([#147](https://github.com/poweradmin/cert-manager-webhook-poweradmin/issues/147)) ([965a4bd](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/965a4bd3fc84d03645e716352163756a38dd1bd6))

## [0.2.13](https://github.com/poweradmin/cert-manager-webhook-poweradmin/compare/v0.2.12...v0.2.13) (2026-09-18)


### Dependency Updates

* bump go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracegrpc ([#145](https://github.com/poweradmin/cert-manager-webhook-poweradmin/issues/145)) ([48e5f74](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/48e5f7421cdd2bae8bd71af192bd195f4e11c91f))

## [0.2.12](https://github.com/poweradmin/cert-manager-webhook-poweradmin/compare/v0.2.11...v0.2.12) (2026-09-16)


### Dependency Updates

* bump github.com/cert-manager/cert-manager from 1.21.1 to 1.21.2 ([b5188e2](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/b5188e2cd662b27bd043e760bddbf5cee1fe1561))
* bump go.etcd.io/etcd/client/pkg/v3 from 3.7.0 to 3.7.1 for GO-2026-6107 ([c414c77](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/c414c77f5d714998a506b144fe711ec8b62b83ed))

## [0.2.11](https://github.com/poweradmin/cert-manager-webhook-poweradmin/compare/v0.2.10...v0.2.11) (2026-09-11)


### Bug Fixes

* bump golang.org/x/crypto to v0.56.0 for CVE-2026-56855 and CVE-2026-78662 ([#139](https://github.com/poweradmin/cert-manager-webhook-poweradmin/issues/139)) ([e3ffc77](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/e3ffc773ad5a0cb47e5b98e0d3ef065dbfd5860f))

## [0.2.10](https://github.com/poweradmin/cert-manager-webhook-poweradmin/compare/v0.2.9...v0.2.10) (2026-09-11)


### Dependency Updates

* bump google.golang.org/grpc from 1.83.1 to 1.83.2 ([#137](https://github.com/poweradmin/cert-manager-webhook-poweradmin/issues/137)) ([5d29096](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/5d29096c0a0a66eac86b3ef56cef6175c9e0aeb9))

## [0.2.9](https://github.com/poweradmin/cert-manager-webhook-poweradmin/compare/v0.2.8...v0.2.9) (2026-09-05)


### Dependency Updates

* bump golang in the base-images group ([#135](https://github.com/poweradmin/cert-manager-webhook-poweradmin/issues/135)) ([58f7e0c](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/58f7e0ccc202cfdff626c73a7302e731bc7eafc4))
* bump the kubernetes group with 3 updates ([#133](https://github.com/poweradmin/cert-manager-webhook-poweradmin/issues/133)) ([7c027c4](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/7c027c4bf65fcdb966fea72e50ebbb511aff4422))

## [0.2.8](https://github.com/poweradmin/cert-manager-webhook-poweradmin/compare/v0.2.7...v0.2.8) (2026-09-02)


### Dependency Updates

* bump google.golang.org/grpc from 1.82.1 to 1.83.1 ([#131](https://github.com/poweradmin/cert-manager-webhook-poweradmin/issues/131)) ([2ed9682](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/2ed9682b47804fdb9c1aec17c8b742b498742b3f))

## [0.2.7](https://github.com/poweradmin/cert-manager-webhook-poweradmin/compare/v0.2.6...v0.2.7) (2026-08-24)


### Dependency Updates

* bump golang in the base-images group ([#126](https://github.com/poweradmin/cert-manager-webhook-poweradmin/issues/126)) ([2fbc071](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/2fbc07182f433ddf21592e00dfb8c629a34e6f76))
* bump the kubernetes group with 4 updates ([#127](https://github.com/poweradmin/cert-manager-webhook-poweradmin/issues/127)) ([480020c](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/480020cf79c7d212ddbe4d8b513e60f00819ca8a))

## [0.2.6](https://github.com/poweradmin/cert-manager-webhook-poweradmin/compare/v0.2.5...v0.2.6) (2026-08-15)


### Bug Fixes

* bump golang.org/x/mod to v0.40.0 for sumdb verification vulnerabilities ([#121](https://github.com/poweradmin/cert-manager-webhook-poweradmin/issues/121)) ([a3709e5](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/a3709e5ec86265adc20563971ade98a87b914c63))

## [0.2.5](https://github.com/poweradmin/cert-manager-webhook-poweradmin/compare/v0.2.4...v0.2.5) (2026-08-14)


### Bug Fixes

* update Go to 1.26.6 for six standard library vulnerabilities ([#118](https://github.com/poweradmin/cert-manager-webhook-poweradmin/issues/118)) ([0a9711d](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/0a9711d9c270ebeb4a807bc16a729343b5857466))

## [0.2.4](https://github.com/poweradmin/cert-manager-webhook-poweradmin/compare/v0.2.3...v0.2.4) (2026-08-03)


### Dependency Updates

* bump github.com/cert-manager/cert-manager from 1.21.0 to 1.21.1 ([#110](https://github.com/poweradmin/cert-manager-webhook-poweradmin/issues/110)) ([4d7b8d7](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/4d7b8d7c4452bceda7695be89cbb682f8b8e1707))
* bump k8s.io/apiextensions-apiserver from 0.36.2 to 0.36.3 ([#106](https://github.com/poweradmin/cert-manager-webhook-poweradmin/issues/106)) ([bdf726e](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/bdf726e3b700c97d94510082df4fd98f293a200f))

## [0.2.3](https://github.com/poweradmin/cert-manager-webhook-poweradmin/compare/v0.2.2...v0.2.3) (2026-07-25)


### Dependency Updates

* bump actions/checkout from 7.0.0 to 7.0.1 ([#102](https://github.com/poweradmin/cert-manager-webhook-poweradmin/issues/102)) ([3d9e607](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/3d9e60713c3ddf1e1c4343e7283c54125ffe90f2))
* bump actions/setup-go from 6.5.0 to 7.0.0 ([#103](https://github.com/poweradmin/cert-manager-webhook-poweradmin/issues/103)) ([9fb68af](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/9fb68af911c5f981f36f348291544e70428e07dc))
* bump docker/login-action from 4.2.0 to 4.4.0 ([#93](https://github.com/poweradmin/cert-manager-webhook-poweradmin/issues/93)) ([eb5a08a](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/eb5a08a3a8cd0e74994fb906fd6de181b63e52c3))
* bump docker/setup-buildx-action from 4.1.0 to 4.2.0 ([#87](https://github.com/poweradmin/cert-manager-webhook-poweradmin/issues/87)) ([025fbcd](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/025fbcda46ae1f594c3fde6877f2ad8ba8a495f3))
* bump docker/setup-qemu-action from 4.1.0 to 4.2.0 ([#85](https://github.com/poweradmin/cert-manager-webhook-poweradmin/issues/85)) ([ebd12c2](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/ebd12c27f723f91d6c70c3423c5a64975350e443))
* bump github.com/cert-manager/cert-manager from 1.20.3 to 1.21.0 ([#91](https://github.com/poweradmin/cert-manager-webhook-poweradmin/issues/91)) ([b981460](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/b98146081a8fd09054d736bb4024dabbf2afc97f))
* bump github.com/google/cel-go from 0.28.1 to 0.29.2 ([25a926c](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/25a926c341af6051f7d2ee7316f445af7564954f))
* bump github/codeql-action init/autobuild/analyze to v4.36.3 ([#89](https://github.com/poweradmin/cert-manager-webhook-poweradmin/issues/89)) ([4511f11](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/4511f117f38c40d38419d87b3f566f41779e4221))
* bump github/codeql-action to v4.37.0 ([#97](https://github.com/poweradmin/cert-manager-webhook-poweradmin/issues/97)) ([93103a0](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/93103a02a56a931f0465771a6df9646654aa64a2))
* bump github/codeql-action/upload-sarif from 4.36.2 to 4.36.3 ([#86](https://github.com/poweradmin/cert-manager-webhook-poweradmin/issues/86)) ([ce8b371](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/ce8b37137701339621d489db18d6267e9432a32e))
* bump golang from 1.26.4-alpine to 1.26.5-alpine ([#90](https://github.com/poweradmin/cert-manager-webhook-poweradmin/issues/90)) ([477bb28](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/477bb28a2aa141cf8f8d2e06161ec2706195b5ff))
* bump google.golang.org/grpc from 1.81.1 to 1.82.1 ([#99](https://github.com/poweradmin/cert-manager-webhook-poweradmin/issues/99)) ([7e227c0](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/7e227c06838c1e1cace0b69cd39b88204fa038c5))
* bump the codeql-action group with 4 updates ([#101](https://github.com/poweradmin/cert-manager-webhook-poweradmin/issues/101)) ([eca7d06](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/eca7d06b1843fcbf0655a22b33a985f30e81d110))


### Documentation

* extend compatibility table to Poweradmin 4.4.x ([a9da5b8](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/a9da5b8a96a00c60dede1c7411853c9340757aa1))

## [0.2.2](https://github.com/poweradmin/cert-manager-webhook-poweradmin/compare/v0.2.1...v0.2.2) (2026-07-10)


### Documentation

* add 0.2.0 compatibility row with PowerDNS API backend support ([fa74d58](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/fa74d585d13005bf013b570ca1ea210e9f3c436b))

## [0.2.1](https://github.com/poweradmin/cert-manager-webhook-poweradmin/compare/v0.2.0...v0.2.1) (2026-07-10)


### Bug Fixes

* bump Go to 1.26.5 and x/crypto to v0.54.0 for GO-2026-5856 and GO-2026-5932 ([87b65b3](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/87b65b3c90a8a3e99d2b3077c7ad37dac0e57e14))
* **client:** cap API response reads at 1MiB and truncate bodies embedded in errors ([78516f0](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/78516f0e4d7ce176712bac399c39f9bc735c2f1b))
* **client:** reject v2 create responses that lack a record object ([cea7aab](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/cea7aab408f354159d107e484d8da019d0d67047))
* **client:** stop following HTTP redirects that rewrite create/delete into no-op GETs ([8cf0335](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/8cf033505d2477111d5d4659c9cca6723cbf65d3))
* **helm:** set APIService port to the configured service port ([8e3ff4f](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/8e3ff4f08c622dd72524b54e15853e50b3a3a12e))

## [0.2.0](https://github.com/poweradmin/cert-manager-webhook-poweradmin/compare/v0.1.12...v0.2.0) (2026-07-07)


### ⚠ BREAKING CHANGES

* **helm:** scope secret-reading RBAC to cert-manager namespace by default

### Bug Fixes

* **client:** preserve default transport settings in insecure mode ([4af6882](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/4af6882cf8144100a3599aa0a0c5fa40a3de3efb))
* **client:** support string record IDs from PowerDNS API backend ([a22b045](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/a22b0450fac680ffaa87cbec65dc99dba92f40ec))
* **client:** trim only one surrounding quote pair from TXT content ([5c7d08e](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/5c7d08ebf8315c67262bbd11396334bb4dd9a3ee))
* **helm:** default image tag to release tag instead of latest ([5394360](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/539436047a00ae6b6653de0dbc05daa991633180))
* **helm:** scope secret-reading RBAC to cert-manager namespace by default ([bad2919](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/bad2919c6791df1da7e98fe89aa37eda354b6701))
* **scripts:** handle wrapped v2 records response in integration test ([d949476](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/d949476c3741f9c1d642c9d272badfc314ec9b13))
* **solver:** ignore disabled records in Present idempotency check ([7bc0590](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/7bc0590c9a69fd447230abc8cbd30b481a1d73fd))
* **solver:** match zone and record names case-insensitively ([8e31f50](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/8e31f505dc25edfc116d57d463462194aaf6c00c))
* **solver:** require exact ResolvedZone match, include full FQDN in fallback walk ([5f0681f](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/5f0681fe69e825c433bc61dbf26249c0c90f8b97))
* **solver:** treat missing zone as success in CleanUp ([13c592c](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/13c592c2fc0a653dc8538e6fe0040471dd839ece))


### Refactoring

* **solver:** inject API client factory and test Present/CleanUp end-to-end ([e0cae04](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/e0cae041662a6bb8229695d54ea99421b0f8bca8))

## [0.1.12](https://github.com/poweradmin/cert-manager-webhook-poweradmin/compare/v0.1.11...v0.1.12) (2026-06-04)


### Bug Fixes

* bump go directive to 1.26.4 to resolve stdlib vulnerabilities ([#58](https://github.com/poweradmin/cert-manager-webhook-poweradmin/issues/58)) ([413bf29](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/413bf29c7bce24fcd2a267dc8f9c59a53e8f32f2))
* pin alpine base image by digest to satisfy Scorecard pinned-dependencies ([#60](https://github.com/poweradmin/cert-manager-webhook-poweradmin/issues/60)) ([af626c2](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/af626c2013e5f3ea90222f13c31c3a0c4c67b0fd))

## [0.1.11](https://github.com/poweradmin/cert-manager-webhook-poweradmin/compare/v0.1.10...v0.1.11) (2026-05-30)


### Bug Fixes

* idempotent record delete on 404 and surface API error messages ([#52](https://github.com/poweradmin/cert-manager-webhook-poweradmin/issues/52)) ([077bd09](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/077bd0983fadf989ae31f254938bca80e04074af))

## [0.1.10](https://github.com/poweradmin/cert-manager-webhook-poweradmin/compare/v0.1.9...v0.1.10) (2026-05-20)


### Bug Fixes

* **helm:** scope domain-solver ClusterRole to poweradmin resource ([0264d32](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/0264d3284156f4194d7cb28e790feab52f9168c5))

## [0.1.9](https://github.com/poweradmin/cert-manager-webhook-poweradmin/compare/v0.1.8...v0.1.9) (2026-04-28)


### Bug Fixes

* drop deprecated cosign --output-certificate from signs config ([#33](https://github.com/poweradmin/cert-manager-webhook-poweradmin/issues/33)) ([b450367](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/b45036757669c8ac807ab3975b2467353318e532))

## [0.1.8](https://github.com/poweradmin/cert-manager-webhook-poweradmin/compare/v0.1.7...v0.1.8) (2026-04-16)


### Bug Fixes

* bump Go to 1.26.2 to resolve stdlib CVEs ([0a67306](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/0a6730638e3dd996a7721d2a0915f1001190b1b3))
* bump Go to 1.26.2 to resolve stdlib CVEs ([b7de191](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/b7de191f2f52884b07a9ad474a5cc2c1e396f89a))

## [0.1.7](https://github.com/poweradmin/cert-manager-webhook-poweradmin/compare/v0.1.6...v0.1.7) (2026-03-25)


### Bug Fixes

* extract TXT string constant to satisfy goconst linter ([4c8caf2](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/4c8caf2f21f8f39db16b6e26c2c401edbc2dc94e))


### Documentation

* fix version numbers in compatibility table ([32b0147](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/32b0147d8802b4cff91ea5ada6c9b97b25566a40))

## [0.1.6](https://github.com/poweradmin/cert-manager-webhook-poweradmin/compare/v0.1.5...v0.1.6) (2026-03-25)


### Bug Fixes

* handle wrapped v2 records response for PowerAdmin 4.3.0+ compatibility ([87f8d34](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/87f8d343baf924e4f8c071269205b14b2ffa420c))
* upgrade grpc-go to v1.79.3 (CVE-2026-33186 authorization bypass) ([abe2fbe](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/abe2fbe45c4ec7e213b2c0edbb52ff66c6e8b026))


### Documentation

* add PowerAdmin version compatibility table ([3645c84](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/3645c84545a0be29d01238917e8ff4aff33f858b))

## [0.1.5](https://github.com/poweradmin/cert-manager-webhook-poweradmin/compare/v0.1.4...v0.1.5) (2026-03-13)


### Bug Fixes

* revert cosign-installer to v3 (no v4 major tag exists) ([99f180e](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/99f180e1da0db7675debc9af9fce700c808c89c5))
* specify dockerfile in goreleaser dockers_v2 config ([c2969cc](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/c2969cc1b1b709d60a196c7e46d67e94d2a8ad4d))


### Documentation

* add helm chart README for Artifact Hub ([6d032af](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/6d032aff80c76385f9aae3d4e93d5620ff06b7d1))

## [0.1.4](https://github.com/poweradmin/cert-manager-webhook-poweradmin/compare/v0.1.3...v0.1.4) (2026-03-13)


### Bug Fixes

* correct Artifact Hub badge link ([c9b32d7](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/c9b32d7f9f8c10859dceea76739e39cb2191b5f0))
* correct Go Report Card badge URL ([f88103a](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/f88103a1cadcf2a2f99cf7a08f1c6343c9d5ad87))


### Refactoring

* rename helm chart from poweradmin-webhook to cert-manager-webhook-poweradmin ([6ea2cb9](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/6ea2cb9e141387d85e65c1f2b679a516eb76fdf7))


### Documentation

* add links to container registry pages ([7329901](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/7329901eb9d970b189c6c6766d741433e8580a86))
* add OCI helm install, uninstall section, license and Artifact Hub badges ([4c52987](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/4c52987bedb7e8eb7f623b6d22735b17a67b5af0))

## [0.1.3](https://github.com/poweradmin/cert-manager-webhook-poweradmin/compare/v0.1.2...v0.1.3) (2026-03-12)


### Bug Fixes

* **ci:** skip cosign signing during goreleaser snapshot in security workflow ([32943bd](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/32943bd9107d32201e2c9082be70a941f3c95a1d))

## [0.1.2](https://github.com/poweradmin/cert-manager-webhook-poweradmin/compare/v0.1.1...v0.1.2) (2026-03-11)


### Bug Fixes

* **ci:** install cosign before goreleaser snapshot in security workflow ([c2cb54a](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/c2cb54ac2f851215035d75a19f8041628abbf6d1))
* **ci:** install syft before goreleaser snapshot in security workflow ([560ce0e](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/560ce0eff0856270df478664b7a51edba132ddeb))

## [0.1.1](https://github.com/poweradmin/cert-manager-webhook-poweradmin/compare/v0.1.0...v0.1.1) (2026-03-11)


### Features

* add build-local target and include webhook binary in clean ([b37b478](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/b37b478bc5a2592ae691839134ace7981943f9c9))
* add GoReleaser config for multi-platform Docker image publishing ([3dbd23d](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/3dbd23d6c7fc7f2f860700598f1a24000cca6686))
* add integration test script for local PowerAdmin testing ([8a67520](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/8a67520ae01b38892ab315a9902d31d95f4002f7))
* add security context and configurable health probes to Helm chart ([f170321](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/f170321b67c9cb2c221999fe8e12cd357d5b1b2c))
* implement cert-manager DNS01 webhook for PowerAdmin ([0f10cc9](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/0f10cc9d7142052c748563310a6be87289acea88))


### Bug Fixes

* add --secure-port=443 to match exposed container port ([e908c5f](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/e908c5fd3c3456fe40b0b66e652a6881a2ffc167))
* add FlexBool for disabled field and normalize TXT content for quoting compatibility ([5e45e4f](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/5e45e4fc4033aff7a45d37d286ac161857a6ee3f))
* **ci:** add Docker login for cosign chart signing ([936ee14](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/936ee14e55df44bef64d490595b95f8e85a16e1e))
* **ci:** skip SARIF uploads on forked pull requests ([ad613b9](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/ad613b98d8873b764443572c30984eefbb2d80dc))
* **ci:** use correct trivy-action tag 0.35.0 without v prefix ([c7590ed](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/c7590edb62a2dec2272e91219f57d8effd6774db))
* correct typo in pki.yaml comment ([f647888](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/f647888e5e637403a3e897adaa5f2f63083ffa7a))
* guard conformance tests with integration build tag ([cf0749b](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/cf0749b7e991a306b2cdb031969a8abdb1c00b34))
* handle wrapped API response format for PowerAdmin v1 and v2 ([6b9117f](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/6b9117f001f1b2d344afec249c85a62dee4c80c8))
* merge golangci-lint config into existing .golangci.yaml and remove duplicate ([a230eb6](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/a230eb61b679ce3c88b7a271dc97ebcff0d777cf))
* normalize TXT content in integration test lookups for quote-insensitive matching ([86c2a1d](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/86c2a1d385912fee0104021733f518e423961a12))
* preserve record_id when decoding v1 create responses ([0102afc](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/0102afcacf9d0a8fd82611fd99f8f2c4fedbd0c0))
* remove hard-coded UID/GID from pod security context for OpenShift compatibility ([2fefa75](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/2fefa75626eefa86d7aa5298ad1609614d8e1c12))
* remove undefined main.Version linker flag from GoReleaser config ([c5bec3f](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/c5bec3f104026662ab1835c9a72da39a7823d7f0))
* resolve errcheck lint violations and normalize serverURL trailing slashes ([30a455f](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/30a455fd67324416999d27441210128bfac64d33))
* resolve golangci-lint issues in test files ([66ac39f](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/66ac39f1a97c27315ffb5723269a61e691a0d25d))
* surface API errors during zone discovery instead of swallowing them ([d8b3266](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/d8b3266346d11a7f94e6a5347fbcdedeece510ba))
* update Dockerfile Go version to 1.26 to match go.mod ([aa31e36](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/aa31e36f34ddcb4b06735363983c3e1a6800d5b4))
* update integration test for wrapped API responses and v1 TXT quoting ([0485827](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/0485827204ac81e4fa6b2063972f4df42128e690))
* upgrade golangci-lint to v2.11.3 for Go 1.26 compatibility ([c575b81](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/c575b814d3a794e80b67d3a68abe15f888f5d559))
* use Helm 3 syntax for template command ([8884855](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/8884855078df73b6fd74647181f5cc66208ddbd7))
* use non-privileged port 10250 for non-root container compatibility ([dfedd5c](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/dfedd5c2684774fa4c697c44fa8db350fe4c265b))


### Refactoring

* extract shared challenge setup into resolveChallenge helper ([2800a50](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/2800a505672dd159f7964a3efc2cf65a5d141d94))
* replace python3 with jq in integration test script ([d0dceed](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/d0dceed56df2143a1d00a71e7c3035b78231981c))
* unify v1/v2 API clients into single path-prefix-based implementation ([cb1fa97](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/cb1fa97a88f00a0804aa390725469c2b293232c1))


### Documentation

* add CI, Go Report Card, and release badges to README ([2570960](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/2570960839111e5d0b3d7a811edec8a37322ad8e))
* add container image registry info to README ([227aa0d](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/227aa0d8bb5e5f955dda5f8c6246dc6e24f748ef))
* add Menzel IT GmbH as sponsor ([b7c1959](https://github.com/poweradmin/cert-manager-webhook-poweradmin/commit/b7c1959b8f0ed73921d856a5d0d232e7d08c434e))
