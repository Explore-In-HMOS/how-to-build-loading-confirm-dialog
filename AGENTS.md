# How to Build Loading Confirm Dialog

HarmonyOS smart watch codelab comparing ArkUI advanced dialogs with their DialogV2 counterparts in one workout-session scenario. A home page opens two pages: Standard (`ConfirmDialog` to end a workout, `LoadingDialog` for sync, `TipsDialog` with guidance, all through `CustomDialogController`) and Enhanced (`ConfirmDialogV2`, a progress `LoadingDialogV2`, `TipsDialogV2` and a `CustomContentDialogV2` workout summary, opened with `PromptAction.openCustomDialog`). Both pages show the same mock workout card. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model; `Navigation` driven by an `@ObservedV2` `NavigationService` |
| SDK | HarmonyOS 6.1.0(23), target and compatible (`build-profile.json5`); hvigor model 6.1.0. The README says 6.0.1(21) |
| Kits | ArkUI (advanced dialogs, DialogV2, `PromptAction`), Basic Services Kit (`BusinessError`), Ability Kit, Performance Analysis Kit |
| Permissions | None |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/NavigationPage.ets` | Only entry in `main_pages.json`; hosts `Navigation` and maps `HomePage`, `StandardPage`, `EnhancedPage` |
| `entry/src/main/ets/pages/DialogHomePage.ets` | Home with buttons to the two pages |
| `entry/src/main/ets/pages/StandardDialogsPage.ets` | `ConfirmDialog`, `LoadingDialog`, `TipsDialog` with `CustomDialogController` |
| `entry/src/main/ets/pages/EnhancedDialogsPage.ets` | DialogV2 variants, simulated sync progress, custom summary content builder |
| `entry/src/main/ets/controller/DialogController.ets` | `open` (fixed `AppSize.DIALOG_WIDTH`/`HEIGHT`), `openAuto` (content-sized, for loading), `close` |
| `entry/src/main/ets/services/NavigationService.ets` | Singleton `NavPathStack`, `Page` enum of route names |
| `entry/src/main/ets/provider/MockWorkoutProvider.ets`, `model/WorkoutSession.ets` | Shared mock workout data |
| `entry/src/main/ets/components/WorkoutSessionCard.ets` | Workout card on both pages |
| `entry/src/main/ets/theme/AppTheme.ets` | `AppColor`, `AppSize`, `AppSpacing` constants |
| `entry/src/main/ets/utils/GlobalContext.ets` | Context holder singleton |

## Gotchas

- The README's `Index.ets` does not exist; the entry page is `pages/NavigationPage`.
- Route names come from the `Page` enum; add new pages there and in the `NavigationPage` builder.
- DialogV2 components need API 18 or later.

## Build and run

1. Open the repository root in DevEco Studio 6.1.0 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
