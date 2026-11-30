# Changelog
## 1.2.19

### New Features ✨

- (cli) Flag to allow option shape changes by @bmckerry in [#212](https://github.com/getsentry/sentry-options/pull/212)

### Internal Changes 🔧

- Modernize lint and CI tooling by @sentry-junior in [#210](https://github.com/getsentry/sentry-options/pull/210)

## 1.2.18

### New Features ✨

- (client) Add a global refresh() to the Rust client by @joshuarli with @sentry-junior in [#202](https://github.com/getsentry/sentry-options/pull/202)

### Bug Fixes 🐛

- (gen-stubs) Mark generated stubs as a partial stub package by @chromy, @claude and @joshuarli in [#207](https://github.com/getsentry/sentry-options/pull/207)

### Documentation 📚

- Refresh docs against current code by @joshuarli with @sentry-junior in [#201](https://github.com/getsentry/sentry-options/pull/201)

### Internal Changes 🔧

#### Deps

- Bump certifi to 2026.10.19 by @geoffg-sentry with @sentry-junior in [#206](https://github.com/getsentry/sentry-options/pull/206)
- Bump uv to 0.13.5 by @geoffg-sentry with @sentry-junior in [#205](https://github.com/getsentry/sentry-options/pull/205)
- Bump uv to 0.13.4 by @geoffg-sentry with @sentry-junior in [#204](https://github.com/getsentry/sentry-options/pull/204)

#### Other

- Migrate from pre-commit to prek by @joshuarli with @sentry-junior in [#209](https://github.com/getsentry/sentry-options/pull/209)
- Fix Python client venv install path by @chromy and @claude in [#208](https://github.com/getsentry/sentry-options/pull/208)

### Other

- Add Rollout helpers by @markstory and @kenzoengineer in [#199](https://github.com/getsentry/sentry-options/pull/199)

## 1.2.17

### Bug Fixes 🐛

- (cli) Add configurable timeout to git commands (on linux) by @kenzoengineer in [#200](https://github.com/getsentry/sentry-options/pull/200)

## 1.2.16

### Internal Changes 🔧

- (cli) More efficient and verbose sparse clone by @kenzoengineer in [#198](https://github.com/getsentry/sentry-options/pull/198)

## 1.2.15

### Bug Fixes 🐛

- (callback) Base latency off of mtime rather than current time. by @kenzoengineer in [#197](https://github.com/getsentry/sentry-options/pull/197)

### Internal Changes 🔧

- Upgrade macos-14 runners to macos-15 by @joshuarli in [#195](https://github.com/getsentry/sentry-options/pull/195)

## 1.2.14

### New Features ✨

- (cli) Diff command for options values [DI-1638] by @kenzoengineer in [#194](https://github.com/getsentry/sentry-options/pull/194)

### Internal Changes 🔧

- (docs) Add missing deletion documentation by @kenzoengineer in [#193](https://github.com/getsentry/sentry-options/pull/193)

## 1.2.13

### New Features ✨

- (cli) Add eval command for checking a feature flag against a context by @kenzoengineer in [#192](https://github.com/getsentry/sentry-options/pull/192)
- (features) Expose the condition operators the evaluator understands by @kenzoengineer in [#191](https://github.com/getsentry/sentry-options/pull/191)

## 1.2.12

### New Features ✨

- (flags) Bucket rollouts by feature name for new flags by @jaydgoss in [#184](https://github.com/getsentry/sentry-options/pull/184)

### Bug Fixes 🐛

- Add version to sentry-options cli dependency by @joshuarli in [4a723e9b](https://github.com/getsentry/sentry-options/commit/4a723e9baf85b20ab6547c0ff48b4d71ee2ca155)

### Internal Changes 🔧

- (deps) Bump pyo3 from 0.27.2 to 0.29.2 by @joshuarli in [#179](https://github.com/getsentry/sentry-options/pull/179)

### Other

- Measure best-effort Pod annotation refresh in Minikube by @joshuarli in [#186](https://github.com/getsentry/sentry-options/pull/186)
- Measure ConfigMap propagation latency with Minikube by @joshuarli in [#185](https://github.com/getsentry/sentry-options/pull/185)

## 1.2.11

### New Features ✨

- Expose schema fetching from client libraries by @joshuarli in [#178](https://github.com/getsentry/sentry-options/pull/178)

## 1.2.10

### New Features ✨

- (python) Expose standalone schema validation by @joshuarli in [#175](https://github.com/getsentry/sentry-options/pull/175)

### Internal Changes 🔧

- Checkout option value symlink targets by @sentry-junior in [#177](https://github.com/getsentry/sentry-options/pull/177)

### Other

- SEC-1901: use readonly bot for workflow by @Jeffreyhung in [#176](https://github.com/getsentry/sentry-options/pull/176)

## 1.2.9

### New Features ✨

- (cli) Adds the ability to follow symlinks by @kenzoengineer in [#173](https://github.com/getsentry/sentry-options/pull/173)

## 1.2.8

### New Features ✨

- (schema) Allow a top level `definitions` key to accomodate YAML anchors by @kenzoengineer in [#171](https://github.com/getsentry/sentry-options/pull/171)

### Bug Fixes 🐛

- (schema) Allow timezones in schema regex by @kenzoengineer in [#167](https://github.com/getsentry/sentry-options/pull/167)

## 1.2.7

### New Features ✨

- (flags) Add `try_has`, which doesn't swallow failures into `false` by @kenzoengineer in [#169](https://github.com/getsentry/sentry-options/pull/169)

## 1.2.6

### New Features ✨

- (flags) Enable open, pattern matched features by @kenzoengineer in [#168](https://github.com/getsentry/sentry-options/pull/168)

## 1.2.5

### New Features ✨

- (flags) Expose feature flag definition helper by @kenzoengineer in [#165](https://github.com/getsentry/sentry-options/pull/165)
- (init) Optionally load additionally schemas from memory by @kenzoengineer in [#164](https://github.com/getsentry/sentry-options/pull/164)

### Internal Changes 🔧

- Replace secrets: inherit with explicit secret in validate-schema-changes by @oioki in [#166](https://github.com/getsentry/sentry-options/pull/166)

## 1.2.4

### New Features ✨

- (flags) Add experiment mode top level key to feature flag definition by @kenzoengineer in [#163](https://github.com/getsentry/sentry-options/pull/163)

## 1.2.3

### New Features ✨

#### Flags

- Make number comparison type agnostic by @kenzoengineer in [#160](https://github.com/getsentry/sentry-options/pull/160)
- In and NotIn operators now support arrays by @kenzoengineer in [#159](https://github.com/getsentry/sentry-options/pull/159)

#### Other

- (tracing) Replace println/eprintln with tracing by @jan-auer in [#116](https://github.com/getsentry/sentry-options/pull/116)

### Bug Fixes 🐛

- (flags) Miscellaneous feature flag parity fixes by @kenzoengineer in [#162](https://github.com/getsentry/sentry-options/pull/162)

## 1.2.2

### New Features ✨

- (cli) Adds ability to append optional suffix to configmap by @kenzoengineer in [#158](https://github.com/getsentry/sentry-options/pull/158)
- Add manual refresh and configurable refresh threshold by @jan-auer in [#156](https://github.com/getsentry/sentry-options/pull/156)

### Internal Changes 🔧

- (docs) Update docs to include always_on() and always_off() testing utilities by @kenzoengineer in [#154](https://github.com/getsentry/sentry-options/pull/154)

## 1.2.1

### New Features ✨

- (client) Improve the Options builder interface by @jan-auer in [#153](https://github.com/getsentry/sentry-options/pull/153)

## 1.2.0

### New Features ✨

#### Client

- Use builder for rust `init()` by @kenzoengineer in [#146](https://github.com/getsentry/sentry-options/pull/146)
- Add a `get_forced` function to bypass the 5s staleness window by @kenzoengineer in [#151](https://github.com/getsentry/sentry-options/pull/151)

#### Other

- (flags) Feature flag testing improvements by @kenzoengineer in [#150](https://github.com/getsentry/sentry-options/pull/150)

### Bug Fixes 🐛

- (ci) Instead of inheriting, explicitly include secret by @kenzoengineer in [#148](https://github.com/getsentry/sentry-options/pull/148)
- (stubs) Fix missing feature flag definitions by @kenzoengineer in [#149](https://github.com/getsentry/sentry-options/pull/149)

### Documentation 📚

- Update workflow setup by @joshuarli in [#152](https://github.com/getsentry/sentry-options/pull/152)

## 1.1.2

### New Features ✨

- (validation) Allow nested value types in option schemas by @joshuarli in [#143](https://github.com/getsentry/sentry-options/pull/143)
- (watcher) Add back `mtime` check to avoid unnecessary refreshes by @kenzoengineer in [#140](https://github.com/getsentry/sentry-options/pull/140)

### Bug Fixes 🐛

- (docs) Fix broken links in readme by @kenzoengineer in [#142](https://github.com/getsentry/sentry-options/pull/142)

### Internal Changes 🔧

#### Docs

- Add docs for new nested properties by @kenzoengineer in [#144](https://github.com/getsentry/sentry-options/pull/144)
- Update internal docs by @kenzoengineer in [#141](https://github.com/getsentry/sentry-options/pull/141)

## 1.1.1

### Bug Fixes 🐛

- (cli) Strip unknown keys on the validation by @kenzoengineer in [#139](https://github.com/getsentry/sentry-options/pull/139)

## 1.1.0

### New Features ✨

#### Ci

- Removes mandatory SHA bumping by @kenzoengineer in [#135](https://github.com/getsentry/sentry-options/pull/135)
- Warn instead of fail when values are orphaned by @kenzoengineer in [#136](https://github.com/getsentry/sentry-options/pull/136)
- Create auto-bump SHA script by @kenzoengineer in [#131](https://github.com/getsentry/sentry-options/pull/131)

#### Profiling

- Benchmark gets when a refresh occurs by @kenzoengineer in [#130](https://github.com/getsentry/sentry-options/pull/130)
- Adds `isset()` and `has()` by @kenzoengineer in [#129](https://github.com/getsentry/sentry-options/pull/129)

#### Other

- (metrics) Allow clients to hook into propagation time metrics by @kenzoengineer in [#137](https://github.com/getsentry/sentry-options/pull/137)

### Bug Fixes 🐛

- (ci) Delete missed bump-sha references by @kenzoengineer in [#138](https://github.com/getsentry/sentry-options/pull/138)

### Internal Changes 🔧

#### Ci

- Run SHA bumping on main for testing purposes by @kenzoengineer in [#133](https://github.com/getsentry/sentry-options/pull/133)
- Add new option to test bump by @kenzoengineer in [#132](https://github.com/getsentry/sentry-options/pull/132)

### Other

- release: 1.0.13 by @Abdkhan14 in [#128](https://github.com/getsentry/sentry-options/pull/128)

## 1.0.13

### New Features ✨

- (profiling) Benchmark `get()` for rust and python by @kenzoengineer in [#126](https://github.com/getsentry/sentry-options/pull/126)

### Internal Changes 🔧

#### Flagpole Wildcard Op

- Implementing 'not_matches' as a flagpole… by @Abdkhan14 in [#127](https://github.com/getsentry/sentry-options/pull/127)
- Implementing 'matches' as a flagpole condition by @Abdkhan14 in [#124](https://github.com/getsentry/sentry-options/pull/124)

### Other

- release: 1.0.12 by @Abdkhan14 in [#125](https://github.com/getsentry/sentry-options/pull/125)

## 1.0.12

### Internal Changes 🔧

- (flagpole-wildcard-op) Implementing 'matches' as a flagpole condition by @Abdkhan14 in [#124](https://github.com/getsentry/sentry-options/pull/124)

## 1.0.11

### New Features ✨

- (sentry-options) Refresh values lazily on read; drop the watcher thread and embedded Sentry by @chromy in [#122](https://github.com/getsentry/sentry-options/pull/122)

## 1.0.10

### Bug Fixes 🐛

- (watcher) Revert all fork thread spawning to make latest version stable by @kenzoengineer in [#121](https://github.com/getsentry/sentry-options/pull/121)

## 1.0.9

### Bug Fixes 🐛

- (watcher) Change RwLock to be ArcSwap by @kenzoengineer in [#120](https://github.com/getsentry/sentry-options/pull/120)

## 1.0.8

### Bug Fixes 🐛

- (sentry) Disable sentry in forks by @kenzoengineer in [#119](https://github.com/getsentry/sentry-options/pull/119)

## 1.0.7

### New Features ✨

- (watcher) Fork-safe, PID-aware values watcher by @kenzoengineer in [#118](https://github.com/getsentry/sentry-options/pull/118)

## 1.0.6

### New Features ✨

- (schema) Support additionalProperties map schemas by @jan-auer in [#114](https://github.com/getsentry/sentry-options/pull/114)

### Bug Fixes 🐛

- (validation) Strip unknown keys from values to handle deployment race condition by @hubertdeng123 in [#117](https://github.com/getsentry/sentry-options/pull/117)

### Internal Changes 🔧

- (deps) Trim sentry SDK to only required features by @lcian in [#112](https://github.com/getsentry/sentry-options/pull/112)

## 1.0.5

### New Features ✨

- (clients) Add init_with_schemas() for compile-time embedded schemas by @hubertdeng123 in [#113](https://github.com/getsentry/sentry-options/pull/113)

## 1.0.4

### Bug Fixes 🐛

- (clients) Remove all panics from Rust client public API by @hubertdeng123 in [#111](https://github.com/getsentry/sentry-options/pull/111)

### Internal Changes 🔧

- Pin GitHub Actions to full-length commit SHAs by @joshuarli in [#110](https://github.com/getsentry/sentry-options/pull/110)

## 1.0.3

### New Features ✨

- (cli) Adds retry logic to schema retriever by @kenzoengineer in [#109](https://github.com/getsentry/sentry-options/pull/109)
- (docs) Update onboard/add-option skill to include rust examples by @hubertdeng123 in [#80](https://github.com/getsentry/sentry-options/pull/80)

### Other

- fix(feature) Expand readme and update defaults by @markstory in [#106](https://github.com/getsentry/sentry-options/pull/106)

## 1.0.2

### New Features ✨

- (clients) Include stub generation script and pre-commit hook by @kenzoengineer in [#104](https://github.com/getsentry/sentry-options/pull/104)
- (init) Allow options to be initialized more than once by @hubertdeng123 in [#107](https://github.com/getsentry/sentry-options/pull/107)
- Add feature flag checking for rust and python by @markstory in [#92](https://github.com/getsentry/sentry-options/pull/92)
- Add feature flag support to option schema by @markstory in [#91](https://github.com/getsentry/sentry-options/pull/91)

### Bug Fixes 🐛

- (stubs) Include \__all__ to explicitly re-export everything by @kenzoengineer in [#108](https://github.com/getsentry/sentry-options/pull/108)

## 1.0.1

### Bug Fixes 🐛

- (git) Assume non-matching pathspec is an empty directory by @kenzoengineer in [#105](https://github.com/getsentry/sentry-options/pull/105)

## 1.0.0

### New Features ✨

- Add type stubs for pythong client library by @hubertdeng123 in [#102](https://github.com/getsentry/sentry-options/pull/102)

### Bug Fixes 🐛

- (ci) Build for python 3.11 manylinux by @hubertdeng123 in [#103](https://github.com/getsentry/sentry-options/pull/103)
- (python) Correct abi3 wheel tagging to cp311 by @hubertdeng123 in [#101](https://github.com/getsentry/sentry-options/pull/101)

### Documentation 📚

- Add module-level docstring to Python client by @hubertdeng123 in [#100](https://github.com/getsentry/sentry-options/pull/100)

### Internal Changes 🔧

- (ci) Delete old composite action by @kenzoengineer in [#97](https://github.com/getsentry/sentry-options/pull/97)
- (docs) Update docs to match 0.0.15 features by @kenzoengineer in [#98](https://github.com/getsentry/sentry-options/pull/98)
- (release) Also bump reusable workflow version by @kenzoengineer in [#96](https://github.com/getsentry/sentry-options/pull/96)

## 0.0.15

### New Features ✨

- (ci) Migrate `validate-schema` composite action to become reusable workflow and include deletion check by @kenzoengineer in [#78](https://github.com/getsentry/sentry-options/pull/78)
- (core) Adds object support by @kenzoengineer in [#93](https://github.com/getsentry/sentry-options/pull/93)
- (testing) Option Overrides for testing by @hubertdeng123 in [#50](https://github.com/getsentry/sentry-options/pull/50)
- Add isset() by @markstory in [#85](https://github.com/getsentry/sentry-options/pull/85)

### Bug Fixes 🐛

#### Ci

- Use local checkout for deletion validation by @kenzoengineer in [#89](https://github.com/getsentry/sentry-options/pull/89)
- Remove reusable workflow call to fix CI by @kenzoengineer in [#88](https://github.com/getsentry/sentry-options/pull/88)

### Documentation 📚

- Use envoy injector to mount configmaps by @hubertdeng123 in [#90](https://github.com/getsentry/sentry-options/pull/90)

## 0.0.14

### New Features ✨

#### Cli

- Output deletions with flag by @kenzoengineer in [#79](https://github.com/getsentry/sentry-options/pull/79)
- Add option usage check by @kenzoengineer in [#77](https://github.com/getsentry/sentry-options/pull/77)

#### Other

- (docs) Update claude skills and docs by @hubertdeng123 in [#70](https://github.com/getsentry/sentry-options/pull/70)
- (release) Add uv setup step in release by @kenzoengineer in [#83](https://github.com/getsentry/sentry-options/pull/83)
- (validation) Adds supports for lists of primitives by @kenzoengineer in [#69](https://github.com/getsentry/sentry-options/pull/69)

### Bug Fixes 🐛

- (cli) Fix merge conflict issue by @kenzoengineer in [#82](https://github.com/getsentry/sentry-options/pull/82)

### Internal Changes 🔧

- (release) Regenerate the uv lock on release + update composite action to use musl by @kenzoengineer in [#76](https://github.com/getsentry/sentry-options/pull/76)
- Remove old python code by @hubertdeng123 in [#81](https://github.com/getsentry/sentry-options/pull/81)

## 0.0.13

### Bug Fixes 🐛

- (ci) Musl binary but manylinux python by @kenzoengineer in [#75](https://github.com/getsentry/sentry-options/pull/75)

## 0.0.12

### New Features ✨

- (deployment) Remove target from configmap filename by @kenzoengineer in [#74](https://github.com/getsentry/sentry-options/pull/74)
- (docs) Populate README.md by @kenzoengineer in [#64](https://github.com/getsentry/sentry-options/pull/64)
- (skills) Add onboard/add-option skills by @hubertdeng123 in [#68](https://github.com/getsentry/sentry-options/pull/68)
- (watcher) Allow suppression of missing dir errors with env var by @kenzoengineer in [#73](https://github.com/getsentry/sentry-options/pull/73)

## 0.0.11

### New Features ✨

- (release) Use manylinux by @hubertdeng123 in [#67](https://github.com/getsentry/sentry-options/pull/67)

## 0.0.10

### New Features ✨

- (validation) Improve value validation error message by @kenzoengineer in [#66](https://github.com/getsentry/sentry-options/pull/66)

### Internal Changes 🔧

- (ci) Bump validate-schema version to 0.0.9 and add auto bumping by @kenzoengineer in [#63](https://github.com/getsentry/sentry-options/pull/63)
- Update integration guide by @hubertdeng123 in [#58](https://github.com/getsentry/sentry-options/pull/58)

### Other

- demo: New string option by @kenzoengineer in [#65](https://github.com/getsentry/sentry-options/pull/65)

## 0.0.9

### New Features ✨

- (ci) Update composite action to selectively build from source by @kenzoengineer in [#60](https://github.com/getsentry/sentry-options/pull/60)
- (k8) Fail if generated config map is larger than 1 MiB by @kenzoengineer in [#61](https://github.com/getsentry/sentry-options/pull/61)

### Bug Fixes 🐛

- (cli) Correctly ignore non-yaml files by @kenzoengineer in [#62](https://github.com/getsentry/sentry-options/pull/62)
- (tests) Do not report spans for tests by @hubertdeng123 in [#57](https://github.com/getsentry/sentry-options/pull/57)

### Internal Changes 🔧

- (cli) Make schema evolution error more user friendly by @kenzoengineer in [#59](https://github.com/getsentry/sentry-options/pull/59)

## 0.0.8

### New Features ✨

- (examples) Test adding option and migrate example schemas by @hubertdeng123 in [#55](https://github.com/getsentry/sentry-options/pull/55)
- (sentry) Add sentry by @hubertdeng123 in [#48](https://github.com/getsentry/sentry-options/pull/48)

### Bug Fixes 🐛

- (compilation) Add openssl by @hubertdeng123 in [#56](https://github.com/getsentry/sentry-options/pull/56)

## 0.0.7

### New Features ✨

- (cli) Statically compile binary by @hubertdeng123 in [#53](https://github.com/getsentry/sentry-options/pull/53)
- (craft) Update craft to use musl by @hubertdeng123 in [#54](https://github.com/getsentry/sentry-options/pull/54)
- (docs) Add integration guide by @hubertdeng123 in [#49](https://github.com/getsentry/sentry-options/pull/49)

### Bug Fixes 🐛

- (library) Client library loads json that is compatible with cli output by @hubertdeng123 in [#46](https://github.com/getsentry/sentry-options/pull/46)

### Internal Changes 🔧

- (sandbox) Some instructions for testing in sandbox by @hubertdeng123 in [#47](https://github.com/getsentry/sentry-options/pull/47)

## 0.0.6

### New Features ✨

#### Ci

- Fix mac builds by @hubertdeng123 in [#45](https://github.com/getsentry/sentry-options/pull/45)
- Create composite action for schema validation by @kenzoengineer in [#42](https://github.com/getsentry/sentry-options/pull/42)

#### Other

- (cli) Add configmap output by @hubertdeng123 in [#43](https://github.com/getsentry/sentry-options/pull/43)
- (release) Upload CLI artifacts to github by @kenzoengineer in [#44](https://github.com/getsentry/sentry-options/pull/44)

## 0.0.5

### New Features ✨

#### Cli

- Add namespace name validation by @hubertdeng123 in [#41](https://github.com/getsentry/sentry-options/pull/41)
- Adds schema change validation CLI command by @kenzoengineer in [#37](https://github.com/getsentry/sentry-options/pull/37)
- Flatten schema fetching by @hubertdeng123 in [#38](https://github.com/getsentry/sentry-options/pull/38)
- Implement fetch-schemas command by @hubertdeng123 in [#36](https://github.com/getsentry/sentry-options/pull/36)

#### Other

- (ci) Validate schema changes between shas by @kenzoengineer in [#34](https://github.com/getsentry/sentry-options/pull/34)
- (config) Add logic for parsing repo config by @hubertdeng123 in [#35](https://github.com/getsentry/sentry-options/pull/35)
- (default) Add local default path sentry-options/ by @hubertdeng123 in [#39](https://github.com/getsentry/sentry-options/pull/39)

### Build / dependencies / internal 🔧

- (validation) Move path resolution logic to shared library by @kenzoengineer in [#40](https://github.com/getsentry/sentry-options/pull/40)
- Upgrade to action-setup-venv 3.2.0 and pin python to 3.14.2 by @joshuarli in [#33](https://github.com/getsentry/sentry-options/pull/33)

## 0.0.4

### New Features ✨

#### Release

- feat(release): Combine artifacts into one artifact for release by @hubertdeng123 in [#31](https://github.com/getsentry/sentry-options/pull/31)
- feat(release): Upload sdist and platform specific python wheels by @hubertdeng123 in [#30](https://github.com/getsentry/sentry-options/pull/30)

### Bug Fixes 🐛

- fix(release): Filters out sdist tar.gz for internal pypi by @kenzoengineer in [#32](https://github.com/getsentry/sentry-options/pull/32)

## 0.0.2

### New Features ✨

- feat(build): Build for python 3.11 by @hubertdeng123 in [#29](https://github.com/getsentry/sentry-options/pull/29)

- feat(license): Add license info to rust crates by @hubertdeng123 in [#28](https://github.com/getsentry/sentry-options/pull/28)

### Other

- fix newline by @hubertdeng123 in [968d9dc6](https://github.com/getsentry/sentry-options/commit/968d9dc6c6f5d5e9a6631c952354d946b878914c)
- release: 0.0.1 by @getsentry-bot in [701a1ccc](https://github.com/getsentry/sentry-options/commit/701a1ccc1aa33d6ce6aa8330aef3149aa5b76fd2)
- newline and content by @kenzoengineer in [#27](https://github.com/getsentry/sentry-options/pull/27)
- changelog by @kenzoengineer in [#26](https://github.com/getsentry/sentry-options/pull/26)

## 0.0.1

### New Features ✨

- feat(license): Add license info to rust crates by @hubertdeng123 in [#28](https://github.com/getsentry/sentry-options/pull/28)

### Other

- newline and content by @kenzoengineer in [#27](https://github.com/getsentry/sentry-options/pull/27)
- changelog by @kenzoengineer in [#26](https://github.com/getsentry/sentry-options/pull/26)
