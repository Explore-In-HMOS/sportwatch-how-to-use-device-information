# How to Get Device Information By Using @system.device

SportWatch codelab for the `@system.device` module. One page with an "About Device" button that shows brand, model, manufacturer, device type, API version, language and region; the same button hides them again. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | SportWatch, `deviceType: ["liteWearable"]` in `config.json` |
| Language | JavaScript with HML and CSS (lite JS framework, FA model). Not ArkTS: there is no `.ets` code and no `module.json5` |
| SDK | HarmonyOS, compatible 5.1.0(18), no target set (`build-profile.json5`) |
| System modules | `@system.device`: `getInfo` |
| Permissions | None |
| Supported devices (README) | Huawei Watch GT 4/5/6, GT 4/5 Pro, Watch Fit 3/4, Watch D2, Watch Ultimate |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/config.json` | Bundle name, device type, ability, page list |
| `entry/src/main/js/MainAbility/pages/index/index.js` | Calls `Device.getInfo` and builds `combinedResult` |
| `entry/src/main/js/MainAbility/pages/index/index.hml`, `index.css` | Info text and toggle button |
| `entry/src/main/js/MainAbility/i18n/` | Default template strings (`hello`, `world`); no page uses them |

## Build and run

1. Open the repository root in DevEco Studio 5.1.0 or later and let it sync.
2. `signingConfigs` in `build-profile.json5` is empty. Set up signing in DevEco Studio before installing on a watch: [Run on a SportWatch](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#6-run-on-a-sportwatch).
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Real device values need a physical SportWatch; the Previewer and the emulator do not have them.

## Conventions

- To show another field, add it to `combinedResult` in `index.js` and to the text in `index.hml`.
- Each tap calls `getInfo`, also when hiding. `buttonActive` changes only on success; the error text goes to `deviceResult`, which the page does not show.
- Lite JS only: no `@kit.*` imports and no ArkUI components. Use `@system.*` modules for device features.
- Write "SportWatch" in this repo, not "Lite Wearable". Keep `liteWearable` in `config.json` and `lite_wearable` in the bundle name: they are identifiers.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS".
- The first line of `README.md` is the catalog index note; keep it first.
- Titles of how-to repos use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) 2025 Explore-In-HMOS`.
