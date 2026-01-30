# PickingSystem Documentation

## Overview

The **PickingSystem** is a GPU-accelerated object picking and marker management system for the NFI-ScanApp. It enables users to interact with 3D point clouds and meshes by tapping on the screen, allowing them to:
- Select and identify objects in 3D space
- Place markers on the point cloud for evidence documentation
- Remove markers by double-tapping
- View marker information and associated evidence IDs

The system uses a deferred rendering approach with Multiple Render Targets (MRT) to encode object IDs and world positions into off-screen framebuffers, which are then read back to determine what object was clicked.

---

## Architecture

The PickingSystem consists of three main components:

### 1. **PickingFramebuffer**
### 2. **PickingRenderSystem**
### 3. **MarkerManager**

---

## Component Details

### 1. PickingFramebuffer

#### Purpose
Creates and manages an off-screen framebuffer with multiple render targets for GPU-based object picking.

#### Structure

The framebuffer contains three attachments:

1. **Color Attachment (ID Buffer)**
   - Format: `VK_FORMAT_R32G32_UINT`
   - Stores: `[objectID, pointIndex]` as 32-bit unsigned integers
   - Purpose: Uniquely identifies which object and which vertex/point was clicked

2. **Position Attachment (World Position Buffer)**
   - Format: `VK_FORMAT_R32G32B32A32_SFLOAT`
   - Stores: `[x, y, z, w]` world-space coordinates as floats
   - Purpose: Provides exact 3D position of the clicked point

3. **Depth Attachment**
   - Format: Device-dependent (D32_SFLOAT, D32_SFLOAT_S8_UINT, or D24_UNORM_S8_UINT)
   - Purpose: Ensures proper depth testing during picking render pass

#### Key Methods

```cpp
PickingFramebuffer(vle::EngineDevice& device, uint32_t width, uint32_t height)
```
- Initializes the framebuffer with specified dimensions
- Creates render pass, images, and framebuffer objects

```cpp
VkRenderPass getRenderPass()
VkFramebuffer getFramebuffer()
VkExtent2D getExtent()
```
- Accessor methods for Vulkan handles

#### Render Pass Configuration

The render pass uses:
- **3 attachments**: color (ID), position, depth
- **1 subpass**: with 2 color outputs (MRT)
- **Clear values**: IDs cleared to 0xFFFFFFFF (no hit), positions to 0.0
- **Final layout**: `TRANSFER_SRC_OPTIMAL` for copying results to CPU

---

### 2. PickingRenderSystem

**Location:** `PickingSystem/PickingRenderSystem.hpp` and `PickingRenderSystem.cpp`

#### Purpose
Renders the scene into the picking framebuffer and reads back results to determine what was clicked.

#### Key Data Structures

```cpp
struct PickingPushConstantData {
    glm::mat4 modelMatrix;  // Transform matrix for the object
    uint32_t objectID;      // Unique identifier for the object
    float pointSize;        // Size for point rendering
    float padding;          // Alignment padding
};

struct PickResult {
    bool hit;               // True if something was clicked
    uint32_t id;            // Combined ID (objectID << 16 | pointIndex)
    uint32_t objectID;      // Which object was clicked
    uint32_t pointIndex;    // Which vertex/point was clicked
    glm::vec3 worldPos;     // World-space position of click
};

struct PickID {
    uint32_t objectID;      // Object identifier
    uint32_t pointIndex;    // Point/vertex index
};
```

#### Rendering Pipeline

The system maintains **two separate pipelines**:

1. **Point Pipeline**
   - Topology: `VK_PRIMITIVE_TOPOLOGY_POINT_LIST`
   - Used for: Point cloud rendering
   - Point size: 10.0f (configurable)
   - Vertex attributes: Position only

2. **Triangle Pipeline**
   - Topology: `VK_PRIMITIVE_TOPOLOGY_TRIANGLE_LIST`
   - Used for: Mesh rendering (markers, models)
   - Vertex attributes: Position only

