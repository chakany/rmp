# RMP Codebase Analysis Report

## 1. Project Purpose & Overview

**RMP (Rust MultiPlatform)** is a framework and proof-of-concept demonstrating how to build fully working multi-platform applications from a single Rust codebase. The core thesis is:

> Maximally shared Rust business logic combined with thin native UI layers across iOS (SwiftUI), Android (Jetpack Compose), and Desktop (iced) is a sustainable and correct approach to multi-platform development.

The repository contains three main components:

1. **Architecture Bible** (`rmp-architecture-bible.md`) — 2,654 lines of comprehensive guidance on philosophy, patterns, build pipelines, and platform integration.
2. **RMP CLI** (`crates/rmp-cli/`) — A scaffolding tool that generates new RMP projects with all platforms wired up from a single command.
3. **Hello Chat Example** (`examples/hello-chat/`) — A working chat application demonstrating the architecture across iOS, Android, and Desktop.

---

## 2. Tech Stack & Dependencies

### Core
| Technology | Role |
|---|---|
| **Rust** | All business logic; the single source of truth |
| **UniFFI** (v0.31.x) | Generates Swift/Kotlin FFI bindings from Rust proc-macros |
| **flume** | Lock-free multi-producer/multi-consumer channels |
| **Tokio** | Async runtime for network/timer I/O |
| **SQLite/SQLCipher** | Persistence (encrypted and unencrypted) |
| **serde/serde_json** | Serialization |

### Platform-Specific
| Platform | UI Framework | Notes |
|---|---|---|
| **iOS** | SwiftUI + `@Observable` (Swift 5.9+) | XcodeGen for project generation |
| **Android** | Jetpack Compose + Material 3 | JNA for UniFFI bindings, Gradle build |
| **Desktop** | iced v0.14 (Rust-native) | Direct Rust dep, no FFI overhead |

### Build & Tooling
- **Cargo** — Rust package manager
- **just** — Command runner for multi-step build pipelines
- **Nix Flakes** — Reproducible dev environment (optional but recommended)
- **cargo-ndk** — Android Rust cross-compilation
- **Xcode** — iOS builds (macOS only)

---

## 3. Directory Structure

```
rmp/
├── rmp-architecture-bible.md       # The 2,654-line framework guide
├── crates/
│   └── rmp-cli/                    # The scaffolding CLI tool
│       └── src/
│           ├── main.rs             # Entry point
│           ├── cli.rs              # Clap CLI definitions + error types
│           ├── config.rs           # rmp.toml parsing
│           ├── doctor.rs           # Toolchain health checks
│           ├── init.rs             # Project scaffolding (59KB - largest file)
│           ├── bindings.rs         # UniFFI binding generation (32KB)
│           ├── run.rs              # Build, install, launch apps (33KB)
│           ├── devices.rs          # iOS/Android device discovery
│           └── util.rs             # Shared utilities
└── examples/
    └── hello-chat/                 # Working example: a chat app
        ├── rmp.toml                # Project configuration
        ├── justfile                # Build orchestration (113 lines)
        ├── flake.nix               # Nix dev environment (138 lines)
        ├── rust/src/lib.rs         # All Rust core code (~410 lines)
        ├── uniffi-bindgen/         # Standalone binding generator binary
        ├── ios/                    # SwiftUI app
        │   ├── Sources/App.swift
        │   ├── Sources/AppManager.swift
        │   ├── Sources/ContentView.swift
        │   └── Bindings/           # UniFFI-generated Swift (checked in)
        ├── android/app/src/main/
        │   └── java/com/example/hellochat/
        │       ├── MainActivity.kt
        │       ├── AppManager.kt
        │       └── rust/hello_chat_core.kt  # UniFFI-generated Kotlin
        └── desktop/iced/src/main.rs         # ~300 lines of iced code
```

---

## 4. Architecture: The Elm Pattern

Every layer of the stack — Rust core, iOS, Android, Desktop — follows the **Elm Architecture (TEA)**:

