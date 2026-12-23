# Changelog

All notable changes to WiroKit are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## 0.2.0 - 2026-12-23

- `WiroTask.chargedCost` is new: what your wallet paid for a run, `0` for a
  free, failed or cancelled one. It is `nil` until the charge is booked, a
  second or two after the run ends. `totalCost` is the list price.
- `WiroModel.discount` is new: the percent that comes off the list prices in
  `dynamicPrice`, `approximateCost` and `cps`. `100` means a run is free.
- The default, minimum, maximum and step of a model parameter and the labels of
  its options are now filled in. They were always empty. `schema.validate` now
  also reports a number outside the model's limits.
- Breaking: `Wiro.gptImage2` and `WiroGptImage2Request` are replaced by
  `Wiro.gptImage26Sunburst` and `WiroGptImage26SunburstRequest`, which run
  `openai/gpt-image-2-6-sunburst`. OpenAI retires `gpt-image-2` on
  2027-02-10. The `WiroGptImage2*` option enums are renamed to
  `WiroGptImage26Sunburst*`.
- The new request adds the `xhigh` and `max` quality tiers, a `transparent`
  background, `complexity` (`WiroGptImage26SunburstComplexity`) and
  `inputImageMarkups`. The server's default output format is now JPEG.
- Breaking: the typed `Wiro.sora2Pro` / `WiroSora2ProRequest` binding and
  the `WiroSora2ProResolution` and `WiroSora2ProRatio` enums are removed
  because `openai/sora-2-pro` is not in the public Wiro AI catalog. The
  README schema sample now reads `google/veo3-1`.
- `WiroModel.dynamicPrice` reads `dynamicprice` as JSON text from both
  `Tool/List` and `Tool/Detail`.

## 0.1.0 - 2026-08-17

Initial public Swift 6 SDK for iOS 17+.

- Typed request factories for popular image, video, and audio models,
  plus `Wiro.model(_:parameters:)` for any other slug
- Model search, explore, and schema validation
- `run` / `subscribe` / `subscribeStream` task lifecycle APIs
- Automatic file uploads for device-local `WiroFileInput` values
- Polling and WebSocket task tracking, with polling fallback
- Task cancel and kill against the live Wiro API
- Retry with exponential backoff, timeouts, and structured logging
- API key, HMAC signature, and proxy authentication
- Zero third-party dependencies (Foundation, URLSession, CryptoKit)