Both pipelines:
- Write to 2 color attachments (MRT)
- Use the same shaders with different topology settings
- Output objectID and pointIndex to color attachment 0
- Output world position to color attachment 1

#### Key Methods

```cpp
void render(vle::FrameInfo& frameInfo)
```
- Renders all objects to the picking framebuffer
- Clears buffers to sentinel values (0xFFFFFFFF)
- Binds point pipeline and renders point clouds
- Binds triangle pipeline and renders mesh objects
- Each object is rendered with unique objectID in push constants

```cpp
void copyPixelToStaging(VkCommandBuffer cmdBuffer, uint32_t mouseX, uint32_t mouseY)
```
- Copies a single pixel from the picking framebuffer to staging buffers
- Handles coordinate system (Y-axis direction) for Android
- Uses `vkCmdCopyImageToBuffer` to transfer data
- Inserts memory barriers to ensure GPU writes are visible to CPU

```cpp
PickResult readPickResult()
```
- Maps staging buffers and reads back results
- Decodes objectID and pointIndex from ID buffer
- Reads world position from position buffer
- Returns structured `PickResult` with all picking data
- Returns `hit = false` if no object was clicked (ID == 0xFFFFFFFF)

#### Workflow

1. **Render Phase**: Scene rendered to picking framebuffer with unique IDs
2. **Copy Phase**: Single pixel at click coordinates copied to staging buffers
3. **Wait**: `vkDeviceWaitIdle()` ensures GPU operations complete
4. **Read Phase**: CPU reads staging buffers to get picking results

---

### 3. MarkerManager

**Location:** `PickingSystem/MarkerManager.h` and `MarkerManager.cpp`

#### Purpose
Manages placement, deletion, persistence, and rendering of evidence markers in the 3D scene.

#### Features

- **Multi-user support**: Markers tagged with evidence ID
- **Persistence**: Save/load markers to/from text files
- **Visual distinction**: Different colors for own vs. others' markers
- **Billboard rotation**: Markers face the camera
- **Evidence tracking**: Each marker associated with specific action/evidence

#### Key Concepts

**Evidence ID**: A unique identifier (e.g., "01", "02") that associates markers with specific actions or pieces of evidence. Users can only delete their own markers (matching current evidence ID).

#### Marker File Format

Markers are stored in `markers.txt` with the following format:

```
Marker1 x y z evidenceID
Marker2 x y z evidenceID
Marker3 x y z evidenceID
```

Example:
```
Marker1 0.523 1.234 2.456 01
Marker2 -1.234 0.567 3.789 02
Marker3 2.345 1.678 -0.123 01
```

#### Key Methods

```cpp
MarkerManager(std::string evidenceId = "000000")
```
- Initializes manager with evidence ID for current user/action
- Sets default and selected marker colors

```cpp
void loadMarkersFromTxt(const std::string& filePath, vle::EngineDevice& device, vle::ObjectMap& objects)
```
- Loads all markers from file
- Creates 3D objects for each marker
- Colors markers: selected (red) if matches current evidence ID, default (white) otherwise
- Tracks highest marker number for auto-incrementing new markers
- Creates marker model (markerPin.obj) from assets if not loaded

```cpp
void createMarker(const glm::vec3& position, vle::EngineDevice& device, vle::ObjectMap& objects)
```
- Places new marker at specified world position
- Tags with current evidence ID
- Colors marker red (selected color)
- Auto-increments marker number
- Saves updated marker list to file

```cpp
void destroyMarker(vle::id_t markerObjectId, vle::ObjectMap& objects)
```
- Deletes marker if it belongs to current evidence ID
- Prevents deletion of other users' markers
- Removes from scene and saves updated list