```
        ┌──────────────────────────────┐
        │  Model (AppState)            │
        │  Single source of truth      │
        │  Monotonic revision counter  │
        └──────────────────────────────┘
               ▲              │
  dispatch()   │              │ re-render
  (action)     │              ▼
        ┌──────────────────────────────┐
        │  View Layer                  │
        │  Pure render of Model        │
        │  SwiftUI / Compose / iced    │
        └──────────────────────────────┘
```

---

## 5. The Rust Core

All business logic lives in `rust/src/lib.rs`. Nothing is duplicated in native layers.

### State

```rust
struct AppState {
    rev: u64,                               // Monotonically incrementing revision
    router: Router,                         // Navigation: screen_stack Vec<Screen>
    conversations: Vec<Conversation>,       // Conversation summaries
    current_conversation: Option<ConversationDetail>, // Active chat
    compose_text: String,                   // Input buffer
    toast: Option<String>,                  // Transient notification
}
```

### Actions (User Intent)

```rust
enum AppAction {
    PushScreen { screen: Screen },
    PopScreen,
    UpdateScreenStack { stack: Vec<Screen> },  // Platform-driven (swipe back)
    OpenConversation { conversation_id: String },
    SendMessage { conversation_id: String, content: String },
    UpdateComposeText { text: String },
    ClearToast,
}
```

### Updates (Outbound to Platforms)

```rust
enum AppUpdate {
    FullState(AppState),  // Complete snapshot on every change
}
```

### The Actor Thread

The Rust core runs a single OS thread that owns all mutable state. Communication is via a `flume` channel:

```
Platform → dispatch(AppAction) → [flume channel] → Actor Thread
                                                        │
                                              mutate AppState
                                              rev += 1
                                                        │
                                          ┌─────────────┴──────────────┐
                                          │                            │
                               Arc<RwLock<AppState>>     update_tx.send(FullState)
                               (sync reads via state())               │
                                                         Listener Thread
                                                                  │
                                                    reconciler.reconcile(update)
                                                                  │
                                                         Platform main thread
                                                                  │
                                                           state = newState
                                                                  │
                                                            UI re-renders
```

No concurrent mutation, no locks in the hot path, no data races.

---

## 6. The FFI Boundary (UniFFI)

UniFFI generates Swift and Kotlin bindings from Rust types annotated with proc-macros.

### Type Mapping

| Rust | Swift | Kotlin |
|---|---|---|
| `#[derive(uniffi::Record)] struct` | `struct` | `data class` |
| `#[derive(uniffi::Enum)] enum` | `enum` | `sealed class` |
| `Vec<T>` | `[T]` | `List<T>` |
| `Option<T>` | `T?` | `T?` |
| `String` | `String` | `String` |

### Entry Point

```rust
#[uniffi::export]
impl FfiApp {
    #[uniffi::constructor]
    pub fn new(data_dir: String) -> Arc<Self>  // Spawn actor thread

    pub fn state() -> AppState                  // Synchronous snapshot read
    pub fn dispatch(action: AppAction)          // Fire-and-forget
    pub fn listen_for_updates(reconciler: Box<dyn AppReconciler>)
}

#[uniffi::export(callback_interface)]
pub trait AppReconciler: Send + Sync {
    fn reconcile(&self, update: AppUpdate);     // Called on background thread
}
```

Desktop skips FFI entirely — it imports the core crate directly as a Rust dependency.

---

## 7. Platform Layers

### iOS (SwiftUI)

`AppManager.swift` is the bridge:
- Creates `FfiApp` on init
- Implements `AppReconciler` protocol
- Stores `AppState` with `@Observable` (auto-triggers SwiftUI re-renders)
- Receives updates on background thread → dispatches to `@MainActor`
- Guards against stale updates via `rev` comparison

Navigation is driven by Rust's `Router.screenStack`, bound to SwiftUI's `NavigationStack`. Swipe-back gestures dispatch `UpdateScreenStack` back to Rust to keep both in sync.

### Android (Jetpack Compose)

`AppManager.kt` follows the same bridge pattern:
- Singleton with synchronized init
- `state` is a `mutableStateOf(AppState)` — Compose recomposes automatically on mutation
- Background thread receives updates → `Handler(Looper.getMainLooper()).post { state = newState }`
- UniFFI generates Kotlin bindings using JNA; `.so` files in `jniLibs/` are loaded at runtime
- `BackHandler` intercepts system back and dispatches `UpdateScreenStack` to Rust

