# Plugchoice Mobile SDK

The iOS (`ios/`), Android (`android/`) and React Native (`react-native/`) SDK. **This repository is
public**: no internal names, plans, links or decisions in code, commits or pull requests.

## Commands

```sh
xcodebuild -scheme PlugchoiceSDK -destination "id=<simulator>" test
cd android && ./gradlew :plugchoice:testDebugUnitTest :plugchoice:lintDebug
cd react-native && pnpm typecheck && pnpm test
```

Run the platform you changed; CI runs all three.

## Rules

- `bridge/PROTOCOL.md` is the contract between the hosted page and the shells. Change it first, then
  every platform it touches in the same pull request.
- The shells know no charger brand, device type or flow: those ship with the page, so that a new brand
  never needs an SDK release.
- Apps in stores keep old versions for years. A new method or behaviour gets a new capability;
  `bridgeVersion` goes up only when an existing method changes incompatibly.
- Only `https://connect.plugchoice.com` may use the bridge, except the debug override in debug builds.
- The React Native package carries copies of the native SDKs (`pnpm pack` makes them): change `ios/` and
  `android/`, never the copies.

## Commits

Conventional commits; CI rejects anything else. release-please keeps the release pull request.
