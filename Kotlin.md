# Kotlin

This document is a professional, repository-specific guide to Kotlin usage and project conventions for the `com.example.ipmedth_nfi` codebase. It is suitable for a GitHub Wiki or README. JNI/native details are intentionally excluded.

Table of contents
- [Overview](#overview)
- [Package snapshot (repo-specific)](#package-snapshot-repo-specific)
- [Kotlin language features used in this project](#kotlin-language-features-used-in-this-project)
- [Jetpack Compose + Android integration](#jetpack-compose--android-integration)
- [ViewModel & State management](#viewmodel--state-management)
- [Storage & Persistence](#storage--persistence)
- [Coroutines & Threading](#coroutines--threading)
- [Serialization and Data Models](#serialization-and-data-models)
- [Navigation & App entry points](#navigation--app-entry-points)
- [Testing & Tooling recommendations](#testing--tooling-recommendations)
- [Build & Gradle notes](#build--gradle-notes)
- [Coding conventions & best practices used](#coding-conventions--best-practices-used)
- [Practical examples (short snippets)](#practical-examples-short-snippets)
- [References & further reading](#references--further-reading)

---

## Overview

This page documents how Kotlin is used in this repository (package `com.example.ipmedth_nfi`) and provides practical guidance for contributors and maintainers. It focuses on the app architecture: Jetpack Compose UI, ViewModels, a file-based project storage layer, coroutines/flows, Kotlin Serialization, and navigation scaffolding.


## Package snapshot (repo-specific)

Files and responsibilities discovered in `com.example.ipmedth_nfi`:

- `MainActivity.kt` — App entry point; sets up theme and creates `AppViewModel` and `SessionViewModel` for Compose.
- `viewmodel/SessionViewModel.kt` — Core session logic, state containers, persistence hooks (auto-save/load), and export builders.
- `viewmodel/AppViewModel.kt` — App-level ViewModel for listing and managing projects.
- `viewmodel/ViewModelFactory.kt` — Factory (`SessionViewModelFactory`) that injects `ProjectStorageManager` into `SessionViewModel`.
- `data/export/ProjectStorageManager.kt` — File-based `ProjectStorage` implementation (creates project dirs, saves/loads JSON snapshots, image directories).
- `data/export/ProjectExporter.kt` — Helpers for exporting a project package (uses `ProjectStorageManager`).
- `navigation/AppEntryPoint.kt` — Top-level Composable that composes either `StartScreen` or the full app with navigation/drawer.
- `navigation/AppNavGraph.kt` — Navigation graph wiring routes to pages: Scan, Model, Annotation, App, Export.
- `pages/*` and `ui/*` — Composables and UI components for screens (Scan, Start, Model, Annotation, Export) and reusable widgets.
- `model/*` — Domain models and type definitions (`Onderzoek`, `Aandachtspunt`, `Hoofdthema`, `ExportData`, `ProjectStorage` abstraction).

This guide uses these files as examples and reflects typical usage patterns found in the repo.


## Kotlin language features used in this project

The project leverages common Kotlin idioms:

- Data classes for concise domain models.
- Nullable types and safe-call operators for Android API interaction.
- Top-level composables and helper functions.
- `object`/singleton patterns and factory classes for ViewModel injection.
- Coroutines and structured concurrency (`viewModelScope`).
- `kotlinx.serialization` for JSON persistence.
- Compose-friendly state containers: `mutableStateOf`, `mutableStateListOf`, `MutableStateFlow`, `MutableSharedFlow`.


## Jetpack Compose + Android integration

Key integration points:

- `ComponentActivity.setContent { }` to host Compose UI (`MainActivity.kt`).
- `IPMEDTH_NFITheme` wraps the app UI.
- `AppEntryPoint` composes either the `StartScreen` (no active project) or the main app UI with navigation.
- Navigation uses `androidx.navigation.compose` (`NavHost`, `composable`).

Guidelines:
- Keep business logic in ViewModels, not composables.
- Pass read-only state and event lambdas into composables.
- Use `remember` and derived state where appropriate to avoid unnecessary recompositions.


## ViewModel & State management

Primary ViewModels:

- `AppViewModel`: Exposes a Compose `State` list of projects and provides create/delete operations via `ProjectStorage`.
- `SessionViewModel`: An `AndroidViewModel` that holds session-level state (active project, observations, themes, markers, UI notifications) using Compose state lists and Kotlin flows. It contains persistence (autoSave/loadSnapshot) and export-building logic.

Patterns observed:
- Expose read-only state (wrap Mutable internals with `val public: State<T>`).
- Use `MutableStateFlow` for cross-component reactive state and `MutableSharedFlow` for one-shot events.
- Use `ViewModelProvider.Factory` (`SessionViewModelFactory`) for injecting dependencies into ViewModels.


## Storage & Persistence

- The repository uses a file-based `ProjectStorageManager` implementing `ProjectStorage`.
- It stores project metadata in `project.json` and session snapshots in `project_state.json` using `kotlinx.serialization`.
- It creates per-project directories under `context.getExternalFilesDir(null)/NFI_Scanapp` and manages an image directory at `Reconstruction/images`.

Notes:
- Watch for Android scoped storage considerations on newer SDKs; external files directory mitigates some permission needs but test across target API levels.
- All I/O is defensive: existence checks and `runCatching` are used when reading persisted files.


## Coroutines & Threading

- UI-safe coroutines launched with `viewModelScope`.
- `StateFlow`/`SharedFlow` used for reactive data and events.
- `stateIn` + `map` used to derive composite flags like `hasActiveOnderzoek`.

Best practices:
- Use `Dispatchers.IO` for blocking file I/O.
- Keep Compose state updates on the main thread.
- Cancel long-running coroutines when the ViewModel is cleared.


## Serialization and Data Models

- The project uses `kotlinx.serialization` for JSON persistence (encodeToString / decodeFromString).
- Domain models persisted to disk should be versioned carefully. Prefer default values for new fields to help with backward compatibility.


## Navigation & App entry points

- `MainActivity` constructs ViewModels and calls `AppEntryPoint` (the high-level composable).
- `AppEntryPoint` decides whether the `StartScreen` or the application navigation stack should be shown, based on whether a project is active.
- `AppNavGraph` defines the routes and composes corresponding page content.

Example flow: `MainActivity` -> `AppEntryPoint` -> `AppNavGraph` -> page composables.


## Testing & Tooling recommendations

- Unit test ViewModels with a fake `ProjectStorage` implementation.
- Use `kotlinx-coroutines-test` for coroutine-based tests.
- For Compose UI testing, use the Compose testing library; for Android components, consider Robolectric for JVM tests.
- Add linting and static analysis (ktlint, detekt) to keep a consistent style.

Suggested test ideas:
- `AppViewModel.refreshOnderzoeken()` returns projects from a fake storage.
- `SessionViewModel.autoSave()` calls `ProjectStorage.saveSnapshot()` with expected data (use a spy/fake storage).


## Build & Gradle notes

- The project uses Gradle Kotlin DSL (`build.gradle.kts`).
- Ensure the Kotlin Serialization plugin is applied if adding serialization code:

  - plugin: `id("org.jetbrains.kotlin.plugin.serialization")`
  - dependency: `org.jetbrains.kotlinx:kotlinx-serialization-json:1.x`

- Keep Compose and Material3 dependencies aligned with the compile SDK and Kotlin version.


## Coding conventions & best practices used

- Keep business logic and I/O in ViewModels.
- Expose read-only state to composables.
- Use Compose-observable collections for lists/maps that the UI reads.
- Centralize navigation and avoid sprinkling NavController across many composables.
- Prefer `runCatching` and null-safe parsing when reading persisted JSON.


## Practical examples (short snippets)

MainActivity wiring (derived from `MainActivity.kt`):

```kotlin
setContent {
    IPMEDTH_NFITheme {
        val context = LocalContext.current

        val appViewModel: AppViewModel = viewModel(
            factory = object : ViewModelProvider.Factory {
                @Suppress("UNCHECKED_CAST")
                override fun <T : ViewModel> create(modelClass: Class<T>): T {
                    val storage = ProjectStorageManager(context.applicationContext)
                    return AppViewModel(storage) as T
                }
            }
        )

        val sessionViewModel: SessionViewModel = viewModel(
            factory = SessionViewModelFactory(context.applicationContext as Application)
        )

        AppEntryPoint(sessionViewModel = sessionViewModel, appViewModel = appViewModel)
    }
}
```

Session lifecycle & autosave (core excerpts):

```kotlin
fun startOnderzoek(onderzoek: Onderzoek) {
    _activeOnderzoek.value = onderzoek
    val snapshot = storage.loadSnapshot(onderzoek)
    if (snapshot != null) loadSnapshot(snapshot) else clearSessionState()
}

private fun autoSave() {
    _activeOnderzoek.value?.let { storage.saveSnapshot(buildSnapshot(it)) }
}
```

Project storage manager (key methods):

```kotlin
override fun createProject(onderzoek: Onderzoek): File {
    val projectDir = getProjectDir(onderzoek)
    val imageDir = getImageDir(onderzoek)
    imageDir.mkdirs()
    File(projectDir, "project.json").writeText(Json.encodeToString(onderzoek))
    return projectDir
}

override fun loadAllProjects(): List<Onderzoek> {
    if (!rootDir.exists()) return emptyList()
    return rootDir.listFiles()?.mapNotNull { dir ->
        val file = File(dir, "project.json")
        if (!file.exists()) return@mapNotNull null
        runCatching { Json.decodeFromString<Onderzoek>(file.readText()) }.getOrNull()
    } ?: emptyList()
}
```


## References & further reading

- Kotlin: https://kotlinlang.org/docs/home.html
- Jetpack Compose: https://developer.android.com/jetpack/compose
- Android ViewModel & lifecycle: https://developer.android.com/topic/libraries/architecture/viewmodel
- Coroutines: https://kotlinlang.org/docs/coroutines-overview.html
- kotlinx.serialization: https://github.com/Kotlin/kotlinx.serialization
- Navigation Compose: https://developer.android.com/jetpack/compose/navigation

---

If you'd like, I can:
- Move this file to a different location (for example `docs/kotlin/Kotlin.md`) or add it directly to the Wiki.
- Create a companion `CONTRIBUTING.md` or short coding-conventions file to reinforce team rules.
- Add unit test skeletons for `AppViewModel` and `SessionViewModel`.

Tell me which of those you'd like next and I will proceed.