### Desktop (iced)

`desktop/iced/src/main.rs` implements two nested Elm loops:

```
Outer loop (iced):  update(msg) + view(state) + subscription()
                         │
Inner loop (Rust core): actor thread receiving AppAction
```

A `Subscription` polls the `flume::Receiver` for updates and emits `Message::CoreUpdated`, triggering re-render. Local UI state (e.g., the compose input) lives in the iced `App` struct; all business state comes from Rust.

---

## 8. The RMP CLI

The `rmp` command scaffolds complete RMP projects:

```bash
rmp init my-app --org com.example --ios --android --iced --flake
```

| Subcommand | Description |
|---|---|
| `rmp init` | Scaffold new project from templates |
| `rmp doctor` | Check prerequisites (Rust, Xcode, NDK, etc.) |
| `rmp bindings all\|swift\|kotlin` | (Re)generate UniFFI bindings |
| `rmp run ios\|android\|iced` | Full build + launch on device/emulator |
| `rmp devices list` | Discover available simulators/emulators |
| `rmp devices start ios\|android` | Boot a simulator/emulator |

The largest module is `init.rs` (59KB), which contains template generation for every platform scaffolding file.

---

## 9. Build System

The `justfile` orchestrates multi-step platform builds:

**iOS pipeline (5 sequential steps):**
1. Build host binary (uniffi-bindgen needs it)
2. Generate Swift bindings
3. Cross-compile for device + simulator (with Xcode toolchain)
4. Package as `.xcframework`
5. Generate Xcode project + build

**Android pipeline (4 sequential steps):**
1. Build host binary
2. Generate Kotlin bindings
3. Cross-compile for `arm64-v8a`, `armeabi-v7a`, `x86_64` (via `cargo-ndk`)
4. Assemble APK via Gradle

**Key build challenges documented in the Architecture Bible:**
- Nix sets `SDKROOT`, `CC`, `CXX` env vars that break iOS cross-compilation — resolved with `env -u` to strip them and force the Xcode toolchain.
- Three wrapper scripts in `tools/` handle Xcode integration correctly.
- Android SDK path auto-written to `android/local.properties` in the Nix shell hook.

The Nix flake pins the full toolchain: Rust with 6 cross-compilation targets, Android SDK (API 34-35) + NDK 28.2.13676358, JDK 17, Gradle, just, and xcodegen.

---

## 10. Key Design Principles

| Principle | Implementation |
|---|---|
| **Single source of truth** | One `AppState` struct in Rust; never duplicated on platforms |
| **Unidirectional data flow** | User → Action → Rust → State Update → UI render |
| **Fire-and-forget dispatch** | `dispatch()` never blocks; results arrive as state changes |
| **Revision-based stale guards** | Monotonic `rev` field rejects out-of-order updates |
| **No business logic in UI** | All formatting, validation, rules live in Rust |
| **Callback interface for updates** | `AppReconciler` trait keeps platform bridging decoupled |
| **No FFI for desktop** | Direct Rust dependency eliminates serialization overhead |
| **Actor model** | Single thread owns state; no locks in hot path |

---

## 11. Testing Strategy

Because all business logic is in Rust:

- **Unit tests** run with `cargo test` — no simulators or devices needed
- Tests feed `AppAction` values and assert resulting `AppState` changes
- Functions are pure and deterministic, enabling fast CI feedback
- Platform integration tests (XCTest, JUnit) mock `FfiApp` at the FFI boundary
- iced has built-in testing utilities for the desktop layer

---

## Summary

RMP is a rigorous framework for multi-platform Rust development. Its central insight is that when business logic is centralized in Rust and platforms are reduced to thin UI layers, multi-platform apps become sustainable, testable, and maintainable. The Elm Architecture provides a predictable state management model at every layer of the stack. UniFFI handles the FFI boundary with minimal boilerplate, and the Nix + just toolchain makes reproducible cross-platform builds achievable from a single repository.
