# VulkanLiteEngine

A custom-made render engine built for speed, performance, and portability across platforms. This engine is optimized for Vulkan, the only supported graphics driver, providing superior performance and cross-platform compatibility.

> [!WARNING]
> This library is compatible with `C++` 17 and onwards.

***

## Installation

### Prerequisites
- **C++ Compiler**: C++17 or later (MSVC, GCC, or Clang)
- **Vulkan SDK**: Latest Vulkan SDK installed
- **CMake**: Version 3.15 or higher
- **Python**: For shader compilation scripts
- **GLFW**: For window management (included in Libraries)

### Build Instructions

#### Windows
```bash
cd Engine
.\Generate.bat
# This will generate Visual Studio project files
```

#### Linux/macOS
```bash
cd Engine
chmod +x premake5
./premake5 gmake2
make
```

### Shader Compilation
Shaders are automatically compiled during the build process via `compile_shaders.bat` on Windows. Pre-compiled SPIR-V files (`.spv`) are included in the `App/shaders/` directory.

***

## Getting Started

### Basic Engine Initialization

```cpp
#include "EngineBackend/Device.hpp"
#include "EngineBackend/Window.hpp"
#include "Systems/Renderer.hpp"

int main() {
    // Create window
    std::unique_ptr<Window> window = createWindow(1280, 720, "VulkanLiteEngine");
    
    // Initialize Vulkan device
    Device device(*window);
    
    // Create renderer
    Renderer renderer(device, *window);
    
    // Main loop
    while (!window->shouldClose()) {
        renderer.beginFrame();
        // Render objects
        renderer.endFrame();
    }
    
    return 0;
}
```

### Creating and Rendering Objects

```cpp
#include "Systems/ObjectRenderSystem.hpp"
#include "EngineBackend/Model.hpp"

// Load a model
Model model = Model::createModelFromFile(device, "path/to/model.obj");

// Create render object
Object renderObject{};
renderObject.transform.translation = {0.0f, 0.0f, -2.5f};

// Render in the render system
ObjectRenderSystem renderSystem(device);
renderSystem.renderObjects(frameInfo, objects);
```

### Working with Point Clouds

```cpp
#include "Systems/PointCloudRenderSystem.hpp"

PointCloudRenderSystem pointCloudSystem(device);

// Load point cloud data
std::vector<glm::vec3> points; // Your point cloud vertices
std::vector<glm::vec3> colors; // Optional: per-point colors

// Render point cloud
pointCloudSystem.renderPointCloud(frameInfo, points, colors);
```

***

## Engine Architecture

The VulkanLiteEngine is organized into several modular components:

### Directory Structure

