# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Cordova plugin (`cordova-plugin-cashfree-pg`) that bridges JavaScript apps to the native Cashfree Payment Gateway SDKs on Android and iOS. Current version: **1.2.0**.

## Build Commands

### Compile TypeScript (plugin source)
The TypeScript source in `www/` must be manually compiled — there is no npm build script:
```bash
npx tsc
# Output goes to dist/CFPaymentGateway.js and dist/CFPaymentGateway.d.ts
```

### Example App (inside `example-cordova/`)
```bash
npm run build:android     # cordova build android
npm run build:ios         # cordova build ios
npm run run:android       # cordova run android
npm run run:ios           # cordova run ios
```

### Adding the plugin for testing
```bash
# From local source (active development)
cd example-cordova
cordova plugin rm cordova-plugin-cashfree-pg
cordova plugin add ../

# From a GitHub branch
cordova plugin rm cordova-plugin-cashfree-pg
cordova plugin add https://github.com/cashfree/cordova-plugin-cashfree#<branch-name>

# Re-add platform if needed after plugin changes
cordova platform rm android && cordova platform add android
```

No automated tests exist; testing is done manually via the example app.

## Architecture

### Plugin Structure
```
www/CFPaymentGateway.ts     # JS source (compiled → dist/)
dist/CFPaymentGateway.js    # Compiled output referenced by plugin.xml
src/android/CFPaymentGateway.java   # Android native bridge
src/android/CashfreePGSDK.gradle    # Android SDK dependency config
src/ios/CFPaymentGateway.swift      # iOS native bridge
plugin.xml                          # Cordova plugin manifest
```

### JS-to-Native Bridge Flow

1. Consumer calls `CFPaymentGatewayService.setCallback({ onVerify, onError })` once
2. Consumer calls a payment method (e.g. `doDropPayment(obj)`)
3. JS validates the input object, then calls `cordova.exec("CFPaymentGateway", "<action>", [JSON.stringify(payment), version])`
4. Native layer parses JSON → Cashfree SDK objects → initiates payment
5. Native SDK result triggers either `onVerify(orderID)` or `onError({ status, message, code, type, orderID })`

### Supported Payment Actions

| JS Method | Native Action | Description |
|---|---|---|
| `doDropPayment()` | `doDropPayment` | Full drop-in UI (deprecated) |
| `doWebCheckoutPayment()` | `doWebCheckoutPayment` | Hosted web checkout |
| `doUPIPayment()` | `doUPIPayment` | UPI intent-based |
| `doSubscriptionPayment()` | `doSubscriptionPayment` | Recurring subscriptions |

### Native SDK Versions
- **Android:** Cashfree PG API `2.8.1` (via `CashfreePGSDK.gradle`)
- **iOS:** CashfreePG `~2.5.3` (via CocoaPods)

### Platform String Convention
Both native layers embed a platform/version identifier into each payment object for Cashfree telemetry.

Android uses a single pattern for all methods:
- `cordova-d-{version}-xx-m-s-x-a-{androidVersion}`

iOS platform strings vary by payment method:
| Method | Platform string |
|---|---|
| `doDropPayment` | `icor-d-{version}-xx-m-s-x-i-{iOSVersion}` |
| `doUPIPayment` | `icor-i-{version}-xx-m-s-x-i-{iOSVersion}` |
| `doWebCheckoutPayment` | `icor-c-{version}-xx-m-s-x-i-{iOSVersion}` |
| `doSubscriptionPayment` | `icor-s-{version}-xx-m-s-x-i-{iOSVersion}` |

The plugin version string (`1.2.0`) is hardcoded in `www/CFPaymentGateway.ts` and passed to native on every call — update it when releasing a new version.

