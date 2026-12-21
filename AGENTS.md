# Parking Timer

Smart wearable (HarmonyOS watch) app with three tabs: Timer (pick hours and minutes with `Counter`, enter an hourly rate, start and stop a countdown, see the estimated and current cost), History (saved sessions with date, duration, cost and Delete) and Stats (session count, total time, total and average cost). Sessions and settings are stored locally with Preferences; starting a session also publishes a "Parking Time Over!" notification through Notification Kit. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, MVVM (`@Observed`/`@Track` view model) |
| SDK | HarmonyOS 5.1.0(18), compatible (`build-profile.json5`) |
| Kits | Notification Kit (`notificationManager`), ArkData Preferences (`@ohos.data.preferences`), Ability Kit, Performance Analysis Kit (`hilog`) |
| Permissions | `ohos.permission.KEEP_BACKGROUND_RUNNING`, `ohos.permission.PUBLISH_AGENT_REMINDER` (declared for a `FormAbility` that does not exist; no code uses either) |
| Bundle | `com.hmosdemos.wearable.parking_timer` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Single page: top bar, `Tabs` (Timer, History, Stats), `Counter` duration pickers, cost card, Start/Stop buttons, `setReminder()` notification |
| `entry/src/main/ets/viewmodels/ParkingViewModel.ets` | Timer state, 1 s `setInterval` countdown, cost calculation, history and statistics loading, toast-like error/success messages |
| `entry/src/main/ets/models/ParkingRecord.ets` | `ParkingRecord` (JSON round trip, cost = minutes / 60 x rate) and `ParkingStatistics.calculate` |
| `entry/src/main/ets/services/StorageService.ets` | Singleton over Preferences store `parking_timer_db`: keys `parking_records` (JSON array of JSON strings) and `app_settings` (default rate, currency, default `₺`) |
| `entry/src/main/resources/base/element/string.json` | App label and the permission `reason` string |

## How it works

- `Start Parking` calls `viewModel.startTimer()` and `setReminder()`. When the countdown reaches 0 or the user taps Stop, `stopTimer()` saves a record with the actual minutes elapsed and reloads history.
- The timer runs on `setInterval` in the page; it does not survive the app being killed and no background task is requested.
- The hourly rate is persisted as `defaultHourlyRate` on every change; the currency symbol comes from settings and defaults to `₺`.
- README features such as GPS location, addresses and favorite spots are not in the code.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Keep watch UI fonts small (the README promises 16 px at most) and the dark `#121212` background.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
