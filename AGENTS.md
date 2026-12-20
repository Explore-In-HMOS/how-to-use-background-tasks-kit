# How to use Background Tasks Kit?

HarmonyOS smart watch codelab for deferred tasks with Work Scheduler. The UI is a two-page `Swiper` weather forecast (Today and Tomorrow, each with five two-hour slots and rawfile icons). When the app goes to the background, `EntryAbility` schedules a deferred task through `workScheduler.startWork`; the `WeatherWorker` (`WorkSchedulerExtensionAbility`) then "fetches" a forecast from a mock service and logs it. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, state management V1 (`@State`, `@Prop`, `@Observed`) |
| SDK | HarmonyOS 5.1.0(18), compatible (`build-profile.json5`; no `targetSdkVersion`); hvigor model 5.1.0 |
| Kits | Background Tasks Kit (`workScheduler`, `WorkSchedulerExtensionAbility` from `@ohos.WorkSchedulerExtensionAbility`), Basic Services Kit, Performance Analysis Kit (`hilog`) |
| Permissions | None |
| Extension abilities | `WeatherWorker` (`type: workScheduler`), `EntryBackupAbility` |
| Bundle | `com.hmosdemos.wearable.how_to_use_background_tasks_kit` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | `Swiper` with two `WeatherPage`s fed by `WeatherViewModel` |
| `entry/src/main/ets/components/WeatherPage.ets` | Day title, big icon, two rows of hourly slots |
| `entry/src/main/ets/viewmodel/WeatherViewModel.ets` | Hard-coded forecasts shown in the UI |
| `entry/src/main/ets/models/WeatherModels.ets` | `WeatherTypes` enum and `IForecast` |
| `entry/src/main/ets/task/TaskManager.ets` | `WeatherTaskManager`: `startWeatherSyncTask`, `stopWeatherSyncTask`, `queryTasks` (logs `obtainAllWorks`) |
| `entry/src/main/ets/weatherworker/WeatherWorker.ets` | `onWorkStart` calls `WeatherService.fetchForecast()` and logs the count |
| `entry/src/main/ets/data/service/WeatherService.ets` | Mock forecast, resolved after 1 s |
| `entry/src/main/ets/entryability/EntryAbility.ets` | `onCreate` queries tasks, `onBackground` starts the sync task |
| `entry/src/main/resources/rawfile/` | Weather icons (`sunny`, `partially_cloudy`, `cloudy`, `rainy`, `snowy`) |

## How the deferred task works

- `WorkInfo` names the target by `bundleName` and `abilityName`. `WeatherTaskManager.bundleName` is `com.dtse.simple_weather`, not this app's bundle name; set it to the `bundleName` in `AppScope/app.json5` or `startWork` will not reach `WeatherWorker`.
- `WeatherWorker` is declared twice in `module.json5`: as a UIAbility in `abilities` and as the `workScheduler` extension. Only the extension entry is needed.
- `repeatCycleTime: 2` is in milliseconds and is set without `isRepeat`; the system enforces a much longer minimum cycle. Use real values when testing repetition.
- The worker's result is only logged; the UI always shows the view model's static data. Persist the result (for example Preferences) to show it.
- Deferred tasks run when the system decides (battery, idle state); check `hilog` tags `WeatherTaskManager` and `WeatherWorker`.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator, then send the app to the background. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
