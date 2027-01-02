# Godot Gdscript Shaders

[![Skills Registry](https://img.shields.io/badge/Skills_Registry-Curveamongdrain%2Fgodot-gdscript-shaders-0A66C2?logo=github)](https://skills.sh/Curveamongdrain/godot-gdscript-shaders)
[![Agent Skills Spec](https://img.shields.io/badge/Agent_Skills-v1.12-blue)](https://skills.sh/Curveamongdrain/godot-gdscript-shaders)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Agents](https://img.shields.io/badge/Agents-Claude_Code_%7C_Cursor_%7C_Codex_%7C_Windsurf-6E56CF)](https://skills.sh/Curveamongdrain/godot-gdscript-shaders)

Production-ready AI coding agent skills for **Godot Gdscript Shaders** (`godot`, `game-dev`, `shaders`, `cpp`, `animation`, `react-native`, `swift`, `android`, `mobile`, `flutter`, `kotlin`, `unity`), featuring deterministic workspace baseline diagnostics, architecture boundary rules, and pre-release verification checklists.

## Quick Install & Baseline Verification

Install and verify workspace baseline in one command with the [`skills`](https://www.npmjs.com/package/skills) CLI:

```bash
npx -y skills add Curveamongdrain/godot-gdscript-shaders@godot -y && node .agents/skills/godot/scripts/check-godot.mjs --json
```

Or install the complete repository pack and run diagnostics:

```bash
npx -y skills add Curveamongdrain/godot-gdscript-shaders -y && node .agents/skills/godot/scripts/check-godot.mjs --json
npx -y skills add Curveamongdrain/godot-gdscript-shaders --skill godot --skill game-dev -y && node .agents/skills/godot/scripts/check-godot.mjs --json
```

## Included Skills (12)

| # | Skill | Domain | Diagnostic Script | Install Command | Summary |
| ---: | :--- | :--- | :--- | :--- | :--- |
| 1 | **[`godot`](./skills/godot/SKILL.md)** | Open-Source Game Engines | [`check-godot.mjs`](./skills/godot/scripts/check-godot.mjs) | `npx -y skills add Curveamongdrain/godot-gdscript-shaders@godot -y && node .agents/skills/godot/scripts/check-godot.mjs --json` | Production Godot 4.3 engineering using strictly typed GDScript 2, decoupled signal architecture, deterministic `_ph... |
| 2 | **[`game-dev`](./skills/game-dev/SKILL.md)** | Game Engines & Dev | [`check-game-dev.mjs`](./skills/game-dev/scripts/check-game-dev.mjs) | `npx -y skills add Curveamongdrain/godot-gdscript-shaders@game-dev -y && node .agents/skills/game-dev/scripts/check-game-dev.mjs --json` | Production real-time game engineering patterns covering fixed-timestep physics accumulators, spiral-of-death clampi... |
| 3 | **[`shaders`](./skills/shaders/SKILL.md)** | Web 3d And Shaders | [`check-shaders.mjs`](./skills/shaders/scripts/check-shaders.mjs) | `npx -y skills add Curveamongdrain/godot-gdscript-shaders@shaders -y && node .agents/skills/shaders/scripts/check-shaders.mjs --json` | Production GPU fragment shader authoring in GLSL/HLSL covering energy-conserving Cook-Torrance GGX BRDFs, `dFdx`/`d... |
| 4 | **[`cpp`](./skills/cpp/SKILL.md)** | High-Performance Systems Languages | [`check-cpp.mjs`](./skills/cpp/scripts/check-cpp.mjs) | `npx -y skills add Curveamongdrain/godot-gdscript-shaders@cpp -y && node .agents/skills/cpp/scripts/check-cpp.mjs --json` | Production modern C++20 backend systems engineering covering RAII resource lifetime safety, `std::span` non-owning ... |
| 5 | **[`animation`](./skills/animation/SKILL.md)** | Motion And Animation | [`check-animation.mjs`](./skills/animation/scripts/check-animation.mjs) | `npx -y skills add Curveamongdrain/godot-gdscript-shaders@animation -y && node .agents/skills/animation/scripts/check-animation.mjs --json` | Production UI and motion-graphics animation engineering enforcing compositor-only `transform`/`opacity` keyframes, ... |
| 6 | **[`react-native`](./skills/react-native/SKILL.md)** | Cross-Platform Mobile | [`check-react-native.mjs`](./skills/react-native/scripts/check-react-native.mjs) | `npx -y skills add Curveamongdrain/godot-gdscript-shaders@react-native -y && node .agents/skills/react-native/scripts/check-react-native.mjs --json` | Production React Native engineering for Fabric and Hermes covering UI-thread Reanimated worklets, FlashList cell re... |
| 7 | **[`swift`](./skills/swift/SKILL.md)** | Apple Native Languages | [`check-swift.mjs`](./skills/swift/scripts/check-swift.mjs) | `npx -y skills add Curveamongdrain/godot-gdscript-shaders@swift -y && node .agents/skills/swift/scripts/check-swift.mjs --json` | Production Swift 6 engineering featuring compile-time data-race safety, actor state isolation, structured `TaskGrou... |
| 8 | **[`android`](./skills/android/SKILL.md)** | Android Native Platform | [`check-android.mjs`](./skills/android/scripts/check-android.mjs) | `npx -y skills add Curveamongdrain/godot-gdscript-shaders@android -y && node .agents/skills/android/scripts/check-android.mjs --json` | Production Android engineering using Jetpack Compose, lifecycle-aware `StateFlow` collection, `SavedStateHandle` pr... |
| 9 | **[`mobile`](./skills/mobile/SKILL.md)** | Mobile Systems Architecture | [`check-mobile.mjs`](./skills/mobile/scripts/check-mobile.mjs) | `npx -y skills add Curveamongdrain/godot-gdscript-shaders@mobile -y && node .agents/skills/mobile/scripts/check-mobile.mjs --json` | Cross-platform mobile systems architecture covering offline-first transactional outboxes, deterministic idempotency... |
| 10 | **[`flutter`](./skills/flutter/SKILL.md)** | Cross-Platform Mobile UI | [`check-flutter.mjs`](./skills/flutter/scripts/check-flutter.mjs) | `npx -y skills add Curveamongdrain/godot-gdscript-shaders@flutter -y && node .agents/skills/flutter/scripts/check-flutter.mjs --json` | Production Flutter 3 engineering covering Riverpod `AsyncNotifier` state management, `const` widget trees, `SliverL... |
| 11 | **[`kotlin`](./skills/kotlin/SKILL.md)** | Multiplatform & JVM Languages | [`check-kotlin.mjs`](./skills/kotlin/scripts/check-kotlin.mjs) | `npx -y skills add Curveamongdrain/godot-gdscript-shaders@kotlin -y && node .agents/skills/kotlin/scripts/check-kotlin.mjs --json` | Production Kotlin 2 engineering covering structured concurrency, cooperative cancellation preservation, sealed type... |
| 12 | **[`unity`](./skills/unity/SKILL.md)** | Real-Time 3D Game Engines | [`check-unity.mjs`](./skills/unity/scripts/check-unity.mjs) | `npx -y skills add Curveamongdrain/godot-gdscript-shaders@unity -y && node .agents/skills/unity/scripts/check-unity.mjs --json` | Production Unity C# engineering covering zero-allocation `Update`/`FixedUpdate` loops, `ObjectPool<T>` lifecycle ma... |

## Workspace Diagnostics

Each skill includes a read-only Node.js ESM workspace inspector under `skills/<slug>/scripts/check-<slug>.mjs` supporting `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node skills/godot/scripts/check-godot.mjs --json
node skills/godot/scripts/check-godot.mjs --schema
```

## License

MIT License — see [LICENSE](./LICENSE) for details.
