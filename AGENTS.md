# How To Create Card Widgets

HarmonyOS smart watch codelab that adds a 2*3 service widget (card) to the watch's cards page and keeps it in sync with the app in both directions. App and card both show three mood buttons (sad, neutral, happy). Tapping a mood in the app saves it and pushes it to every added card with `formProvider.updateForm`; tapping a mood on the card sends a `call` event to `EntryAbility`, which saves it, updates the app through `AppStorage` and vibrates for 200 ms. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model; ArkTS dynamic card (`uiSyntax: arkts`, `isDynamic: true`) |
| SDK | Target HarmonyOS 5.1.1(19), compatible 5.1.0(18) (`build-profile.json5`) |
| Kits | Form Kit (`FormExtensionAbility`, `formBindingData`, `formProvider`, `formInfo`), ArkData (`preferences`), IPC Kit (`rpc`), Sensor Service Kit (`vibrator`), Ability Kit |
| Permissions | `ohos.permission.VIBRATE` (card-triggered vibration), `ohos.permission.KEEP_BACKGROUND_RUNNING` (needed for the card's `call` event to reach the ability) |
| Third-party packages | None |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | App page; `@StorageLink('mode')`, saves the mode and updates all cards |
| `entry/src/main/ets/entryability/EntryAbility.ets` | `callee.on('changeMode')` handler for card calls; seeds `AppStorage`/`PersistentStorage` |
| `entry/src/main/ets/mymodeformability/MyModeFormAbility.ets` | Card provider: stores form ids on add/remove, returns the current mode as binding data |
| `entry/src/main/ets/mymode/pages/MyModeCard.ets` | Card UI; `@LocalStorageProp('mode')`, `postCardAction` `call` (method `changeMode`) and `router` |
| `entry/src/main/ets/model/` | `Mode` enum, `ModeData`, `ModeParcelable` (return value of the callee) |
| `entry/src/main/ets/util/ModePrefs.ets` | Preferences `mode_data`, key `mode`, default `Mode.happy` |
| `entry/src/main/ets/util/WidgetIdPrefs.ets` | Preferences `ids`: one entry per added card |
| `entry/src/main/resources/base/profile/form_config.json` | Card `MyMode`: 2*3 only, `updateEnabled: false` |

## How app and card stay in sync

- The mode lives in three places: preferences (`ModePrefs`, the source of truth), `AppStorage` key `mode` (app page), and each card's `LocalStorage` key `mode` (filled from binding data).
- App to card: `Index.changeMode` -> `ModePrefs.setMode` -> `formProvider.updateForm` for every id in `WidgetIdPrefs`.
- Card to app: `postCardAction` `call` -> `EntryAbility` callee -> `AppStorage.set` + `ModePrefs.setMode` + vibration. The card updates its own `mode` locally.
- Card ids are only added in `onAddForm` and removed in `onRemoveForm`; a reinstall leaves stale ids if the card was not removed.

## Build and run

1. Open the repository root in DevEco Studio 5.1.1 or later (target API 19).
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch, then add the "MyMode" card from the watch's cards page. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- Keep the `Mode` enum values stable: they are stored as numbers in preferences.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