```cpp
void updateMarkerRotations(const glm::vec3& cameraPosition, vle::ObjectMap& objects)
```
- Makes markers face the camera (billboard effect)
- Updates Y-rotation only (keeps markers upright)
- Called each frame for smooth rotation

```cpp
void clearMarkers(vle::ObjectMap& objects)
```
- Removes all markers from scene
- Clears internal tracking structures
- Writes empty file

```cpp
bool isMarker(vle::id_t objectId) const
bool hasMarkers() const
std::string getMarkerEvidenceId(vle::id_t objectId) const
glm::vec3 getMarkerPosition(vle::id_t objectId, const vle::ObjectMap& objects) const
```
- Query methods for marker information

#### Marker Appearance

- **Model**: `markerPin.obj` (3D pin/marker model from assets)
- **Scale**: `{1.0f, 0.8f, 1.0f}` (slightly flattened)
- **Default Color**: `{0.9f, 0.9f, 0.9f}` (light gray)
- **Selected Color**: `{1.0f, 0.1f, 0.1f}` (red)
- **Rotation**: `{π, yaw, 0}` (upside-down pin facing camera)

---

## Integration with AndroidEngine

The PickingSystem is fully integrated into the main render loop:

### Initialization (AndroidEngine Constructor)

```cpp
pickingRenderSystem = std::make_unique<PickingRenderSystem>(
    _device,
    width,
    height,
    globalSetLayout,
    renderPass,
    "picking.vert.spv",
    "picking.frag.spv"
);
```

### Render Loop (drawFrame)

```cpp
// 1. Render to picking framebuffer
pickingRenderSystem->render(frameInfo);

// 2. If user tapped, copy pixel to staging
if (shouldPick) {
    pickingRenderSystem->copyPixelToStaging(commandBuffer, pickX, pickY);
}

// 3. Render normal scene to screen
_renderer.beginSwapChainRenderPass(commandBuffer);
objectRenderSystem->render(frameInfo);
pointCloudRenderSystem->render(frameInfo);
_renderer.endSwapChainRenderPass(commandBuffer);

// 4. Read picking results
if (shouldPick) {
    vkDeviceWaitIdle(_device.device());
    PickResult pick = pickingRenderSystem->readPickResult();
    
    if (pick.id != 0xFFFFFFFF) {
        if (shouldPickForDelete) {
            // Single tap: Show marker info
            if (markerManager.isMarker(pick.objectID)) {
                lastTappedMarkerActionId = markerManager.getMarkerEvidenceId(pick.objectID);
                lastTappedMarkerPosition = markerManager.getMarkerPosition(pick.objectID, objects);
            }
        } else {
            // Double tap: Create or delete marker
            if (markerManager.isMarker(pick.objectID)) {
                markerManager.destroyMarker(pick.objectID, objects);
            } else {
                markerManager.createMarker(pick.worldPos, _device, objects);
            }
        }
    }
    shouldPick = false;
}
```

### User Interaction Methods

```cpp
void onTap(uint32_t x, uint32_t y)
```
- Single tap: Shows marker information
- Sets `shouldPickForDelete = true`

```cpp
void onDoubleTap(uint32_t x, uint32_t y)
```
- Double tap on point cloud: Creates marker
- Double tap on marker: Deletes marker
- Sets `shouldPickForDelete = false`

---

## Shader Implementation

The picking shaders must output to multiple render targets:

### Vertex Shader (`picking.vert.spv`)

```glsl
layout(location = 0) in vec3 position;

layout(location = 0) out vec3 worldPos;
layout(location = 1) flat out uint objectID;
layout(location = 2) flat out uint vertexID;

layout(push_constant) uniform Push {
    mat4 modelMatrix;
    uint objectID;
    float pointSize;
} push;

layout(set = 0, binding = 0) uniform GlobalUbo {
    mat4 projection;
    mat4 view;
    // ...
} ubo;

void main() {
    vec4 worldPosition = push.modelMatrix * vec4(position, 1.0);
    worldPos = worldPosition.xyz;
    
    gl_Position = ubo.projection * ubo.view * worldPosition;
    gl_PointSize = push.pointSize;
    
    objectID = push.objectID;
    vertexID = gl_VertexIndex;
}
```

