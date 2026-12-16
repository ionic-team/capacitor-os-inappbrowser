## [5.0.1](https://github.com/ionic-team/capacitor-os-inappbrowser/compare/v5.0.0...v5.0.1) (2026-12-16)


### Bug Fixes

* **android:** bump ioninappbrowser-android to 3.0.1 to fix FileProvider authority collision ([#141](https://github.com/ionic-team/capacitor-os-inappbrowser/issues/141)) ([a2a9573](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/a2a9573c434d05e3110e3b1c015d3990ce47a4e6))

# [5.0.0](https://github.com/ionic-team/capacitor-os-inappbrowser/compare/v4.1.1...v5.0.0) (2026-11-30)


* feat!: add Capacitor 9 support ([#139](https://github.com/ionic-team/capacitor-os-inappbrowser/issues/139)) ([6103ee5](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/6103ee54584d215aa08c877631d7dab10fa89d26))


### BREAKING CHANGES

* Plugin now requires Capacitor 9.

Co-authored-by: jcesarmobile <jcesarmobile@gmail.com>
Co-authored-by: Pedro Bilro <pedro.gustavo.bilro@outsystems.com>
Co-authored-by: Chace Daniels <chace.daniels@outsystems.com>
Co-authored-by: [secure] <[secure]@martynus.net>
Co-authored-by: Mark Anderson <emer@emer.net>
Co-authored-by: André Destro <254790+andredestro@users.noreply.github.com>

# [5.0.0-next.6](https://github.com/ionic-team/capacitor-os-inappbrowser/compare/v5.0.0-next.5...v5.0.0-next.6) (2026-11-27)


### Bug Fixes

* **android:** bump ioninappbrowser-android to 2.1.1 ([#137](https://github.com/ionic-team/capacitor-os-inappbrowser/issues/137)) ([fbff1fd](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/fbff1fd70d04ecf670ed066d57c2d2604d54b995))

## [4.1.1](https://github.com/ionic-team/capacitor-os-inappbrowser/compare/v4.1.0...v4.1.1) (2026-11-27)


### Bug Fixes

* **android:** bump ioninappbrowser-android to 2.1.1 ([#137](https://github.com/ionic-team/capacitor-os-inappbrowser/issues/137)) ([fbff1fd](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/fbff1fd70d04ecf670ed066d57c2d2604d54b995))

# [5.0.0-next.5](https://github.com/ionic-team/capacitor-os-inappbrowser/compare/v5.0.0-next.4...v5.0.0-next.5) (2026-11-20)


### Bug Fixes

* **android:** avoid implicit parent project property lookup deprecated in Gradle 9 ([#136](https://github.com/ionic-team/capacitor-os-inappbrowser/issues/136)) ([4478a25](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/4478a25e5d6938e816eab24d41e3825edd06b960))

# [5.0.0-next.4](https://github.com/ionic-team/capacitor-os-inappbrowser/compare/v5.0.0-next.3...v5.0.0-next.4) (2026-11-11)


### Bug Fixes

* **android:** remove location permissions from plugin  ([#133](https://github.com/ionic-team/capacitor-os-inappbrowser/issues/133)) ([c0835b6](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/c0835b6250ee03162fb0acd0b85370eb9e3321e7))


### BREAKING CHANGES

* **android:** **(Android only)** Plugin version 5 no longer declares `ACCESS_COARSE_LOCATION` nor  `ACCESS_FINE_LOCATION`. If you require location access in webpages opened in the InAppBrowser's WebView, you may need to add those permissions to your app's `AndroidManifest.xml`.

# [5.0.0-next.3](https://github.com/ionic-team/capacitor-os-inappbrowser/compare/v5.0.0-next.2...v5.0.0-next.3) (2026-10-23)


### Bug Fixes

* remove "prepare" for NPM 12 ([#129](https://github.com/ionic-team/capacitor-os-inappbrowser/issues/129)) ([da4d9ff](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/da4d9ff5f681511febff21c49c4ffa5f0a46a4d0))

# [5.0.0-next.2](https://github.com/ionic-team/capacitor-os-inappbrowser/compare/v5.0.0-next.1...v5.0.0-next.2) (2026-10-15)


### Bug Fixes

* **android:** bugfixes from native library update ([#127](https://github.com/ionic-team/capacitor-os-inappbrowser/issues/127)) ([212a54d](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/212a54dfce0f36f50ca07dd23796f1b2b5e1f4ab))


### Features

* **android:** Provide successUrlPatterns to auto-close webview  ([#128](https://github.com/ionic-team/capacitor-os-inappbrowser/issues/128)) ([e559fe2](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/e559fe2abc4c5962277b06017b362857c43d8cda))

# [4.1.0](https://github.com/ionic-team/capacitor-os-inappbrowser/compare/v4.0.4...v4.1.0) (2026-10-15)


### Bug Fixes

* **android:** bugfixes from native library update ([#127](https://github.com/ionic-team/capacitor-os-inappbrowser/issues/127)) ([212a54d](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/212a54dfce0f36f50ca07dd23796f1b2b5e1f4ab))

### Features

* **android:** Provide successUrlPatterns to auto-close webview  ([#128](https://github.com/ionic-team/capacitor-os-inappbrowser/issues/128)) ([e559fe2](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/e559fe2abc4c5962277b06017b362857c43d8cda))

# [5.0.0-next.1](https://github.com/ionic-team/capacitor-os-inappbrowser/compare/v4.0.4...v5.0.0-next.1) (2026-10-08)

### Features

* Bump major version to 5 ([8beb4a1](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/8beb4a1e416df533a0f1f81d4223e03af7f6d016))


### BREAKING CHANGES

* This version includes support for Capacitor 9, which requires a major version bump.

## [4.0.4](https://github.com/ionic-team/capacitor-os-inappbrowser/compare/v4.0.3...v4.0.4) (2026-10-07)


### Bug Fixes

* **android:** preserve accept MIME types in WebView file chooser ([#122](https://github.com/ionic-team/capacitor-os-inappbrowser/issues/122)) ([d4405fb](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/d4405fbd66cb06e5fd7a936ce21b72366218efe6))
* **ios:** update native lib to latest version ([#125](https://github.com/ionic-team/capacitor-os-inappbrowser/issues/125)) ([80da37d](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/80da37d3e10554aa0b48c736e2159add8e98a4f1))

## [4.0.3](https://github.com/ionic-team/capacitor-os-inappbrowser/compare/v4.0.2...v4.0.3) (2026-08-19)


### Bug Fixes

* **android:** only apply kotlin-android plugin if not already applied ([#120](https://github.com/ionic-team/capacitor-os-inappbrowser/issues/120)) ([4af1964](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/4af1964bcf85e1c77331ffc6b313a30ae407394e))

## [4.0.2](https://github.com/ionic-team/capacitor-os-inappbrowser/compare/v4.0.1...v4.0.2) (2026-08-07)


### Bug Fixes

* **android:** bump ioninappbrowser-android to 2.0.2 for background close fix ([#118](https://github.com/ionic-team/capacitor-os-inappbrowser/issues/118)) ([09c30f4](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/09c30f4283c39ecdcaa9fd914947fc6ba1b412fa))

## [4.0.1](https://github.com/ionic-team/capacitor-os-inappbrowser/compare/v4.0.0...v4.0.1) (2026-07-08)


### Bug Fixes

* **android:** bump ioninappbrowser-android to 2.0.1 for Android 18 URI grant fix ([#112](https://github.com/ionic-team/capacitor-os-inappbrowser/issues/112)) ([e46c41a](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/e46c41a90e9b1a5025dab1310c40a4b004052f3b))

# [4.0.0](https://github.com/ionic-team/capacitor-os-inappbrowser/compare/v3.0.3...v4.0.0) (2026-05-14)


### Bug Fixes

* **android:** separate local storage between WebView processes ([#106](https://github.com/ionic-team/capacitor-os-inappbrowser/issues/106)) ([7447bf6](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/7447bf6b88b3f4ec01b47891edd0ae568b367f33))


### BREAKING CHANGES

* **android:** Android `openInWebView` now isolates WebView storage by default on Android 28+. Apps that need to share the main app WebView's `localStorage` or cookies must set `android.isIsolated` to `false`.

## [3.0.3](https://github.com/ionic-team/capacitor-os-inappbrowser/compare/v3.0.2...v3.0.3) (2026-04-17)


### Bug Fixes

* **android:** Duplicate requests for checking if a url hosts PDF ([#108](https://github.com/ionic-team/capacitor-os-inappbrowser/issues/108)) ([f752a54](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/f752a54416dfcb3aeeaa86ea87e07dc729fa9080))
* **ios:** `window.open()` and `target="_blank"` inside webview ([#110](https://github.com/ionic-team/capacitor-os-inappbrowser/issues/110)) ([5490786](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/54907860483b6bc1db976c8f782e0ffe1523ffb3))

## [3.0.2](https://github.com/ionic-team/capacitor-os-inappbrowser/compare/v3.0.1...v3.0.2) (2026-02-11)


### Bug Fixes

* **android:** AGP 9.0 no longer supports `proguard-android.txt` ([#107](https://github.com/ionic-team/capacitor-os-inappbrowser/issues/107)) ([a04d16c](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/a04d16c68ce2701c35a632f44a08e8c8d8b17bb8))

## [3.0.1](https://github.com/ionic-team/capacitor-os-inappbrowser/compare/v3.0.0...v3.0.1) (2026-01-16)


### Bug Fixes

* **android:** Do not show error in WebView when web page has a resource that is unresolvable ([#105](https://github.com/ionic-team/capacitor-os-inappbrowser/issues/105)) ([0d407b6](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/0d407b60a330019f257cd76e819f3ccf9ba78869))

# [3.0.0](https://github.com/ionic-team/capacitor-os-inappbrowser/compare/v2.5.1...v3.0.0) (2025-12-08)


### Features

* Capacitor 8 support ([0d4cc6c](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/0d4cc6c4d5e19c88310425bc2434fea329c6c8ba))


### BREAKING CHANGES

* Capacitor major version update requires major version update on the plugin.

# [3.0.0-next.3](https://github.com/ionic-team/capacitor-os-inappbrowser/compare/v3.0.0-next.2...v3.0.0-next.3) (2025-11-17)


* **android:** Update gradle and gradle dependencies to latest versions
* **ios:** Minor updates to Package.swift

# [3.0.0-next.2](https://github.com/ionic-team/capacitor-os-inappbrowser/compare/v3.0.0-next.1...v3.0.0-next.2) (2025-10-08)


### Bug Fixes

* **ios:** allow iframe content to load in webview ([#86](https://github.com/ionic-team/capacitor-os-inappbrowser/issues/86)) ([193ce0a](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/193ce0a5bad5624d6d8417e7bbd59831d1bf9461))
* **ios:** prevent alert view dismiss from triggering onBrowserClosed event ([#83](https://github.com/ionic-team/capacitor-os-inappbrowser/issues/83)) ([101a1d2](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/101a1d26f2f6ee140f3e5744c38ba2fb7456c6b5))
* **ios:** use version instead of branch for SPM ([#80](https://github.com/ionic-team/capacitor-os-inappbrowser/issues/80)) ([2765458](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/2765458e572efdbc46d46538c1e0fe4f33359984))


### Features

* add OSInAppBrowserLib-iOS dependency ([5ada205](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/5ada2053a0d3c7e72d35bb1b77070017528970db))
* **android:** allow for photo and video capturing and filter for media type for file uploads (onShowFileChooser) ([c696bd2](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/c696bd2c22df4aa8f928ec21bf1dba1043fbaf7e))
* example app with spm ([d3bd8f2](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/d3bd8f2d6d00ab14cdc29e457b77e11bded2e5f8))

## [2.5.1](https://github.com/ionic-team/capacitor-os-inappbrowser/compare/v2.5.0...v2.5.1) (2025-10-03)


### Bug Fixes

* **ios:** allow iframe content to load in webview ([#86](https://github.com/ionic-team/capacitor-os-inappbrowser/issues/86)) ([193ce0a](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/193ce0a5bad5624d6d8417e7bbd59831d1bf9461))
* **ios** allow use of developer tools in debug apps for iOS >= 16.4 ([#86](https://github.com/ionic-team/capacitor-os-inappbrowser/issues/86)) ([193ce0a](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/193ce0a5bad5624d6d8417e7bbd59831d1bf9461))

# [2.5.0](https://github.com/ionic-team/capacitor-os-inappbrowser/compare/v2.4.0...v2.5.0) (2025-09-16)


### Bug Fixes

* **ios:** prevent alert view dismiss from triggering onBrowserClosed event ([#83](https://github.com/ionic-team/capacitor-os-inappbrowser/issues/83)) ([101a1d2](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/101a1d26f2f6ee140f3e5744c38ba2fb7456c6b5))
* **ios:** use version instead of branch for SPM ([#80](https://github.com/ionic-team/capacitor-os-inappbrowser/issues/80)) ([2765458](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/2765458e572efdbc46d46538c1e0fe4f33359984))

# [3.0.0-next.1](https://github.com/ionic-team/capacitor-os-inappbrowser/compare/v2.3.1...v3.0.0-next.1) (2025-09-08)


### Features

* Capacitor 8 support ([0d4cc6c](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/0d4cc6c4d5e19c88310425bc2434fea329c6c8ba))


### BREAKING CHANGES

* Capacitor major version update requires major version update on the plugin.
* add OSInAppBrowserLib-iOS dependency ([5ada205](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/5ada2053a0d3c7e72d35bb1b77070017528970db))
* example app with spm ([d3bd8f2](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/d3bd8f2d6d00ab14cdc29e457b77e11bded2e5f8))

# [2.4.0](https://github.com/ionic-team/capacitor-os-inappbrowser/compare/v2.3.1...v2.4.0) (2025-09-08)


### Features

* **android:** allow for photo and video capturing and filter for media type for file uploads (onShowFileChooser) ([c696bd2](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/c696bd2c22df4aa8f928ec21bf1dba1043fbaf7e))

## [2.3.1](https://github.com/ionic-team/capacitor-os-inappbrowser/compare/v2.3.0...v2.3.1) (2025-08-21)


### Bug Fixes

* export package.json to fix cap sync issues ([#52](https://github.com/ionic-team/capacitor-os-inappbrowser/issues/52)) ([2ed7b04](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/2ed7b0474ace52845de5836955cb7f4335852ba5))

# [2.3.0](https://github.com/ionic-team/capacitor-os-inappbrowser/compare/v2.2.1...v2.3.0) (2025-08-19)


### Features

* **android:** add pdf support ([4039035](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/4039035e90c0c8414d655fa4a9519416ccee641c))

## [2.2.1](https://github.com/ionic-team/capacitor-os-inappbrowser/compare/v2.2.0...v2.2.1) (2025-08-11)


### Bug Fixes

* **android:** migrate back navigation to API supported for Android 16 ([#68](https://github.com/ionic-team/capacitor-os-inappbrowser/issues/68)) ([6e3cf17](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/6e3cf174ae09797160cc78d3568ece27fefee993))

# [2.2.1](https://github.com/ionic-team/capacitor-os-inappbrowser/compare/v2.2.0...v2.2.1) (2025-07-30)

### Features

* Add support for for predictive back navigation for Android 13+ ([5bd722b](https://github.com/ionic-team/capacitor-os-inappbrowser/pull/68/commits/5bd722b1ba57bac635b239acedc645d0a31a5416))

# [2.2.0](https://github.com/ionic-team/capacitor-os-inappbrowser/compare/v2.1.1...v2.2.0) (2025-07-21)

### Features

* Add support for passing custom headers to web view (only for the OpenInWebView option). ([6be21ea](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/6be21eacc376a7d80908a89ca13ee08c75a60933))

# [2.1.1](https://github.com/ionic-team/capacitor-os-inappbrowser/compare/v2.1.0...v2.1.1) (2025-06-18)

### Features

* Added support for back and forward swipe navigation gestures in `WKWebView` via the `allowsBackForwardNavigationGestures` option. (for openInWebView option only) ([35ab447](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/35ab44790eb98b2d0d748c130642b321e9dc1156))

# [2.1.0](https://github.com/ionic-team/capacitor-os-inappbrowser/compare/v2.0.1...v2.1.0) (2025-04-15)

### Features

* implement browserPageNavigationCompleted event ([943419f](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/943419ff434ef28a468eb111cc18267ee1783cb3))

# [2.0.1](https://github.com/ionic-team/capacitor-os-inappbrowser/compare/v2.0.0...v2.0.1) (2025-03-26)

### Bug Fixes

* ios: include showNavigationButtons in conversion function ([#55](https://github.com/ionic-team/capacitor-os-inappbrowser/pull/55)) ([d860de5](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/d860de5d704e2d925ea77b538f5544940cd5818f))
* properly return errors ([#54](https://github.com/ionic-team/capacitor-os-inappbrowser/pull/54)) ([383d67f](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/383d67fbc28cdff4ade88674c095268e31193584))

### Chores

* update dependency to Android native lib ([#46](https://github.com/ionic-team/capacitor-os-inappbrowser/pull/46)) ([898a962](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/898a9626612d344bf4ff7a1d33a3dae6ec729e29))

# [2.0.0](https://github.com/ionic-team/capacitor-os-inappbrowser/compare/v1.0.2...v2.0.0) (2025-01-13)


### Bug Fixes

* basic-tests github action ([#38](https://github.com/ionic-team/capacitor-os-inappbrowser/issues/38)) ([634425a](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/634425a23ea0eecb3de645335f594823e59312dc))
* Remove unnecessary permissions from AndroidManifest.xml ([#39](https://github.com/ionic-team/capacitor-os-inappbrowser/issues/39)) ([90fb0b2](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/90fb0b2bdf282b896dec3f6433ddb44082f99509))
* use proper repository and bugs urls ([d2c0bcf](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/d2c0bcf740b2c4ffae5a28efa5c5541547245e69))


### Features

* updates plugin to be cap7 ready ([2d1b119](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/2d1b119abb2bbe3d2a4e5274bfdd9ff5c96de24b))


### BREAKING CHANGES

* There were Capacitor 7 changes, that require a major version update.

## [1.0.2](https://github.com/ionic-team/capacitor-os-inappbrowser/compare/v1.0.1...v1.0.2) (2024-10-03)


### Bug Fixes

* use maven dep ([c628449](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/c62844949d16f9aa0eeb2c42ae1dfd1e0bf35815))

## [1.0.1](https://github.com/ionic-team/capacitor-os-inappbrowser/compare/v1.0.0...v1.0.1) (2024-08-27)


### Bug Fixes

* docs issue ([9a66396](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/9a663968d3d5d985547afc8ba6f8e6ef286e448c))

# 1.0.0 (2024-08-22)


### Bug Fixes

* android dep ref ([caaaf2c](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/caaaf2c61c424eaa6d82628728b2a17fa8a04133))
* android dep ref ([f02d5e1](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/f02d5e14565eeed9c078e22f503776c032dd1359))
* capacitor bridge ([5021349](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/50213495b200c58857d0b66ac38f6828dda91ddb))
* ci ([4df108d](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/4df108d97779e15c960cdc38e8c68707b0319f29))
* ci release process ([38687ed](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/38687ed61d6ce624128c288dbc1c3ca25d2d7c7b))
* ci release process ([effccbd](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/effccbd917a4e8077214efdc8ccc10d23d5e519f))
* decodeIfPresent for optional param ([29d4356](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/29d4356e813068943b8bc97cfbddbd4fb0289eef))
* more ci fixes ([a20f93c](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/a20f93c86c24be985e7bef470c9ca0d1105ece18))
* more ci fixes ([d39fb72](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/d39fb729b3a005f472cc82efc566b516881ad8de))
* podspec not published ([d031b43](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/d031b435001c7420245171815e8f281467786fc3))
* podspec not published ([17d1417](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/17d1417562148590ac1db4b97bfe48662f8c341e))
* use correct parameter for openInWebView in definitions.ts ([94e36cd](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/94e36cd000d74b486d7f7c02e38edf5176b0d882))


### Features

* add documentation for isSchemeValid function ([2f39e9e](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/2f39e9eb1e4143d8ec96a8ba4075a5bab5a2100e))
* add external browser options to sample app ([6f621f6](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/6f621f6f75c1ff304d06c6426d51e2f7e32ca7d5))
* add webview customizations ([9ba1d27](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/9ba1d27ec6212f31f2bde39d47d14d4e5fbe6a5f))
* **android:** implement open with external browser ([150404b](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/150404bf0c232ead5da6a37486da291343d92172))
* check if url scheme is valid before trying to open it ([119d4d0](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/119d4d01863026e022471b89c6e42a439c453ebf))
* implement browserPageLoaded and browserFinished events ([e70ab0c](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/e70ab0c708e770e3ca773d0a20c44f0b507d32ef))
* implement event listeners for CustomTabs ([00071db](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/00071db7ac5d7052a61c3a11e78ab8df6bf64dbb))
* implement openInWebView for Android ([70ad5e5](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/70ad5e50ad18a144238d5e13c4022f61ba79915d))
* **ios:** add openInExternalBrowser ([#1](https://github.com/ionic-team/capacitor-os-inappbrowser/issues/1)) ([17a7c59](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/17a7c594c5d8fb61027a9ebe1955499a0edbf683))
* **ios:** add openInSystemBrowser ([#3](https://github.com/ionic-team/capacitor-os-inappbrowser/issues/3)) ([fa5b065](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/fa5b0653bb38648a14165ac996852cefe99ec4ca))
* **ios:** add openinwebview ([#5](https://github.com/ionic-team/capacitor-os-inappbrowser/issues/5)) ([1fc3485](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/1fc3485fa3571f9152040a73672d98120be4626a))
* **ios:** close ([#8](https://github.com/ionic-team/capacitor-os-inappbrowser/issues/8)) ([075cb45](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/075cb4574d7a44cfd66ac6602193fa579f98b67f))
* **ios:** fix error code and messages ([#18](https://github.com/ionic-team/capacitor-os-inappbrowser/issues/18)) ([2508dec](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/2508decd90dab0ebd9381992ed15295ac53669c5))
* **ios:** webview error page ([0677a20](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/0677a20680cc49d7a19cb9212ff94cfed3c1782e))
* swap xcframework for cocoapod + update android aar ([521ce27](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/521ce2784c0e51ba2699cb8c468f3b7677ea9393))
* swap xcframework for cocoapod + update android aar ([ea7f639](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/ea7f639dfd745138bacc267f5e164ae2e5bbe3ba))
* update android lib ([816866c](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/816866c489929fba83e623d57ae547a33bf6723e))
* update capacitor bridge with new version of OSInAppBrowserLib-Android ([65a1e1a](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/65a1e1ac299e9455a685e2b83d15afbd9b3fecab))
* update dependency to OSInAppBrowserLib-Android library ([503eb86](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/503eb86a300da008620fa93722b8524249794622))
* update xcframework ([b4d26c8](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/b4d26c84b3697c1cbfb62809e1a8cee0c394664d))


# [1.0.0-dev.6](https://github.com/ionic-team/capacitor-os-inappbrowser/compare/v1.0.0-dev.5...v1.0.0-dev.6) (2024-08-21)


### Features

* swap xcframework for cocoapod + update android aar ([ea7f639](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/ea7f639dfd745138bacc267f5e164ae2e5bbe3ba))

# [1.0.0-dev.5](https://github.com/ionic-team/capacitor-os-inappbrowser/compare/v1.0.0-dev.4...v1.0.0-dev.5) (2024-08-15)


### Bug Fixes

* podspec not published ([17d1417](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/17d1417562148590ac1db4b97bfe48662f8c341e))

# [1.0.0-dev.4](https://github.com/ionic-team/capacitor-os-inappbrowser/compare/v1.0.0-dev.3...v1.0.0-dev.4) (2024-08-14)


### Bug Fixes

* android dep ref ([f02d5e1](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/f02d5e14565eeed9c078e22f503776c032dd1359))

# [1.0.0-dev.3](https://github.com/ionic-team/capacitor-os-inappbrowser/compare/v1.0.0-dev.2...v1.0.0-dev.3) (2024-07-25)


### Bug Fixes

* more ci fixes ([d39fb72](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/d39fb729b3a005f472cc82efc566b516881ad8de))

# [1.0.0-dev.2](https://github.com/ionic-team/capacitor-os-inappbrowser/compare/v1.0.0-dev.1...v1.0.0-dev.2) (2024-07-25)


### Bug Fixes

* ci release process ([effccbd](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/effccbd917a4e8077214efdc8ccc10d23d5e519f))

# 1.0.0-dev.1 (2024-07-25)


### Bug Fixes

* capacitor bridge ([5021349](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/50213495b200c58857d0b66ac38f6828dda91ddb))
* decodeIfPresent for optional param ([29d4356](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/29d4356e813068943b8bc97cfbddbd4fb0289eef))
* use correct parameter for openInWebView in definitions.ts ([94e36cd](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/94e36cd000d74b486d7f7c02e38edf5176b0d882))


### Features

* add documentation for isSchemeValid function ([2f39e9e](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/2f39e9eb1e4143d8ec96a8ba4075a5bab5a2100e))
* add external browser options to sample app ([6f621f6](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/6f621f6f75c1ff304d06c6426d51e2f7e32ca7d5))
* add webview customizations ([9ba1d27](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/9ba1d27ec6212f31f2bde39d47d14d4e5fbe6a5f))
* **android:** implement open with external browser ([150404b](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/150404bf0c232ead5da6a37486da291343d92172))
* check if url scheme is valid before trying to open it ([119d4d0](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/119d4d01863026e022471b89c6e42a439c453ebf))
* implement browserPageLoaded and browserFinished events ([e70ab0c](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/e70ab0c708e770e3ca773d0a20c44f0b507d32ef))
* implement event listeners for CustomTabs ([00071db](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/00071db7ac5d7052a61c3a11e78ab8df6bf64dbb))
* implement openInWebView for Android ([70ad5e5](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/70ad5e50ad18a144238d5e13c4022f61ba79915d))
* **ios:** add openInExternalBrowser ([#1](https://github.com/ionic-team/capacitor-os-inappbrowser/issues/1)) ([17a7c59](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/17a7c594c5d8fb61027a9ebe1955499a0edbf683))
* **ios:** add openInSystemBrowser ([#3](https://github.com/ionic-team/capacitor-os-inappbrowser/issues/3)) ([fa5b065](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/fa5b0653bb38648a14165ac996852cefe99ec4ca))
* **ios:** add openinwebview ([#5](https://github.com/ionic-team/capacitor-os-inappbrowser/issues/5)) ([1fc3485](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/1fc3485fa3571f9152040a73672d98120be4626a))
* **ios:** close ([#8](https://github.com/ionic-team/capacitor-os-inappbrowser/issues/8)) ([075cb45](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/075cb4574d7a44cfd66ac6602193fa579f98b67f))
* **ios:** fix error code and messages ([#18](https://github.com/ionic-team/capacitor-os-inappbrowser/issues/18)) ([2508dec](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/2508decd90dab0ebd9381992ed15295ac53669c5))
* **ios:** webview error page ([0677a20](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/0677a20680cc49d7a19cb9212ff94cfed3c1782e))
* update android lib ([816866c](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/816866c489929fba83e623d57ae547a33bf6723e))
* update capacitor bridge with new version of OSInAppBrowserLib-Android ([65a1e1a](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/65a1e1ac299e9455a685e2b83d15afbd9b3fecab))
* update dependency to OSInAppBrowserLib-Android library ([503eb86](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/503eb86a300da008620fa93722b8524249794622))
* update xcframework ([b4d26c8](https://github.com/ionic-team/capacitor-os-inappbrowser/commit/b4d26c84b3697c1cbfb62809e1a8cee0c394664d))
