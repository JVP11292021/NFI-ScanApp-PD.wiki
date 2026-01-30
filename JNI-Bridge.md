# JNI Bridges Documentation

## Overview

The NFI-ScanApp uses **Java Native Interface (JNI)** to bridge between the Kotlin/Android UI layer and native C++ code. This enables high-performance graphics rendering (Vulkan), 3D reconstruction (COLMAP), and real-time point cloud interaction.

The application has **two main JNI bridges**:

1. **Engine Bridge** (`Engine_bridge.cpp` ↔ `NativeAndroidEngine.kt`)
   - Vulkan rendering engine
   - 3D scene management
   - User interaction (gestures, picking)
   - Marker management

2. **Minmap Bridge** (`Minmap_bridge.cpp` ↔ `NativeReconstructionEngine.kt`)
   - 3D reconstruction pipeline
   - Feature extraction and matching
   - Structure-from-Motion (SfM)
   - Point cloud generation

---

## Table of Contents

1. [Engine Bridge](#engine-bridge)
   - [Architecture](#engine-bridge-architecture)
   - [Lifecycle Management](#lifecycle-management)
   - [Rendering Operations](#rendering-operations)
   - [User Interaction](#user-interaction)
   - [Marker Operations](#marker-operations)
   - [Data Type Conversions](#data-type-conversions)
2. [Minmap Bridge](#minmap-bridge)
   - [Architecture](#minmap-bridge-architecture)
   - [Reconstruction Pipeline](#reconstruction-pipeline)
   - [API Methods](#minmap-api-methods)
   - [Error Handling](#error-handling)
3. [JNI Naming Convention](#jni-naming-convention)
4. [Memory Management](#memory-management)
5. [Thread Safety](#thread-safety)
6. [Performance Considerations](#performance-considerations)
7. [Troubleshooting](#troubleshooting)

---

## Engine Bridge

### Engine Bridge Architecture

The Engine Bridge connects Kotlin UI code to the Vulkan-based AndroidEngine written in C++.

**Component Diagram:**
```
┌─────────────────────────────────────────────────────────────┐
│                    Kotlin/Android UI Layer                   │
│                                                               │
│  ┌────────────────────────────────────────────────────┐     │
│  │        NativeAndroidEngine.kt (Wrapper)            │     │
│  │  - create()      - onDrag()      - onTap()        │     │
│  │  - destroy()     - onZoom()      - clearMarkers()  │     │
│  │  - draw()        - onRotate()    - hasMarkers()    │     │
│  └────────────────────────────────────────────────────┘     │
│                           ↓                                   │
│                   System.loadLibrary("renderEngine")          │
└───────────────────────────────────────────────────────────────┘
                            ↓
┌───────────────────────────────────────────────────────────────┐
│                      JNI Bridge Layer                         │
│                                                               │
│  ┌────────────────────────────────────────────────────┐     │
│  │          Engine_bridge.cpp (JNI Functions)         │     │
│  │  - Java_com_example_ipmedth_1nfi_bridge_...        │     │
│  │  - Type conversions (jstring → C++, C++ → jarray)  │     │
│  │  - Static instance management                       │     │
│  └────────────────────────────────────────────────────┘     │
└───────────────────────────────────────────────────────────────┘
                            ↓
┌───────────────────────────────────────────────────────────────┐
│                   Native C++ Layer (Vulkan)                   │
│                                                               │
│  ┌────────────────────────────────────────────────────┐     │
│  │         AndroidEngine.cpp (Rendering Engine)       │     │
│  │  - Vulkan initialization and rendering             │     │
│  │  - PickingSystem (GPU object picking)              │     │
│  │  - MarkerManager (evidence markers)                │     │
│  │  - Camera system and transformations               │     │
│  └────────────────────────────────────────────────────┘     │
└───────────────────────────────────────────────────────────────┘
```

### Static Instance Management

The bridge maintains two static pointers:

```cpp
static AndroidEngine* engineApp = nullptr;
static ANativeWindow* currentWindow = nullptr;
```

**Lifecycle:**
1. `nativeCreate` → Allocates `engineApp` and `currentWindow`
2. Multiple calls → Deletes old instance before creating new
3. `nativeDestroy` → Deallocates and sets to `nullptr`

---

### Lifecycle Management

#### JNI_OnLoad

```cpp
JNIEXPORT jint JNI_OnLoad(JavaVM* vm, void* reserved)
```

**Purpose:** Called when the native library is loaded

**Returns:** `JNI_VERSION_1_6` - Specifies JNI version requirement

**Usage:**
- Can be used to cache JavaVM pointer (not currently used)
- Can pre-initialize global resources
- Must return JNI version or library won't load

---

#### nativeCreate

**Kotlin Signature:**
```kotlin
fun create(surface: Surface, assetManager: AssetManager, projectDirPath: String?, actionId: String?, customModelPath: String?)
```

**JNI Signature:**
```cpp
Java_com_example_ipmedth_1nfi_bridge_NativeAndroidEngine_nativeCreate(
    JNIEnv *env,
    jobject vulkanAppBridge,
    jobject surface,
    jobject pAssetManager,
    jstring projectDirPath,
    jstring actionId,
    jstring customModelPath
)
```

**Parameters:**
- `surface`: Android Surface for rendering (from SurfaceView)
- `assetManager`: Access to app assets (shaders, models)
- `projectDirPath`: Path to project directory (for markers, models)
- `actionId`: Evidence ID for marker management
- `customModelPath`: Optional custom PLY model path

**Process:**
1. **Cleanup existing instance** - Deletes old `engineApp` if exists
2. **Extract native handles**:
   - `ANativeWindow_fromSurface()` - Convert Surface to native window
   - `AAssetManager_fromJava()` - Convert AssetManager to native
3. **Convert strings**:
   - `GetStringUTFChars()` - Convert jstring to `const char*`
   - Handles nullable strings
4. **Create engine**:
   - `new AndroidEngine(...)` with all parameters
   - Initializes Vulkan, loads models, creates render systems
5. **Release strings**:
   - `ReleaseStringUTFChars()` - Free temporary string buffers
6. **Error handling**:
   - Catches `std::runtime_error`
   - Logs error and releases resources
   - Returns early without creating engine

**Memory Flow:**
```
Kotlin String → JNI jstring → GetStringUTFChars → const char* → std::string
                                                              ↓
                                               AndroidEngine stores copy
                                                              ↓
                                      ReleaseStringUTFChars (free JNI buffer)
```

**Example:**
```kotlin
val engine = NativeAndroidEngine()
engine.create(
    surface = surfaceView.holder.surface,
    assetManager = context.assets,
    projectDirPath = "/sdcard/Android/data/.../project_123",
    actionId = "01",
    customModelPath = "/sdcard/.../custom_model.ply"
)
```

---

#### nativeDestroy

**Kotlin Signature:**
```kotlin
fun destroy()
```

**JNI Signature:**
```cpp
Java_com_example_ipmedth_1nfi_bridge_NativeAndroidEngine_nativeDestroy(
    JNIEnv *env, 
    jobject vulkanAppBridge
)
```

**Process:**
1. **Delete engine**: `delete engineApp` (calls destructor)
2. **Release window**: `ANativeWindow_release(currentWindow)`
3. **Nullify pointers**: Prevents dangling references
4. **Log cleanup**: Confirms successful destruction

**AndroidEngine Destructor:**
- Waits for GPU: `vkDeviceWaitIdle()`
- Cleans up UBO buffers
- Destroys descriptor sets
- Releases Vulkan resources

**When to call:**
- `surfaceDestroyed()` callback in SurfaceView
- Activity/Fragment `onDestroy()`
- Before creating new engine instance

---

#### nativeResize

**Kotlin Signature:**
```kotlin
fun resize(width: Int, height: Int)
```

**JNI Signature:**
```cpp
Java_com_example_ipmedth_1nfi_bridge_NativeAndroidEngine_nativeResize(
    JNIEnv *env, 
    jobject vulkanAppBridge, 
    jint width, 
    jint height
)
```

**Purpose:** Updates viewport when surface size changes

**Triggered by:**
- Screen rotation
- Multi-window mode
- Keyboard appearing/disappearing

**Implementation:**
```cpp
engineApp->resize(width, height);
```

**Engine behavior:**
- Updates window extent
- Recreates swap chain (if needed)
- Updates camera aspect ratio
- Adjusts viewport and scissor

---

### Rendering Operations

#### nativeDraw

**Kotlin Signature:**
```kotlin
fun draw()
```

**JNI Signature:**
```cpp
Java_com_example_ipmedth_1nfi_bridge_NativeAndroidEngine_nativeDraw(
    JNIEnv *env, 
    jobject vulkanAppBridge
)
```

**Purpose:** Renders one frame

**Called from:**
- `surfaceRedrawNeeded()` callback
- Continuous rendering loop (e.g., 60 FPS)
- After user interaction

**Engine Rendering Pipeline:**
```
1. beginFrame()              → Acquire swapchain image
2. Update UBOs               → Camera matrices, lighting
3. Picking render pass       → Off-screen object ID buffer
4. Main render pass          → Render to screen
   - Object render system    → Markers, meshes
   - Point cloud system      → 3D point clouds
5. Handle picking results    → Process tap/double-tap
6. endFrame()                → Present to screen
```

**Frame timing:**
- Calculates delta time between frames
- Updates camera and animations
- Logs frame times for profiling

---

### User Interaction

The bridge translates touch gestures into C++ camera operations:

#### nativeOnDrag

**Kotlin Signature:**
```kotlin
fun onDrag(deltaX: Float, deltaY: Float)
```

**JNI Signature:**
```cpp
Java_com_example_ipmedth_1nfi_bridge_NativeAndroidEngine_nativeOnDrag(
    JNIEnv *env, 
    jobject thiz,
    jfloat delta_x,
    jfloat delta_y
)
```

**Purpose:** Rotates camera (orbit controls)

**Gesture:** Single finger drag

**Implementation:**
```cpp
engineApp->onDrag(delta_x, delta_y);
```

**Camera behavior:**
- Horizontal drag → Yaw (Y-axis rotation)
- Vertical drag → Pitch (X-axis rotation)
- Sensitivity: `0.5f` (configurable)
- Note: Y is inverted for natural feel

---

#### nativeOnStrafe

**Kotlin Signature:**
```kotlin
fun onStrafe(deltaX: Float, deltaY: Float)
```

**JNI Signature:**
```cpp
Java_com_example_ipmedth_1nfi_bridge_NativeAndroidEngine_nativeOnStrafe(
    JNIEnv *env, 
    jobject thiz,
    jfloat delta_x,
    jfloat delta_y
)
```

**Purpose:** Pans camera (lateral movement)

**Gesture:** Two-finger drag

**Implementation:**
```cpp
engineApp->onStrafe(-delta_x, -delta_y);  // Note: negated
```

**Camera behavior:**
- Horizontal drag → Move right/left
- Vertical drag → Move up/down
- Sensitivity: `0.002f`
- Movement in camera's local space

---

#### nativeOnPinch

**Kotlin Signature:**
```kotlin
fun onPinch(scaleFactor: Float)
```

**JNI Signature:**
```cpp
Java_com_example_ipmedth_1nfi_bridge_NativeAndroidEngine_nativeOnPinch(
    JNIEnv *env, 
    jobject thiz,
    jfloat scale_factor
)
```

**Purpose:** Zooms camera (dolly in/out)

**Gesture:** Pinch-to-zoom (two fingers)

**Implementation:**
```cpp
engineApp->onZoom(scale_factor);
```

**Camera behavior:**
- `scaleFactor > 1.0` → Zoom in (move forward)
- `scaleFactor < 1.0` → Zoom out (move backward)
- Uses logarithmic scale for smooth zooming
- Sensitivity: `0.5f`

---

#### nativeOnRotate

**Kotlin Signature:**
```kotlin
fun onRotate(xAngle: Float, yAngle: Float, zAngle: Float)
```

**JNI Signature:**
```cpp
Java_com_example_ipmedth_1nfi_bridge_NativeAndroidEngine_nativeOnRotate(
    JNIEnv *env, 
    jobject thiz,
    jfloat x_angle,
    jfloat y_angle,
    jfloat z_angle
)
```

**Purpose:** Rotates the room model (not the camera)

**Used by:** Rotation sliders in ModelPage

**Implementation:**
```cpp
engineApp->onRotate(x_angle, y_angle, z_angle);
```

**Model behavior:**
- Sets absolute rotation of room model object
- Angles in radians
- Applied to transform matrix each frame

---

#### nativeSetInitialRotation

**Kotlin Signature:**
```kotlin
fun setInitialRotation(xOffset: Float, yOffset: Float, zOffset: Float)
```

**JNI Signature:**
```cpp
Java_com_example_ipmedth_1nfi_bridge_NativeAndroidEngine_nativeSetInitialRotation(
    JNIEnv *env, 
    jobject thiz,
    jfloat x_offset,
    jfloat y_offset,
    jfloat z_offset
)
```

**Purpose:** Sets rotation from saved state

**Called:** When engine is initialized with saved rotation

**Implementation:**
```cpp
const float baseX = glm::radians(9.0f);
const float baseY = glm::radians(180.0f);
const float baseZ = glm::radians(93.0f);

room.transform.rotation = glm::vec3(
    baseX + xOffset,
    baseY + yOffset,
    baseZ + zOffset
);
```

**Usage:**
- Loads rotation from `ProjectSnapshot`
- Restores user's preferred view angle
- Combines base rotation + saved offsets

---

### Marker Operations

#### nativeOnTap

**Kotlin Signature:**
```kotlin
fun onTap(x: Float, y: Float)
```

**JNI Signature:**
```cpp
Java_com_example_ipmedth_1nfi_bridge_NativeAndroidEngine_nativeOnTap(
    JNIEnv *env, 
    jobject thiz,
    jfloat x, 
    jfloat y
)
```

**Purpose:** Handles single tap (show marker info)

**Process:**
1. Convert float to `uint32_t` screen coordinates
2. Set `shouldPick = true` and `shouldPickForDelete = true`
3. Next frame:
   - Render picking pass
   - Copy pixel at (x, y)
   - Read back object ID
   - If marker: get action ID and position
4. Return results via `getLastTappedMarkerActionId()`

**Coordinate conversion:**
```cpp
uint32_t screenX = static_cast<uint32_t>(x);
uint32_t screenY = static_cast<uint32_t>(y);
```

---

#### nativeOnDoubleTap

**Kotlin Signature:**
```kotlin
fun onDoubleTap(x: Float, y: Float)
```

**JNI Signature:**
```cpp
Java_com_example_ipmedth_1nfi_bridge_NativeAndroidEngine_nativeOnDoubleTap(
    JNIEnv *env, 
    jobject thiz,
    jfloat x, 
    jfloat y
)
```

**Purpose:** Handles double tap (create/delete marker)

**Process:**
1. Set `shouldPickForDelete = false` (different from single tap)
2. Next frame:
   - Pick object at (x, y)
   - If marker: delete it
   - If point cloud: create marker at world position

**Behavior:**
- Creates marker: World position from picking system
- Deletes marker: Only if it belongs to current evidence ID
- Saves to `markers.txt` automatically

---

#### nativeClearMarkers

**Kotlin Signature:**
```kotlin
fun clearMarkers()
```

**JNI Signature:**
```cpp
Java_com_example_ipmedth_1nfi_bridge_NativeAndroidEngine_nativeClearMarkers(
    JNIEnv *env, 
    jobject thiz
)
```

**Purpose:** Removes all markers from scene

**Implementation:**
```cpp
engineApp->clearMarkers();
```

**Engine behavior:**
- Calls `markerManager.clearMarkers()`
- Removes all marker objects
- Writes empty `markers.txt`
- Clears internal tracking lists

---

#### nativeHasMarkers

**Kotlin Signature:**
```kotlin
fun hasMarkers(): Boolean
```

**JNI Signature:**
```cpp
Java_com_example_ipmedth_1nfi_bridge_NativeAndroidEngine_nativeHasMarkers(
    JNIEnv *env, 
    jobject thiz
) -> jboolean
```

**Purpose:** Checks if any markers exist

**Returns:** `true` if markers present, `false` otherwise

**Used by:** Rotation warning dialog (only show if markers exist)

---

#### nativeGetLastTappedMarkerActionId

**Kotlin Signature:**
```kotlin
fun getLastTappedMarkerActionId(): String
```

**JNI Signature:**
```cpp
Java_com_example_ipmedth_1nfi_bridge_NativeAndroidEngine_nativeGetLastTappedMarkerActionId(
    JNIEnv *env, 
    jobject thiz
) -> jstring
```

**Purpose:** Gets evidence ID of last tapped marker

**Returns:** Evidence ID as string (e.g., "01", "02") or empty string

**Type conversion:**
```cpp
std::string actionId = engineApp->getLastTappedMarkerActionId();
return env->NewStringUTF(actionId.c_str());
```

**Memory management:**
- `NewStringUTF` creates new Java String object
- JVM garbage collects automatically
- No manual cleanup needed

---

#### nativeGetLastTappedMarkerPosition

**Kotlin Signature:**
```kotlin
fun getLastTappedMarkerPosition(): FloatArray
```

**JNI Signature:**
```cpp
Java_com_example_ipmedth_1nfi_bridge_NativeAndroidEngine_nativeGetLastTappedMarkerPosition(
    JNIEnv *env, 
    jobject thiz
) -> jfloatArray
```

**Purpose:** Gets 3D world position of last tapped marker

**Returns:** `[x, y, z]` coordinates as FloatArray

**Type conversion:**
```cpp
jfloatArray result = env->NewFloatArray(3);
glm::vec3 position = engineApp->getLastTappedMarkerPosition();
jfloat coords[3] = { position.x, position.y, position.z };
env->SetFloatArrayRegion(result, 0, 3, coords);
return result;
```

**Memory management:**
- `NewFloatArray(3)` allocates array on Java heap
- `SetFloatArrayRegion` copies data
- JVM manages array lifetime

---

### Data Type Conversions

#### JNI → C++ Conversions

| JNI Type | C++ Type | Conversion Function |
|----------|----------|---------------------|
| `jstring` | `const char*` | `GetStringUTFChars()` |
| `jstring` | `std::string` | `GetStringUTFChars()` + copy |
| `jint` | `int` / `int32_t` | Direct cast |
| `jfloat` | `float` | Direct cast |
| `jboolean` | `bool` | Direct cast |
| `jobject` (Surface) | `ANativeWindow*` | `ANativeWindow_fromSurface()` |
| `jobject` (AssetManager) | `AAssetManager*` | `AAssetManager_fromJava()` |

#### C++ → JNI Conversions

| C++ Type | JNI Type | Conversion Function |
|----------|----------|---------------------|
| `std::string` | `jstring` | `NewStringUTF()` |
| `const char*` | `jstring` | `NewStringUTF()` |
| `bool` | `jboolean` | `static_cast<jboolean>()` |
| `float[3]` (glm::vec3) | `jfloatArray` | `NewFloatArray()` + `SetFloatArrayRegion()` |
| `int` | `jint` | Direct cast |

#### String Conversion Pattern

**Safe string extraction:**
```cpp
const char* projectPath = nullptr;
if (projectDirPath != nullptr) {
    projectPath = env->GetStringUTFChars(projectDirPath, nullptr);
}

// ... use projectPath ...

if (projectPath) {
    env->ReleaseStringUTFChars(projectDirPath, projectPath);
}
```

**Why nullable checks?**
- Kotlin `String?` can be null
- JNI passes `nullptr` for null strings
- Must check before calling `GetStringUTFChars`
- Prevents crashes

---

## Minmap Bridge

### Minmap Bridge Architecture

The Minmap Bridge connects Kotlin to the COLMAP-based reconstruction engine.

**Component Diagram:**
```
┌──────────────────────────────────────────────────────────────┐
│                   Kotlin/Android UI Layer                     │
│                                                               │
│  ┌─────────────────────────────────────────────────────┐    │
│  │   NativeReconstructionEngine.kt (Wrapper)           │    │
│  │  - create()                                          │    │
│  │  - extractMatchFeatures()                           │    │
│  │  - reconstruct()                                     │    │
│  │  - mapModel()                                        │    │
│  │  - destroy()                                         │    │
│  └─────────────────────────────────────────────────────┘    │
│                         ↓                                     │
│                System.loadLibrary("renderEngine")             │
└──────────────────────────────────────────────────────────────┘
                          ↓
┌──────────────────────────────────────────────────────────────┐
│                     JNI Bridge Layer                          │
│                                                               │
│  ┌─────────────────────────────────────────────────────┐    │
│  │        Minmap_bridge.cpp (JNI Functions)            │    │
│  │  - Java_com_example_ipmedth_1nfi_bridge_...         │    │
│  │  - Type conversions and error handling              │    │
│  │  - Static engine instance management                │    │
│  └─────────────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────────────┘
                          ↓
┌──────────────────────────────────────────────────────────────┐
│                Native C++ Layer (COLMAP)                      │
│                                                               │
│  ┌─────────────────────────────────────────────────────┐    │
│  │     minmap::ReconstructionEngine (COLMAP Wrapper)   │    │
│  │  - Feature extraction (SIFT)                        │    │
│  │  - Feature matching                                 │    │
│  │  - Structure-from-Motion (SfM)                      │    │
│  │  - Point cloud export (PLY)                         │    │
│  └─────────────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────────────┘
```

### Static Instance Management

```cpp
static minmap::ReconstructionEngine* engine = nullptr;
```

**Purpose:**
- One reconstruction engine per session
- Heavy initialization (loads COLMAP libraries)
- Maintains reconstruction state across calls
- Singleton pattern prevents multiple instances

---

### Reconstruction Pipeline

The Minmap bridge orchestrates a multi-step 3D reconstruction process:

```
1. create()
   ↓
2. extractMatchFeatures()
   - Extract SIFT features from images
   - Match features between image pairs
   - Build feature correspondence graph
   ↓
3. reconstruct()
   - Initialize camera poses
   - Bundle adjustment optimization
   - Triangulate 3D points
   - Incremental reconstruction
   ↓
4. mapModel()
   - Export point cloud to PLY
   - Optional: Export cameras, images
   - Format conversion (BIN → PLY)
   ↓
5. destroy()
```

---

### Minmap API Methods

#### nativeCreate

**Kotlin Signature:**
```kotlin
fun create(datasetPath: String, databasePath: String)
```

**JNI Signature:**
```cpp
Java_com_example_ipmedth_1nfi_bridge_NativeReconstructionEngine_nativeCreate(
    JNIEnv* env,
    jobject /* thiz */,
    jstring dataset_path,
    jstring database_path
)
```

**Parameters:**
- `datasetPath`: Directory containing images to reconstruct
- `databasePath`: SQLite database file for COLMAP data

**Process:**
1. **Delete old engine** if exists
2. **Convert strings** to `std::string`
3. **Create engine**: `new minmap::ReconstructionEngine()`
4. **Log success/failure**

**Engine initialization:**
- Opens/creates SQLite database
- Scans dataset directory for images
- Initializes COLMAP feature extractors
- Prepares matcher configuration

**Example paths:**
```
datasetPath:    /sdcard/Android/data/.../project_123/Reconstruction/images
databasePath:   /sdcard/Android/data/.../project_123/Reconstruction/database.db
```

**Throws:** `std::runtime_error` if engine creation fails

---

#### nativeExtractMatchFeatures

**Kotlin Signature:**
```kotlin
fun extractMatchFeatures(
    cameraMode: Int = -1,
    descriptorNormalization: String = "l1_root",
    imageListPath: String = ""
): Int
```

**JNI Signature:**
```cpp
Java_com_example_ipmedth_1nfi_bridge_NativeReconstructionEngine_nativeExtractMatchFeatures(
    JNIEnv* env,
    jobject /* thiz */,
    jint camera_mode,
    jstring descriptor_normalization,
    jstring image_list_path
) -> jint
```

**Parameters:**
- `cameraMode`: Camera model type
  - `-1`: Auto-detect from EXIF
  - `0`: SIMPLE_PINHOLE
  - `1`: PINHOLE
  - `2`: SIMPLE_RADIAL
  - `3`: RADIAL
- `descriptorNormalization`: Feature normalization method
  - `"l1_root"`: L1 root normalization (default, best for SIFT)
  - `"l2"`: L2 normalization
- `imageListPath`: Optional list of specific images to process

**Returns:** 
- `0` (EXIT_SUCCESS): Success
- Non-zero: Error code

**Process:**
1. **Extract features**:
   - Detects SIFT keypoints in each image
   - Computes 128-dimensional descriptors
   - Stores in database
2. **Match features**:
   - Finds corresponding features between image pairs
   - Uses spatial verification (RANSAC)
   - Filters outliers
   - Stores matches in database

**Performance:**
- Feature extraction: ~1-2 seconds per image
- Matching: O(n²) for n images
- GPU acceleration available (if compiled)

**Memory usage:**
- ~100-500 KB per image (features)
- Database can grow to several MB for 100+ images

---

#### nativeReconstruct

**Kotlin Signature:**
```kotlin
fun reconstruct(
    outputPath: String,
    inputPath: String = "",
    imageListPath: String = "",
    fixExistingFrames: Boolean = true
): Int
```

**JNI Signature:**
```cpp
Java_com_example_ipmedth_1nfi_bridge_NativeReconstructionEngine_nativeReconstruct(
    JNIEnv* env,
    jobject /* thiz */,
    jstring output_path,
    jstring input_path,
    jstring image_list_path,
    jboolean fix_existing_frames
) -> jint
```

**Parameters:**
- `outputPath`: Directory to save reconstruction results
- `inputPath`: Optional existing reconstruction to extend
- `imageListPath`: Optional list of images to add
- `fixExistingFrames`: Whether to re-optimize existing cameras

**Returns:**
- `0`: Success
- Non-zero: Reconstruction failed

**Process:**
1. **Initialize reconstruction**:
   - Load existing reconstruction (if `inputPath` provided)
   - Or start fresh reconstruction
2. **Incremental mapping**:
   - Select initial image pair with many matches
   - Estimate relative pose
   - Triangulate initial points
3. **Register images**:
   - For each unregistered image:
     - Find 2D-3D correspondences
     - Estimate camera pose (PnP)
     - Triangulate new points
     - Bundle adjustment
4. **Global optimization**:
   - Bundle adjustment over all cameras and points
   - Outlier filtering
   - Iterative refinement
5. **Save results**:
   - Write reconstruction to binary format
   - Save camera poses, 3D points
   - Write statistics

**Output structure:**
```
outputPath/
  ├── 0/                 # Reconstruction model 0
  │   ├── cameras.bin    # Camera intrinsics
  │   ├── images.bin     # Camera poses
  │   └── points3D.bin   # 3D point cloud
  └── project.ini        # COLMAP project config
```

**Performance:**
- 10-50 images: ~30-60 seconds
- 50-200 images: 2-10 minutes
- Depends on: image resolution, overlap, feature count

---

#### nativeMapModel

**Kotlin Signature:**
```kotlin
fun mapModel(
    inputPath: String,
    outputPath: String,
    outputType: String,
    skipDistortion: Boolean = false
): Int
```

**JNI Signature:**
```cpp
Java_com_example_ipmedth_1nfi_bridge_NativeReconstructionEngine_nativeMapModel(
    JNIEnv* env,
    jobject /* thiz */,
    jstring input_path,
    jstring output_path,
    jstring output_type,
    jboolean skip_distortion
) -> jint
```

**Parameters:**
- `inputPath`: Reconstruction directory (from `reconstruct()`)
- `outputPath`: Output PLY file path
- `outputType`: Export format
  - `"PLY"`: Stanford PLY format (default)
  - `"PLY_RGB"`: PLY with RGB colors
  - `"TXT"`: Plain text format
  - `"NVM"`: VisualSFM format
- `skipDistortion`: Whether to undistort image coordinates

**Returns:**
- `0`: Success
- Non-zero: Export failed

**Process:**
1. **Load reconstruction**: Read cameras, images, 3D points
2. **Export points**: Write 3D coordinates and colors
3. **Export cameras** (optional): Write camera poses
4. **Format conversion**: Binary → Text/PLY

**PLY format example:**
```
ply
format ascii 1.0
element vertex 123456
property float x
property float y
property float z
property uchar red
property uchar green
property uchar blue
end_header
-1.234 0.567 2.345 128 64 192
...
```

**Performance:**
- Export: ~1-5 seconds for 100K points
- File size: ~10-50 MB for typical scans

---

#### nativeDestroy

**Kotlin Signature:**
```kotlin
fun destroy()
```

**JNI Signature:**
```cpp
Java_com_example_ipmedth_1nfi_bridge_NativeReconstructionEngine_nativeDestroy(
    JNIEnv* /* env */,
    jobject /* thiz */
)
```

**Purpose:** Cleans up reconstruction engine

**Process:**
1. **Delete engine**: `delete engine`
2. **Set to nullptr**: Prevents dangling pointer
3. **Log cleanup**: Confirms destruction

**Engine destructor:**
- Closes database connection
- Frees feature data
- Releases COLMAP resources

---

### Error Handling

#### Return Codes

All reconstruction methods return integer status codes:

```cpp
EXIT_SUCCESS (0)     // Operation succeeded
EXIT_FAILURE (1)     // Generic failure
```

**Custom error codes** (from COLMAP):
- `2`: Insufficient images
- `3`: Feature extraction failed
- `4`: Matching failed
- `5`: Reconstruction failed (no valid poses)
- `6`: Bundle adjustment failed

#### Kotlin-side Handling

```kotlin
val engine = NativeReconstructionEngine()
engine.create(datasetPath, dbPath)

val result = engine.extractMatchFeatures()
if (result != 0) {
    // Handle error
    throw ReconstructionException("Feature extraction failed: code $result")
}
```

#### Logging

The Minmap bridge uses a custom logging macro:

```cpp
#define MM_ANDROID_LOG_TAG "MINMAP"
LOG(MM_INFO) << "Message";
LOG(MM_WARNING) << "Warning";
LOG(MM_ERROR) << "Error";
```

**Log levels:**
- `MM_VERBOSE`: Detailed debug info
- `MM_INFO`: Informational messages
- `MM_WARNING`: Non-fatal issues
- `MM_ERROR`: Errors that prevent operation

**View logs:**
```bash
adb logcat | grep MINMAP
```

---

### Helper Functions

#### jstringToString

```cpp
std::string jstringToString(JNIEnv* env, jstring jstr)
```

**Purpose:** Safely converts JNI string to C++ string

**Process:**
1. **Check null**: Throws if `jstr == nullptr`
2. **Get chars**: `GetStringUTFChars()`
3. **Copy to string**: Creates `std::string` copy
4. **Release**: `ReleaseStringUTFChars()`

**Exception safety:**
- Throws `std::runtime_error` on null
- RAII-friendly (no manual cleanup needed)

**Why not inline?**
- Reused by multiple JNI functions
- Reduces code duplication
- Centralizes error handling

---

## JNI Naming Convention

### Function Name Encoding

JNI uses a specific naming scheme to map Java/Kotlin methods to C functions:

**Pattern:**
```
Java_<package>_<class>_<method>
```

**Package encoding:**
- Replace `.` with `_`
- Replace `_` with `_1`

**Example:**
```
Package:  com.example.ipmedth_nfi.bridge
Class:    NativeAndroidEngine
Method:   nativeCreate

JNI Name: Java_com_example_ipmedth_1nfi_bridge_NativeAndroidEngine_nativeCreate
                     └─────────┘
                     underscore → _1
```

### Special Characters

| Java Character | JNI Encoding |
|----------------|--------------|
| `_` (underscore) | `_1` |
| `;` (semicolon) | `_2` |
| `[` (bracket) | `_3` |
| `/` (slash) | `_` |

### Method Overloading

If a Java method is overloaded, JNI appends a signature:

```
Java_com_example_MyClass_myMethod__II        // (int, int)
Java_com_example_MyClass_myMethod__ILjava_lang_String_2  // (int, String)
```

**Signature encoding:**
- `__` separates method name from signature
- `I` = int
- `L<class>;` = object
- `[` = array

---

## Memory Management

### JNI Memory Rules

#### Strings

**Getting strings (Java → C++):**
```cpp
const char* str = env->GetStringUTFChars(jstr, nullptr);
// ... use str ...
env->ReleaseStringUTFChars(jstr, str);  // MUST release!
```

**Creating strings (C++ → Java):**
```cpp
jstring result = env->NewStringUTF("Hello");
return result;  // JVM manages lifetime
```

#### Arrays

**Creating arrays:**
```cpp
jfloatArray arr = env->NewFloatArray(size);
// JVM manages lifetime, GC will collect
```

**Setting array data:**
```cpp
float data[3] = {1.0f, 2.0f, 3.0f};
env->SetFloatArrayRegion(arr, 0, 3, data);
```

**Getting array data:**
```cpp
jfloat* data = env->GetFloatArrayElements(arr, nullptr);
// ... use data ...
env->ReleaseFloatArrayElements(arr, data, 0);  // MUST release!
```

### Local vs Global References

**Local references** (default):
- Automatically freed at end of JNI call
- Limited to ~512 per frame (configurable)
- Used for temporary objects

**Global references** (manual):
```cpp
jobject globalRef = env->NewGlobalRef(localRef);
// ... persist across calls ...
env->DeleteGlobalRef(globalRef);  // MUST delete!
```

**When to use global refs:**
- Callbacks that persist beyond JNI call
- Caching Java objects in native code
- Static/singleton patterns

### Memory Leaks Prevention

**Common mistakes:**

**Forgetting to release strings:**
```cpp
const char* str = env->GetStringUTFChars(jstr, nullptr);
// ... use str ...
// LEAK: forgot to release!
```

**Correct pattern:**
```cpp
const char* str = env->GetStringUTFChars(jstr, nullptr);
// ... use str ...
env->ReleaseStringUTFChars(jstr, str);
```

**Leaking global refs:**
```cpp
static jobject cached = nullptr;
cached = obj;  // LEAK: should be global ref
```

**Correct pattern:**
```cpp
static jobject cached = nullptr;
if (cached) env->DeleteGlobalRef(cached);
cached = env->NewGlobalRef(obj);
```

---

## Thread Safety

### JNI Thread Rules

1. **JNIEnv is thread-local**
   - Cannot share `JNIEnv*` across threads
   - Must use `AttachCurrentThread()` for native threads

2. **Static instances are not thread-safe**
   - `engineApp` and `engine` pointers accessed from single thread
   - Android UI thread calls all JNI methods
   - No mutex needed (guaranteed serial access)

3. **GPU operations are asynchronous**
   - Vulkan commands submitted asynchronously
   - `vkDeviceWaitIdle()` synchronizes GPU ↔ CPU
   - Picking requires synchronization

### Attaching Threads

If calling Java from a native thread:

```cpp
JavaVM* jvm = /* cached from JNI_OnLoad */;
JNIEnv* env;
jvm->AttachCurrentThread(&env, nullptr);

// ... use env ...

jvm->DetachCurrentThread();
```

**Not needed in this app** (all calls from UI thread)

---

## Troubleshooting

### Common JNI Errors

#### UnsatisfiedLinkError

**Symptom:**
```
java.lang.UnsatisfiedLinkError: No implementation found for ...
```

**Causes:**
1. Native library not loaded: `System.loadLibrary()` failed
2. Function name mismatch: JNI name doesn't match
3. Library not in APK: Missing in CMakeLists.txt

**Solution:**
- Check `logcat` for library load errors
- Verify JNI function name with `javap -s`
- Ensure library in `build.gradle` dependencies

---

#### Segmentation Fault / SIGSEGV

**Causes:**
1. Null pointer dereference
2. Accessing deleted object
3. Stack overflow
4. Heap corruption

**Debugging:**
```bash
adb logcat | grep "*** ***"  # Crash stack trace
ndk-stack -sym <obj-dir> -dump <crash-log>  # Symbolicate
```

**Prevention:**
- Check `engineApp != nullptr` before use
- RAII patterns (smart pointers)
- Valgrind (desktop debugging)

---

#### Memory Leaks

**Detection:**
```bash
adb shell dumpsys meminfo <package>
# Watch native heap growth
```

**Tools:**
- LeakCanary (Java/Kotlin leaks)
- AddressSanitizer (native leaks)
- Valgrind (desktop)

---

#### String Encoding Issues

**Problem:** Corrupted text from JNI strings

**Cause:** 
- Using `GetStringChars()` (UTF-16) instead of `GetStringUTFChars()` (UTF-8)
- Not releasing strings

**Solution:**
- Always use UTF-8 variants
- Test with international characters

---

### Debugging Tips

#### Enable Verbose Logging

```cpp
#define VLE_LOG_LEVEL VLE_LOG_VERBOSE
```

#### Check JNI Calls

```cpp
if (env->ExceptionCheck()) {
    env->ExceptionDescribe();
    env->ExceptionClear();
}
```

#### Validate Null Pointers

```cpp
if (!engineApp) {
    VLE_LOGE("Engine not initialized!");
    return;
}
```

#### Use Debugger Breakpoints

- Android Studio: Set breakpoints in C++ code
- lldb: Attach to process
- Print statements in JNI functions

---

## Best Practices

### 1. Always Check Nulls

```cpp
if (engineApp) {
    engineApp->draw();
}
```

### 2. Release JNI Resources

```cpp
const char* str = env->GetStringUTFChars(jstr, nullptr);
// ... use str ...
env->ReleaseStringUTFChars(jstr, str);  // Don't forget!
```

### 3. Handle Exceptions

```cpp
try {
    engineApp = new AndroidEngine(...);
} catch (std::runtime_error& er) {
    VLE_LOGF(er.what());
    // Clean up and return
}
```

### 4. Log Liberally

```cpp
VLE_LOGD("Creating engine with action ID: ", actionId);
```

### 5. Document JNI Functions

```cpp
/**
 * Creates the AndroidEngine instance.
 * 
 * @param surface - Android Surface for rendering
 * @param assetManager - Asset manager for loading resources
 * @param projectDirPath - Path to project directory (nullable)
 * @param actionId - Evidence ID for markers (nullable)
 * @param customModelPath - Custom PLY model path (nullable)
 */
```

---

## Conclusion

The JNI bridges in NFI-ScanApp provide efficient communication between Kotlin UI and native C++ engines:

- **Engine Bridge**: Real-time Vulkan rendering, user interaction, marker management
- **Minmap Bridge**: Heavy 3D reconstruction, COLMAP integration

**Key takeaways:**
- Static instances for singleton pattern
- Careful memory management (strings, arrays)
- Type conversions between JNI and C++
- Error handling with return codes and exceptions
- Thread safety through UI thread serialization

The bridges enable:
- 60 FPS rendering with Vulkan
- GPU-accelerated picking
- Background reconstruction processing
- Efficient data transfer between layers

For further details, see:
- [PickingSystem Documentation](PICKINGSYSTEM_DOCUMENTATION.md)
- [Import Model Feature](IMPORT_MODEL_FEATURE.md)
- [Android NDK JNI Guide](https://developer.android.com/ndk/guides/jni)