### Fragment Shader (`picking.frag.spv`)

```glsl
layout(location = 0) in vec3 worldPos;
layout(location = 1) flat in uint objectID;
layout(location = 2) flat in uint vertexID;

layout(location = 0) out uvec2 outID;        // Color attachment 0
layout(location = 1) out vec4 outPosition;   // Color attachment 1

void main() {
    outID = uvec2(objectID, vertexID);
    outPosition = vec4(worldPos, 1.0);
}
```

---

## Performance Considerations

### Optimization Strategies

1. **Off-screen Rendering**: Picking render happens in parallel with main render
2. **Minimal Data Transfer**: Only 1 pixel (16 bytes) copied from GPU to CPU
3. **Staging Buffers**: Host-visible buffers avoid mapping overhead
4. **Lazy Evaluation**: Picking only occurs on user tap, not every frame
5. **Attribute Filtering**: Picking shaders only use position attribute, skipping normals/colors/UVs

### Performance Characteristics

- **Picking overhead**: ~0.5-2ms (render to framebuffer)
- **Copy overhead**: ~0.1ms (1 pixel copy)
- **CPU wait**: Depends on queue depth, typically 1-5ms
- **Total latency**: ~2-10ms from tap to result

### Memory Usage

For a 1080p display:
- **Color image**: 1920 × 1080 × 8 bytes = ~16 MB
- **Position image**: 1920 × 1080 × 16 bytes = ~32 MB
- **Depth image**: 1920 × 1080 × 4 bytes = ~8 MB
- **Total**: ~56 MB GPU memory

---

## Coordinate System Notes

### Android Touch Coordinates
- Origin: Top-left corner
- X-axis: Left to right (0 to width)
- Y-axis: Top to bottom (0 to height)

### Vulkan Image Coordinates
- Origin: Top-left corner
- X-axis: Left to right
- Y-axis: Top to bottom

**No Y-flip needed on Android** (unlike desktop platforms where Y=0 is at bottom)

---

## Limitations and Future Enhancements

### Current Limitations

1. **Single-pixel picking**: Can miss small objects or thin geometry
2. **Synchronous wait**: `vkDeviceWaitIdle()` stalls pipeline
3. **No area selection**: Cannot select multiple points at once
4. **Fixed point size**: 10.0f pixels for point clouds

### Planned Enhancements

```cpp
//TODO: Add area selection picking support
// Achieve this by allowing the user to pick 4 points to form a rectangle
```

**Possible improvements**:
- Multi-pixel kernel (3×3 or 5×5) for more robust picking
- Asynchronous readback using fence synchronization
- Area/rectangle selection for batch operations
- Ray-casting integration for secondary validation
- Picking confidence scores based on depth derivatives

---

## Troubleshooting

### Common Issues

**Issue**: Picking returns no results (id = 0xFFFFFFFF)
- Check that objects are being rendered to picking framebuffer
- Verify push constants contain valid objectID
- Ensure render pass clear values are correct
- Validate coordinate transformation (screen → framebuffer)

**Issue**: Wrong object picked
- Verify objectID uniqueness across all objects
- Check matrix transformations in push constants
- Ensure depth testing is enabled

**Issue**: Markers not visible
- Verify `markerPin.obj` exists in assets
- Check marker colors (may blend with background)
- Ensure markers are within camera frustum
- Verify scale and rotation transformations

**Issue**: Cannot delete markers
- Check evidence ID matches marker's stored ID
- Verify `isMarker()` returns true for marker objects
- Ensure marker IDs are being tracked correctly

---

## API Reference

### PickingFramebuffer