- **EngineBackend/**: Core Vulkan abstraction layer
  - Device management and initialization
  - Pipeline creation and management
  - Buffer and memory management
  - Descriptor sets for resource binding

- **EngineUtils/**: Utility functions and helpers
  - Memory alignment utilities
  - Threading and synchronization
  - Timer utilities for performance measurement
  - Vulkan helper functions

- **Systems/**: Render systems for different object types
  - Object rendering
  - Point cloud rendering
  - Lighting systems
  - Camera management

- **App/**: Example application
  - Shader sources (GLSL)
  - Pre-compiled shaders (SPIR-V)
  - Example implementation

### Core Components

#### Device (`Device.hpp`)
Manages Vulkan physical and logical devices, command pools, and queue operations.

#### Pipeline (`Pipeline.hpp`)
Handles graphics pipeline creation, shader loading, and graphics state management.

#### SwapChain (`SwapChain.hpp`)
Manages presentation and frame synchronization with Vulkan swap chain.

#### Model (`Model.hpp`)
Loads and manages 3D model data, supporting vertex and index buffers.

#### Camera (`Camera.hpp`)
Provides camera transformations (view and projection matrices).

#### Renderer (`Renderer.hpp`)
Main rendering interface that orchestrates all render systems and frame rendering.

### Render Systems

#### ObjectRenderSystem
Renders traditional 3D mesh objects with lighting and shading.

#### PointCloudRenderSystem
Specialized system for efficient point cloud rendering.

#### PointLightSystem
Handles dynamic point light calculations and rendering.

#### CameraSystem
Manages camera movement and view transformations.

***

## Supported Model File Extensions

The engine currently supports the following 3D model formats:

| Format | Extension | Status |
|--------|-----------|--------|
| Wavefront OBJ | `.obj` | ✅ Supported |
| Custom Binary Format | `.bin` | ✅ Supported |

**Note**: Model loading is handled through the `tinyobjloader` library, which efficiently parses OBJ files and converts them to optimized GPU-ready formats.

***

## Supported Platforms

The VulkanLiteEngine is designed for cross-platform compatibility:

| Platform | Status | Notes |
|----------|--------|-------|
| Windows (x64) | ✅ Full Support | MSVC recommended |
| Linux (x64) | ✅ Full Support | GCC/Clang |
| macOS | ⚠️ Partial Support | Vulkan MoltenVK required |
| Android | ✅ Full Support | NDK with Vulkan support |

### Platform-Specific Window Backends
- **Windows/Linux**: `GLFWWindow` - GLFW-based windowing
- **Android**: `AndroidWindow` - Native Android windowing

***

## Supported Shader Language

The engine uses **GLSL** (OpenGL Shading Language) for shader development:

### Shader Compilation Pipeline
- **Source Format**: GLSL 4.50 or higher
- **Compilation Target**: SPIR-V (Standard Portable Intermediate Representation)
- **Compiler**: `glslc` (included with Vulkan SDK)

### Included Shader Examples

| Shader | Type | Purpose |
|--------|------|---------|
| `simple_shader.vert/frag` | Vertex/Fragment | Basic mesh rendering |
| `point_light.vert/frag` | Vertex/Fragment | Point-lit object rendering |

### Custom Shader Development
```glsl
// Example vertex shader
#version 450

layout(location = 0) in vec3 position;
layout(location = 1) in vec3 color;
layout(location = 2) in vec3 normal;

layout(location = 0) out vec3 fragColor;

layout(binding = 0) uniform GlobalUbo {
    mat4 projection;
    mat4 view;
} ubo;

void main() {
    gl_Position = ubo.projection * ubo.view * vec4(position, 1.0);
    fragColor = color;
}
```

To compile custom shaders:
```bash
glslc shader.vert -o shader.vert.spv
glslc shader.frag -o shader.frag.spv
```

***

## Performance Considerations

### Optimization Features
- **Minimal Abstraction Overhead**: Direct Vulkan access where performance-critical
- **Memory Pooling**: Efficient memory allocation and reuse
- **Batch Rendering**: Optimized for rendering multiple objects per frame
- **Multithreading Support**: Utilizes `Threading` utilities for parallel tasks

### Best Practices
- Use point cloud rendering for large datasets (>100k vertices)
- Pre-load models at startup rather than during frame rendering
- Leverage the threading utilities for asset loading on separate threads
- Keep descriptor sets stable across frames for optimal GPU performance

***

## Troubleshooting

### Common Issues

**Vulkan Validation Errors**
- Ensure Vulkan SDK is properly installed
- Check that Vulkan drivers are up-to-date
- Enable validation layers for detailed error messages

**Shader Compilation Failures**
- Verify GLSL syntax and version compatibility
- Ensure `glslc` is in your system PATH
- Check for shader uniform/attribute mismatches with C++ code

**Performance Issues**
- Profile using Vulkan debugging tools
- Check GPU memory usage and fragmentation
- Optimize descriptor binding frequency

***

## Dependencies

| Dependency | Purpose | Location |
|------------|---------|----------|
| GLFW | Window management | `Libraries/include/GLFW/` |
| GLM | Math library | `Libraries/include/glm/` |
| tinyobjloader | OBJ file parsing | `Libraries/include/tinyobjloader/` |
| Vulkan SDK | Graphics API | System-wide installation |

***

## Building and Running Examples

```bash
# Build the project
cd Engine
./premake5 gmake2
make

# Run the example application
./bin/App
```

***

## Contributing

When extending the engine:

1. **Maintain separation of concerns**: Keep backend, utilities, and systems distinct
2. **Follow naming conventions**: Classes in PascalCase, functions in camelCase
3. **Document public APIs**: Add comments to new public functions/classes
4. **Profile changes**: Ensure modifications don't impact performance
5. **Test cross-platform**: Verify changes work on supported platforms

***

## License

Please see the `LICENSE` file for licensing information.

***

## Conclusion

VulkanLiteEngine provides a lightweight, high-performance rendering solution for applications requiring modern graphics with minimal overhead. By leveraging Vulkan's low-level API directly and supporting multiple platforms, it enables developers to create efficient, portable graphics applications. Whether rendering complex 3D scenes or processing point cloud data, the modular architecture and optimized rendering pipeline ensure excellent performance across all supported platforms.

**Key Takeaways:**
- High-performance Vulkan-based rendering
- Modular, extensible architecture
- Cross-platform support (Windows, Linux, macOS, Android)
- Specialized systems for diverse rendering needs
- Optimized for speed and minimal CPU overhead
