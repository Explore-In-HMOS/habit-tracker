# Habit Tracker

Smart wearable (HarmonyOS watch) ritual tracker. The home page shows progress rings for three periods (Morning, Afternoon, Evening); each period holds habits of three types: normal (tap Done), breathing (countdown with a vibration every 4 seconds) and steps (completed automatically when the pedometer reaches the target). Users can add habits per period; everything is stored in a relational database. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with `NavPathStack` and a builder map in `Index.ets`; state with `@ObservedV2`/`@Trace` |
| SDK | HarmonyOS 5.1.0(18), target and compatible (`build-profile.json5`) |
| Kits | ArkData (`relationalStore`), Sensor Service Kit (`sensor` PEDOMETER, `vibrator`), Ability Kit, ArkUI (`window` keep screen on), Core File Kit (backup ability), Performance Analysis Kit |
| Permissions | `ohos.permission.ACTIVITY_MOTION` (user grant, requested in `EntryAbility`), `ohos.permission.VIBRATE` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | `Navigation` root, routes `HomePage`, `Period`, `AddHabit`; keeps the screen on |
| `entry/src/main/ets/pages/HomePage.ets` | Progress rings and period cards |
| `entry/src/main/ets/pages/Period.ets` | Habit execution per type: Done button, breathing timer with haptics, step counter |
| `entry/src/main/ets/pages/AddHabitPage.ets` | Form for a new habit (period, type, target) |
| `entry/src/main/ets/core/services/PeriodService.ets` | Singleton: loads periods, seeds default habits on first run, toggles completion, adds habits |
| `entry/src/main/ets/core/services/DatabaseService.ets` | RDB `HabitTracker.db`, table `habit` (period_id, title, time, color, completed, type, target_value) |
| `entry/src/main/ets/core/services/SensorTrackingService.ets` | Pedometer subscription; auto-completes `steps` habits |
| `entry/src/main/ets/core/models/` | `HabitModel` (`HabitType`: normal, breathing, steps), `PeriodModel` (computed progress) |
| `entry/src/main/ets/core/stores/PeriodStore.ets` | Legacy store, not imported anywhere |
| `entry/src/main/ets/entryability/EntryAbility.ets` | Initializes the database, requests the permission, starts step tracking |

## Data model notes

- Periods are fixed in code (ids 1 to 3); only habits live in the database.
- `completed` is stored per habit and never resets, so there is no daily cycle.
- The pedometer reports the sensor's cumulative step count, not today's steps; `steps` targets compare against that value.
- The README directory tree names `RitualModel.ets` and `AddRitualPage.ets`; the real files are `HabitModel.ets` and `AddHabitPage.ets`.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Step and vibration features need a physical watch. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Call `sensor.off` for every `sensor.on` (`SensorTrackingService.stopTracking` runs in `onDestroy`) and clear the breathing interval when leaving `Period`.
- UI strings live in `resources/base/element/string.json`, including the default habit names.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