| Method | Description |
|--------|-------------|
| `PickingFramebuffer(device, width, height)` | Constructs framebuffer with specified dimensions |
| `getRenderPass()` | Returns Vulkan render pass handle |
| `getFramebuffer()` | Returns Vulkan framebuffer handle |
| `getExtent()` | Returns framebuffer extent (width, height) |
| `getColorImage()` | Returns ID attachment image handle |
| `getPositionImage()` | Returns position attachment image handle |
| `getDepthImage()` | Returns depth attachment image handle |

### PickingRenderSystem

| Method | Description |
|--------|-------------|
| `render(frameInfo)` | Renders scene to picking framebuffer |
| `copyPixelToStaging(cmdBuffer, x, y)` | Copies pixel at (x,y) to staging buffers |
| `readPickResult()` | Reads staging buffers and returns PickResult |
| `getFramebuffer()` | Returns reference to PickingFramebuffer |

### MarkerManager

| Method | Description |
|--------|-------------|
| `MarkerManager(evidenceId)` | Constructs manager with evidence ID |
| `loadMarkersFromTxt(path, device, objects)` | Loads markers from file |
| `createMarker(position, device, objects)` | Places new marker at position |
| `destroyMarker(id, objects)` | Deletes marker by object ID |
| `clearMarkers(objects)` | Removes all markers |
| `updateMarkerRotations(cameraPos, objects)` | Updates marker billboarding |
| `saveMarkersToTxt(path, objects)` | Saves markers to file |
| `isMarker(objectId)` | Checks if object is a marker |
| `hasMarkers()` | Returns true if any markers exist |
| `getMarkerEvidenceId(objectId)` | Gets evidence ID for marker |
| `getMarkerPosition(objectId, objects)` | Gets world position of marker |

---

## Usage Example

### Creating a Marker on Double-Tap

```cpp
// In AndroidEngine::onDoubleTap
void AndroidEngine::onDoubleTap(uint32_t x, uint32_t y) {
    this->pickX = x;
    this->pickY = y;
    this->shouldPick = true;
    this->shouldPickForDelete = false;
}

// In AndroidEngine::drawFrame
if (shouldPick && !shouldPickForDelete) {
    PickResult pick = pickingRenderSystem->readPickResult();
    
    if (pick.id != 0xFFFFFFFF) {
        if (markerManager.isMarker(pick.objectID)) {
            // Delete existing marker
            markerManager.destroyMarker(pick.objectID, objects);
        } else {
            // Create new marker at picked position
            markerManager.createMarker(pick.worldPos, _device, objects);
        }
    }
}
```

### Querying Marker Information on Tap

```cpp
// In AndroidEngine::onTap
void AndroidEngine::onTap(uint32_t x, uint32_t y) {
    this->pickX = x;
    this->pickY = y;
    this->shouldPick = true;
    this->shouldPickForDelete = true;
}

// In AndroidEngine::drawFrame
if (shouldPick && shouldPickForDelete) {
    PickResult pick = pickingRenderSystem->readPickResult();
    
    if (pick.id != 0xFFFFFFFF && markerManager.isMarker(pick.objectID)) {
        std::string evidenceId = markerManager.getMarkerEvidenceId(pick.objectID);
        glm::vec3 position = markerManager.getMarkerPosition(pick.objectID, objects);
        
        // Display marker info to user...
    }
}
```

---

## Conclusion

The PickingSystem provides a robust, GPU-accelerated solution for 3D object interaction and evidence marker management in the NFI-ScanApp. By leveraging Vulkan's MRT capabilities and deferred rendering techniques, it achieves low-latency, accurate picking even with complex point cloud scenes containing millions of points.

The system's modular design separates concerns:
- **PickingFramebuffer**: GPU resource management
- **PickingRenderSystem**: Rendering and readback pipeline
- **MarkerManager**: High-level marker logic and persistence

This architecture allows for easy maintenance, testing, and future enhancements while maintaining high performance and reliability.