### iOS-Specific Notes
- Swift support is built into `cordova-ios` 8.x — `cordova-plugin-add-swift-support` is no longer required and has been removed
- Minimum iOS deployment target: **13.0**
- `LSApplicationQueriesSchemes` registered in `plugin.xml` for UPI app intents: `phonepe`, `tez`, `paytmmp`, `bhim`, `upi`, `amazonpay`, `credpay`, `navipay`, `mobikwik`, `myairtel`, `popclubapp`, `super`, `kiwi`, `simplypayupi`, `whatsapp-consumer`
- CocoaPods managed; run `pod install` inside the Xcode project if needed
- `doUPIPayment` on iOS uses `CFDropCheckoutPayment` (same as drop) but hardcodes the component to `["upi"]` only — it does **not** use a dedicated UPI SDK type
- Subscription uses `CFPaymentGatewayService.getInstance().startSubscription()`, not `doPayment()`

### Android-Specific Notes
- `CashfreePGSDK.gradle` is injected into the app's build via `plugin.xml` `<framework>` tag
- minSdkVersion: 23, targetSdkVersion/compileSdkVersion: **36** (Android 16)
- AndroidX required (`AndroidXEnabled: true`)
- Drop/Web/UPI use `DropPaymentParser` helpers; Subscription parses JSON manually via `CFSubscriptionSession.CFSubscriptionSessionBuilder`
- Subscription registers its callback separately (`setSubscriptionCheckoutCallback`) inside `startSubscriptionPayment()`, whereas all other methods share the callback set via `setCallback` → `setCheckoutCallback`

## Key Files to Know

- [plugin.xml](plugin.xml) — Authoritative manifest; defines platform dependencies, file mappings, and config injections
- [www/CFPaymentGateway.ts](www/CFPaymentGateway.ts) — All JS validation logic and API surface; edit this, then recompile to `dist/`
- [src/android/CFPaymentGateway.java](src/android/CFPaymentGateway.java) — Android `execute()` dispatcher and callback handler
- [src/ios/CFPaymentGateway.swift](src/ios/CFPaymentGateway.swift) — iOS command handlers and `CFResponseDelegate` implementation
- [example-cordova/config.xml](example-cordova/config.xml) — Example app platform config

## Releasing a new version

Bump these together:

1. `src/android/CashfreePGSDK.gradle` — `com.cashfree.pg:api:<version>`
2. `plugin.xml` — `<pod name="CashfreePG" spec="~>x.y.z"/>` **and** the plugin `version`. `~>2.4.0` only allows 2.4.x, so the pod constraint must be raised for every minor SDK bump.
3. `package.json` — `version`
4. `www/CFPaymentGateway.ts` — `const version`, then rebuild `dist/` (see Build Commands; `dist/` and `package-lock.json` are gitignored)
5. This file and the Compatibility table in `README.md`

Then build the example app on both platforms and run Create Order, Web Checkout and UPI before tagging. The iOS SDK is CocoaPods only (no SPM yet).

`cashfree-pg-api-contract` (npm dependency) is versioned separately. Only bump it together with native support for what it adds — 2.2.0 adds `CFPPIWallet`/`CFPPIWalletPayment`, which this plugin does not handle natively, so it stays on 2.1.1.

## Build gotchas

- `npx tsc` fails locally with `Cannot find name 'module'` unless `@types/node` is installed; install it (or point `--typeRoots` at one) before compiling.
- `example-cordova/node_modules/cordova-plugin-cashfree-pg` is a symlink to the repo root, so `cordova plugin add ../` fails with "Cannot copy ... to a subdirectory of itself". Remove and re-add the platform instead (`rm -rf platforms/ios && cordova platform add ios`); it installs the plugin through the symlink. A stale `platforms/<os>/pods.json` keeps the old pod version otherwise.
- Xcode 27: see "Building with Xcode 27" in `example-cordova/README.md` (iOS deployment target 15, Pods target override, `cordova-plugin-advanced-http` header fixes).
- On a device that already has an app with `com.cashfree.pg.demoapp`, `cordova run android` fails with `INSTALL_FAILED_VERSION_DOWNGRADE`; use `adb install -r -d <apk>`.
- On Android, `adb shell input tap` can drive the sample for testing. The buttons shift down after Create Order, so re-screenshot before tapping.
