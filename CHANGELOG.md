## [0.5.2](https://github.com/KRoperUK/mozillion-hass/compare/dev-v0.5.1...dev-v0.5.2) (2026-07-09)


### Bug Fixes

* **coordinator:** transparently re-authenticate on expired sessions ([a3eafa2](https://github.com/KRoperUK/mozillion-hass/commit/a3eafa25900f4f5f93a5cfa9bd8b022e419f3798))

## [1.1.0](https://github.com/KRoperUK/mozillion-hass/compare/v1.0.1...v1.1.0) (2026-12-08)


### Features

* **config-flow:** ask for the TOTP secret on its own step ([34558e1](https://github.com/KRoperUK/mozillion-hass/commit/34558e11c1a0928e9335c5492fbee5acf69f0226))
* **config-flow:** ask for the TOTP secret on its own step ([736e9cc](https://github.com/KRoperUK/mozillion-hass/commit/736e9cc2e9b4f60c2e1f494506ae1ce186595813))
* **config-flow:** choose sign-in method and ask for 2FA only when required ([d179308](https://github.com/KRoperUK/mozillion-hass/commit/d1793087f96b394f20eac599b99ded34a920f799))
* **config-flow:** choose sign-in method and ask for 2FA only when required ([3686beb](https://github.com/KRoperUK/mozillion-hass/commit/3686beba34e24fb3a9504ff7adc0fd2bb408d1f0))
* **config-flow:** suggest a FlareSolverr address when Cloudflare blocks ([e6bf1cd](https://github.com/KRoperUK/mozillion-hass/commit/e6bf1cde049e910c6e2b6769cc4a33cbb4e02291))
* **config-flow:** suggest a FlareSolverr address when Cloudflare blocks ([3c62ff3](https://github.com/KRoperUK/mozillion-hass/commit/3c62ff3e194eb49e8824ca44b4b8119bdf13ed8a))
* detect Cloudflare challenges and clear them with FlareSolverr ([04efa16](https://github.com/KRoperUK/mozillion-hass/commit/04efa165dc2d8f61753393142725238a861fd28b))
* detect Cloudflare challenges and clear them with FlareSolverr ([3c9a247](https://github.com/KRoperUK/mozillion-hass/commit/3c9a24700cf838196b7f6f95ef8cb7a15cbb22b3))
* **diagnostics:** report auth method and solver use, redact the solver address ([4f77479](https://github.com/KRoperUK/mozillion-hass/commit/4f7747989d4b2d66020bc4e0f46cdac1a9ec19a3))
* **diagnostics:** report auth method and solver use, redact the solver address ([351b7ee](https://github.com/KRoperUK/mozillion-hass/commit/351b7ee12c218ea05ceebf50395208f1b7488276))
* log in only when the session is rejected, and surface the cookie fallback ([d27b868](https://github.com/KRoperUK/mozillion-hass/commit/d27b868d73326b8606fa571d6354f897c0f72ab3))
* log in only when the session is rejected, and surface the cookie fallback ([85f8f79](https://github.com/KRoperUK/mozillion-hass/commit/85f8f79f909afc9c5a47c9a6cce8e9a70e110f39))
* **options:** change the 2FA secret and FlareSolverr address without reconfiguring ([6ee38ed](https://github.com/KRoperUK/mozillion-hass/commit/6ee38ed191332ae3d512dd29dc82988cebcce919))
* **options:** change the 2FA secret and FlareSolverr address without reconfiguring ([2b0b1ef](https://github.com/KRoperUK/mozillion-hass/commit/2b0b1ef2ccbb1c24069af36c96ed1accfb99148a))
* raise a fixable repair when Cloudflare blocks polling ([1e83cad](https://github.com/KRoperUK/mozillion-hass/commit/1e83cad41a4fd0718ad13b26f3074aa847db8633))
* renew the Cloudflare clearance before it expires ([91d7af8](https://github.com/KRoperUK/mozillion-hass/commit/91d7af81b4d7acbcfb625b47a72ceb798d14674e))
* renew the Cloudflare clearance before it expires ([04ad68b](https://github.com/KRoperUK/mozillion-hass/commit/04ad68b4d7f763d2788810c7f705cd0d29b76ae0))


### Bug Fixes

* quote a backticked comment in quality_scale.yaml ([dd6a597](https://github.com/KRoperUK/mozillion-hass/commit/dd6a597bc8a2145c7c2b2bd22b3a48a3b9795fd8))
* quote a backticked comment in quality_scale.yaml ([be1e64b](https://github.com/KRoperUK/mozillion-hass/commit/be1e64b9251ae157f3788a726d359e70bb171d2e))

## [1.0.1](https://github.com/KRoperUK/mozillion-hass/compare/v1.0.0...v1.0.1) (2026-10-26)


### Bug Fixes

* keep SIM identifiers out of entity attributes, device names and logs ([cc37488](https://github.com/KRoperUK/mozillion-hass/commit/cc3748833993212a42287355946e6d7f111c310b))
* keep SIM identifiers out of entity attributes, device names and logs ([3b5f693](https://github.com/KRoperUK/mozillion-hass/commit/3b5f69322d06dfbebd05aa0ec1c6b66463fe9c75))
* keep SIM identifiers out of entity attributes, device names and logs ([#75](https://github.com/KRoperUK/mozillion-hass/issues/75)) ([cc37488](https://github.com/KRoperUK/mozillion-hass/commit/cc3748833993212a42287355946e6d7f111c310b))
* stop reloading the entry on session refresh and use HA's date for the reset sensor ([3aa0b12](https://github.com/KRoperUK/mozillion-hass/commit/3aa0b12e3588ee71cf6e2abbc08f3ed55911c078))
* stop reloading the entry on session refresh and use HA's date for the reset sensor ([46b34f9](https://github.com/KRoperUK/mozillion-hass/commit/46b34f937f5152757ff2063cba6186134e084ca3)), closes [#65](https://github.com/KRoperUK/mozillion-hass/issues/65) [#68](https://github.com/KRoperUK/mozillion-hass/issues/68)
* stop reloading the entry on session refresh and use HA's date for the reset sensor ([#77](https://github.com/KRoperUK/mozillion-hass/issues/77)) ([3aa0b12](https://github.com/KRoperUK/mozillion-hass/commit/3aa0b12e3588ee71cf6e2abbc08f3ed55911c078))
* validate the poll interval, report bad credentials and reuse one session per flow ([4d16fab](https://github.com/KRoperUK/mozillion-hass/commit/4d16fab5b894b25c0825a66008eda5be36426cf3))
* validate the poll interval, report bad credentials and reuse one session per flow ([5fcd97b](https://github.com/KRoperUK/mozillion-hass/commit/5fcd97beb9b93f11c151f3593d4e877511bd376f))
* validate the poll interval, report bad credentials and reuse one session per flow ([#76](https://github.com/KRoperUK/mozillion-hass/issues/76)) ([4d16fab](https://github.com/KRoperUK/mozillion-hass/commit/4d16fab5b894b25c0825a66008eda5be36426cf3))


### Performance Improvements

* read the dashboard once per account instead of once per SIM ([a207d34](https://github.com/KRoperUK/mozillion-hass/commit/a207d34fd43dc0a56487c3a789492f12966a3cae))
* read the dashboard once per account instead of once per SIM ([abbcacc](https://github.com/KRoperUK/mozillion-hass/commit/abbcaccde95db017776a623a3a79e228ef5975b8)), closes [#73](https://github.com/KRoperUK/mozillion-hass/issues/73)

## [1.0.0](https://github.com/KRoperUK/mozillion-hass/compare/v0.6.1...v1.0.0) (2026-10-17)


### ⚠ BREAKING CHANGES

* entries written by the old contract are migrated on first start; the migration re-reads the SIM list to discover the sim_meta_id. The `usage_key`/`remaining_key` options are gone (the response fields are known now), and a SIM's unique id is its sim_meta_id rather than its order_detail_id.

### Features

* add wallet, plan and reset-date sensors ([#31](https://github.com/KRoperUK/mozillion-hass/issues/31)) ([e2bb0b9](https://github.com/KRoperUK/mozillion-hass/commit/e2bb0b990dcf144933b6d3bc7ae93e1dcdbd234c))
* add Welsh, Irish and French translations ([#29](https://github.com/KRoperUK/mozillion-hass/issues/29)) ([0b2fc3d](https://github.com/KRoperUK/mozillion-hass/commit/0b2fc3d6400a205de3b9ba3b53ea795730a723e4))
* expose the number port status, plan settings and billing detail ([#50](https://github.com/KRoperUK/mozillion-hass/issues/50)) ([9199f8f](https://github.com/KRoperUK/mozillion-hass/commit/9199f8f9e7a15dca845cba305c075e861c8fb2b5))
* repair the integration against Mozillion's sim_meta_id API ([#22](https://github.com/KRoperUK/mozillion-hass/issues/22)) ([4a44a53](https://github.com/KRoperUK/mozillion-hass/commit/4a44a53692a50ddc85d69e3a7b1efd29320eed72))
* ship low-data and overspend blueprints ([#34](https://github.com/KRoperUK/mozillion-hass/issues/34)) ([45c200c](https://github.com/KRoperUK/mozillion-hass/commit/45c200c48361a1ecf3de1ce4afe389cbab2f62d2))


### Bug Fixes

* **deps:** stop pinning homeassistant against the framework's own pin ([#17](https://github.com/KRoperUK/mozillion-hass/issues/17)) ([87eaf01](https://github.com/KRoperUK/mozillion-hass/commit/87eaf0193c377dcad543d25268643594b1e4ccf5))
* follow Home Assistant's types, which were hiding four real errors ([#41](https://github.com/KRoperUK/mozillion-hass/issues/41)) ([4e3212b](https://github.com/KRoperUK/mozillion-hass/commit/4e3212b0aa1f29e3b1c5a80e40646bd65341df90))
* isolate the Mozillion login cookies in a dedicated session ([15bc6fa](https://github.com/KRoperUK/mozillion-hass/commit/15bc6fa0417347a31355b63a429b1c2d730d295b))
* isolate the Mozillion login cookies in a dedicated session ([17d8950](https://github.com/KRoperUK/mozillion-hass/commit/17d8950230dccdd5f97f6b0e7a074730db4cd996))
* keep identifiers out of logs, diagnostics and repairs ([#51](https://github.com/KRoperUK/mozillion-hass/issues/51)) ([ca44ceb](https://github.com/KRoperUK/mozillion-hass/commit/ca44ceb4afbc70dfb997ad026c7b12163fd3d314))
* let an interrupted migration finish instead of failing forever ([#46](https://github.com/KRoperUK/mozillion-hass/issues/46)) ([2babe2c](https://github.com/KRoperUK/mozillion-hass/commit/2babe2c6f1c4cee06e5d6dbf7a936f0e4ad53a99))
* make the SIM subentry flow work at all (add and reconfigure) ([#42](https://github.com/KRoperUK/mozillion-hass/issues/42)) ([54b9409](https://github.com/KRoperUK/mozillion-hass/commit/54b9409f8634dec6c744d620e99555e4d0b861b1))
* pin pyotp to 2.10.0 to match Home Assistant ([9c7b93c](https://github.com/KRoperUK/mozillion-hass/commit/9c7b93c986c8dd8647c5b7a05a74e88d9466e2b4))
* renew an expired stored session when migrating a legacy entry ([#28](https://github.com/KRoperUK/mozillion-hass/issues/28)) ([d187f28](https://github.com/KRoperUK/mozillion-hass/commit/d187f28d6a02f1491e6ad4d0e0a3ff13c1e8fda6))
* require pyotp&gt;=2.10.0 rather than pinning it ([1749e3d](https://github.com/KRoperUK/mozillion-hass/commit/1749e3dcae86be8f54e63803a0814b3e9b576f92))
* roll the reset date to the next month, not the next year ([#35](https://github.com/KRoperUK/mozillion-hass/issues/35)) ([7cfac6b](https://github.com/KRoperUK/mozillion-hass/commit/7cfac6b19e9c89cbf46d559159941d64f37a98ce))
* tell the user about rate limits and dashboard breakage ([#32](https://github.com/KRoperUK/mozillion-hass/issues/32)) ([f8b13b9](https://github.com/KRoperUK/mozillion-hass/commit/f8b13b95d4e119b2fd3fde273fe4fa3766028e8d))
* translate the subentry flow, and claim strict-typing ([#43](https://github.com/KRoperUK/mozillion-hass/issues/43)) ([e83b121](https://github.com/KRoperUK/mozillion-hass/commit/e83b1215a955d7e41a7a7b5dbd4ca452de5f1e01))


### Performance Improvements

* refresh the dashboard page on a slower cadence (plus the roaming-cap caveat) ([#33](https://github.com/KRoperUK/mozillion-hass/issues/33)) ([c6d1026](https://github.com/KRoperUK/mozillion-hass/commit/c6d1026d388c3eed873e0175ddc17e027e18e96a))

## [0.6.1](https://github.com/KRoperUK/mozillion-hass/compare/v0.6.0...v0.6.1) (2026-07-09)


### Bug Fixes

* move reauth_successful to config.abort in translations ([f20760f](https://github.com/KRoperUK/mozillion-hass/commit/f20760f74e62238d4bea2980797e7e9509402afc))

## [0.6.0](https://github.com/KRoperUK/mozillion-hass/compare/v0.5.1...v0.6.0) (2026-07-09)


### Features

* initial ([4e4cac3](https://github.com/KRoperUK/mozillion-hass/commit/4e4cac344e04c3a9ce12b218263f3cb9e5de1528))
* initial mozillion home assistant integration ([b58ace2](https://github.com/KRoperUK/mozillion-hass/commit/b58ace2193b08dd1014e922af659a1c63e6aa9ad))
* overhaul ([e995113](https://github.com/KRoperUK/mozillion-hass/commit/e995113cffa7b8e27ec0997786db6a9420789fa3))
* overhaul ([5fe42b2](https://github.com/KRoperUK/mozillion-hass/commit/5fe42b23b7f953fca9a9c7f73e757dfd0700d4bd))


### Bug Fixes

* **coordinator:** transparently re-authenticate on expired sessions ([3e56168](https://github.com/KRoperUK/mozillion-hass/commit/3e561684a43f99dab6ec92dc07c2a91621326a5c))
* **coordinator:** transparently re-authenticate on expired sessions ([3e56168](https://github.com/KRoperUK/mozillion-hass/commit/3e561684a43f99dab6ec92dc07c2a91621326a5c))
* **coordinator:** transparently re-authenticate on expired sessions ([a3eafa2](https://github.com/KRoperUK/mozillion-hass/commit/a3eafa25900f4f5f93a5cfa9bd8b022e419f3798))
* **docs:** add missing upload-pages-artifact step to docs workflow ([46f815d](https://github.com/KRoperUK/mozillion-hass/commit/46f815d792a5d100911d02e14eb2a6588e187a03))
* **docs:** add missing upload-pages-artifact step to docs workflow ([0076647](https://github.com/KRoperUK/mozillion-hass/commit/0076647b5789cea48b92ad39d1ed0a5f8c9843cc))
* **hacs:** add country GB to hacs.json and resolve dependency clashes ([#7](https://github.com/KRoperUK/mozillion-hass/issues/7)) ([fced025](https://github.com/KRoperUK/mozillion-hass/commit/fced025d27a9a2a7694bdaf1809adfd38b052e8c))

## [0.5.1](https://github.com/KRoperUK/mozillion-hass/compare/dev-v0.5.0...dev-v0.5.1) (2026-07-08)


### Bug Fixes

* **hacs:** add country GB to hacs.json and resolve dependency clashes ([#7](https://github.com/KRoperUK/mozillion-hass/issues/7)) ([fced025](https://github.com/KRoperUK/mozillion-hass/commit/fced025d27a9a2a7694bdaf1809adfd38b052e8c))

## [0.5.0](https://github.com/KRoperUK/mozillion-hass/compare/dev-v0.3.0...dev-v0.5.0) (2026-02-14)


### Features

* overhaul ([e995113](https://github.com/KRoperUK/mozillion-hass/commit/e995113cffa7b8e27ec0997786db6a9420789fa3))

## [0.3.0](https://github.com/KRoperUK/mozillion-hass/compare/4e4cac344e04c3a9ce12b218263f3cb9e5de1528...dev-v0.3.0) (2026-02-14)


### Features

* initial ([4e4cac3](https://github.com/KRoperUK/mozillion-hass/commit/4e4cac344e04c3a9ce12b218263f3cb9e5de1528))
* initial mozillion home assistant integration ([b58ace2](https://github.com/KRoperUK/mozillion-hass/commit/b58ace2193b08dd1014e922af659a1c63e6aa9ad))
* overhaul ([5fe42b2](https://github.com/KRoperUK/mozillion-hass/commit/5fe42b23b7f953fca9a9c7f73e757dfd0700d4bd))
