# Minmap - Structure from Motion (SfM) Module

A high-performance **Structure from Motion** (SfM) and **3D reconstruction** library designed specifically for mobile and embedded platforms. Minmap provides a comprehensive pipeline for extracting 3D point clouds from a series of 2D images using state-of-the-art computer vision techniques.

> [!WARNING]
> This library is compatible with `C++` 17 and onwards. Requires COLMAP backend for core SfM functionality.

> [!NOTE]
> This module is optimized for mobile deployment and supports only CPU-accelerated feature extraction.

***

## Overview

Minmap is a wrapper and extension library built on top of COLMAP (Structure from Motion library) that provides:

- **Feature Extraction**: SIFT-based feature detection and descriptor extraction
- **Feature Matching**: Exhaustive or spatial feature matching between image pairs
- **Incremental Reconstruction**: Incremental Structure from Motion pipeline
- **Model Conversion**: Output model format conversion for visualization and analysis
- **Mobile Optimization**: Optimized for Android and embedded Linux platforms

***

## Installation

### Prerequisites

- **C++ Compiler**: GCC/Clang with C++17 support or later
- **CMake**: Version 3.18+

### Build Instructions

```bash
# Clone the repository
git clone https://github.com/JVP11292021/NFI-ScanApp-PD
cd NFI-ScanApp-PD/UI/app/src/main/cpp

# Create build directory
mkdir build && cd build

# Configure with CMake
cmake ..

# Build the library
cmake --build . --config Release

# Install (optional)
cmake --install .
```

### CMake Integration

To use Minmap in your project:

```cmake
find_package(minmap REQUIRED)
target_link_libraries(your_target minmap)
```

***

## Getting Started

### Basic Usage

```cpp
#include "minmap.hpp"

// Initialize the reconstruction engine
std::string datasetPath = "/path/to/images";
std::string databasePath = "/path/to/database.db";

minmap::ReconstructionEngine engine(datasetPath, databasePath);

// Step 1: Extract features
engine.extractFeatures(
    -1,  // Auto camera mode
    "l1_root",  // Descriptor normalization
    ""   // Image list path
);

// Step 2: Match features
engine.matchFeatures();

// Step 3: Reconstruct 3D model
engine.reconstruct(
    "/path/to/output",
    "",   // Input path
    "",   // Image list path
    true  // Fix existing frames
);

// Step 4: Convert model format
engine.mapModel(
    "/path/to/reconstruction",
    "/path/to/output/model",
    "ply",  // Output format
    false   // Skip distortion correction
);
```

### Example Workflow

```cpp
#include "minmap.hpp"

int main() {
    try {
        std::string dataset = "/storage/images";
        std::string database = "/storage/reconstruction.db";
        
        minmap::ReconstructionEngine engine(dataset, database);
        
        // Extract SIFT features from all images
        std::int8_t status = engine.extractFeatures();
        if (status != 0) {
            std::cerr << "Feature extraction failed" << std::endl;
            return -1;
        }
        
        // Match features between image pairs
        status = engine.matchFeatures();
        if (status != 0) {
            std::cerr << "Feature matching failed" << std::endl;
            return -1;
        }
        
        // Perform SfM reconstruction
        status = engine.reconstruct("/storage/output");
        if (status != 0) {
            std::cerr << "Reconstruction failed" << std::endl;
            return -1;
        }
        
        // Convert to exportable format
        engine.mapModel(
            "/storage/output",
            "/storage/final_model",
            "ply"
        );
        
        std::cout << "Reconstruction complete!" << std::endl;
        return 0;
    } catch (const std::exception& e) {
        std::cerr << "Error: " << e.what() << std::endl;
        return -1;
    }
}
```

***

## Engine Architecture

### Module Structure

```
minmap/
├── minmap.hpp                 # Main header - includes all modules
├── minmap_defs.hpp            # Common definitions and macros
├── ReconstructionEngine.hpp   # Main orchestration class
├── ReconstructionEngine.cpp   # Engine implementation
├── Feature.hpp                # Feature extraction interface
├── Feature.cpp                # Feature extraction implementation
├── SfM.hpp                    # Structure from Motion interface
├── SfM.cpp                    # SfM implementation
├── MapModel.hpp               # Model conversion interface
├── MapModel.cpp               # Model conversion implementation
└── README.md                  # This file
```

### Core Components

#### 1. **ReconstructionEngine** (Main Class)

The orchestration class that manages the entire reconstruction pipeline.

```cpp
class ReconstructionEngine {
public:
    explicit ReconstructionEngine(std::string& datasetPath, std::string& databasePath);
    
    // Feature extraction pipeline
    std::int8_t extractFeatures(
        int camera_mode = -1,
        const std::string& descriptor_normalization = "l1_root",
        const std::string& image_list_path = "");
    
    // Feature matching pipeline
    std::int8_t matchFeatures();
    
    // SfM reconstruction pipeline
    std::int8_t reconstruct(
        const std::string& output_path,
        const std::string& input_path = "",
        const std::string& image_list_path = "",
        bool fix_existing_frames = true);
    
    // Model format conversion
    std::int8_t mapModel(
        const std::string& input_path,
        const std::string& output_path,
        const std::string& output_type,
        bool skip_distortion = false);
};
```

#### 2. **Feature Extraction Module** (Feature.hpp/cpp)

Handles SIFT feature detection and descriptor extraction.

- **Supported Modes**:
  - `AUTO`: Automatically identify camera from EXIF tags
  - `SINGLE`: Single camera for all images
  - `PER_FOLDER`: One camera per folder
  - `PER_IMAGE`: Unique camera for each image

- **Key Functions**:
  - `RunFeatureExtractor()`: Main feature extraction pipeline
  - `UpdateImageReaderOptionsFromCameraMode()`: Configure camera detection
  - `VerifySiftGPUParams()`: Validate GPU parameters
  - `VerifyCameraParams()`: Validate camera configuration

#### 3. **Feature Matching Module** (Feature.hpp/cpp)

Matches detected features between image pairs.

- **Algorithms**: Exhaustive matching with geometric verification
- **Key Function**: `RunExhaustiveMatcher()`: Exhaustively match all image pairs

#### 4. **Structure from Motion Module** (SfM.hpp/cpp)

Performs incremental 3D reconstruction from matched features.

- **Pipeline**: Incremental mapper with bundle adjustment
- **Key Function**: `RunMapper()`: Main SfM reconstruction pipeline
- **Output**: Sparse point cloud with camera poses

#### 5. **Model Conversion Module** (MapModel.hpp/cpp)

Converts reconstruction output to various formats.

- **Key Function**: `RunModelConverter()`: Convert reconstruction models
- **Features**: Format conversion, distortion correction

### Data Flow

```
Input Images
     ↓
[Feature Extraction] → Features Database
     ↓
[Feature Matching] → Feature Matches Database
     ↓
[SfM Reconstruction] → Sparse Point Cloud + Camera Poses
     ↓
[Model Conversion] → Exportable Model (PLY, OBJ, etc.)
```

### Namespace Organization

All Minmap classes are organized under the `minmap` namespace:

```cpp
namespace minmap {
    class ReconstructionEngine { /* ... */ };
}

// Usage
minmap::ReconstructionEngine engine(dataset, database);
```

***

## Configuration and Parameters

### Camera Modes

| Mode | Description | Use Case |
|------|-------------|----------|
| `AUTO` (0) | Identifies camera from EXIF metadata | Standard photography |
| `SINGLE` (1) | Single camera for all images | Known/fixed camera |
| `PER_FOLDER` (2) | One camera per folder | Multi-camera setup |
| `PER_IMAGE` (3) | Unique camera per image | Diverse camera devices |

### Feature Extraction Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `camera_mode` | -1 (AUTO) | Camera identification mode |
| `descriptor_normalization` | "l1_root" | Feature descriptor normalization |
| `image_list_path` | "" | Optional image list file |

### Reconstruction Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `output_path` | Required | Output directory for reconstruction |
| `input_path` | "" | Input reconstruction path (for incremental) |
| `image_list_path` | "" | Optional image list file |
| `fix_existing_frames` | true | Fix camera poses from input reconstruction |

### Model Conversion Parameters

| Parameter | Description |
|-----------|-------------|
| `input_path` | Input reconstruction directory |
| `output_path` | Output model path |
| `output_type` | Format: "ply", "obj", "las", etc. |
| `skip_distortion` | Skip lens distortion correction |

***

## Supported File Formats

### Input Image Formats

- **JPEG**: `.jpg`, `.jpeg`
- **PNG**: `.png`
- **BMP**: `.bmp`
- **TIFF**: `.tif`, `.tiff` (with EXIF support)

### Output Model Formats

| Format | Extension | Description |
|--------|-----------|-------------|
| PLY | `.ply` | Point cloud format (recommended) |
| OBJ | `.obj` | Mesh format |
| LAS | `.las` | LiDAR data format |
| LAZ | `.laz` | Compressed LAS |

***

## Supported Platforms

| Platform | Architecture | Status | Notes |
|----------|-------------|--------|-------|
| **Android** | ARMv8 (ARM64) | ✅ Fully Supported | Optimized for mobile |
| **Linux** | x86_64, ARMv7/v8 | ✅ Fully Supported | Desktop and embedded |
| **iOS** | ARM64 | ⚠️ Partial | Requires additional build configuration |
| **Windows** | x86_64 | ⚠️ Partial | Experimental support |

### Android Specific

```gradle
android {
    defaultConfig {
        ndk {
            abiFilters 'arm64-v8a'  // Recommended for mobile SfM
        }
    }
}
```

***

## Supported Shader Language

Minmap does **NOT** use shaders as it's a purely computational library for 3D reconstruction. However:

- **COLMAP Backend**: Uses CPU-based algorithms
- **GPU Acceleration**: CUDA for feature extraction (optional)
- **Graphics Output**: When visualizing results, use:
  - **GLSL**: For real-time visualization
  - **HLSL**: For Windows visualization
  - **Metal**: For iOS visualization

***

## Performance Optimization

### Mobile Optimization Tips

1. **Image Resolution**: Reduce input images to 1000x1000 max for faster processing
2. **Feature Density**: Adjust SIFT parameters for density vs. accuracy tradeoff
3. **Threading**: Minmap uses multi-threading; configure thread count appropriately
4. **Memory**: Monitor heap usage during reconstruction, especially on embedded devices

### Typical Performance Metrics

| Phase | Time (11 images, 1000x1000) | Memory |
|-------|-----|--------|
| Feature Extraction | 2-5 seconds | 100-200 MB |
| Feature Matching | 1-2 seconds | 50-100 MB |
| SfM Reconstruction | 30-120 seconds | 200-500 MB |
| Model Conversion | 1-5 seconds | 50-100 MB |

***

## Common Issues and Solutions

### Feature Extraction Fails

```
Issue: "No good initial image pair found"
Solution: 
- Ensure images have sufficient overlap (>30%)
- Check image quality and resolution
- Verify EXIF metadata for camera info
```

### Low 3D Points

```
Issue: "Reconstruction summary: 3 registered frames, 0 3D points"
Solution:
- Increase camera motion between shots
- Improve lighting conditions
- Use higher resolution images
- Adjust triangulation angle threshold
```

### Memory Issues

```
Issue: "Out of memory during reconstruction"
Solution:
- Reduce image resolution
- Process in batches
- Use incremental reconstruction
- Enable swap space on embedded systems
```

***

## Dependencies

### Required

- **COLMAP** - Structure from Motion library
- **Boost** - C++ libraries (filesystem, system)
- **OpenCV** - Computer vision (3.4+)
- **Eigen** - Linear algebra

### Optional

- **CUDA** - GPU acceleration for feature extraction
- **Ceres Solver** - Non-linear optimization (included in COLMAP)

### Development

- **CMake** 3.18+
- **Git** - Version control
- **Doxygen** - Documentation generation

***

## API Reference

### ReconstructionEngine Class

#### Constructor
```cpp
explicit ReconstructionEngine(std::string& datasetPath, std::string& databasePath);
```

#### Methods

**extractFeatures()**
```cpp
std::int8_t extractFeatures(
    int camera_mode = -1,
    const std::string& descriptor_normalization = "l1_root",
    const std::string& image_list_path = "");
```
- **Returns**: 0 on success, non-zero on failure

**matchFeatures()**
```cpp
std::int8_t matchFeatures();
```
- **Returns**: 0 on success, non-zero on failure

**reconstruct()**
```cpp
std::int8_t reconstruct(
    const std::string& output_path,
    const std::string& input_path = "",
    const std::string& image_list_path = "",
    bool fix_existing_frames = true);
```
- **Returns**: 0 on success, non-zero on failure

**mapModel()**
```cpp
std::int8_t mapModel(
    const std::string& input_path,
    const std::string& output_path,
    const std::string& output_type,
    bool skip_distortion = false);
```
- **Returns**: 0 on success, non-zero on failure

***

## Best Practices

1. **Validate Input**: Always check image count and quality before reconstruction
2. **Incremental Processing**: For large datasets, use incremental reconstruction
3. **Error Handling**: Check return codes and handle failures gracefully
4. **Memory Management**: Monitor and manage memory for embedded systems
5. **Testing**: Test with known datasets before processing user data

***

## Contributing

To contribute to Minmap:

1. Follow C++17 standard and style guidelines
2. Add unit tests for new features
3. Update documentation and this README
4. Submit pull requests with detailed descriptions

***

## License

Minmap is part of the NFI-ScanApp-PD project. See project LICENSE file for details.

***

## References

- **COLMAP**: https://colmap.github.io/
- **SIFT**: Lowe, D. G. (2004). "Distinctive Image Features from Scale-Invariant Keypoints"
- **Bundle Adjustment**: Triggs, B., et al. (2000). "Bundle Adjustment - A Modern Synthesis"

***

## Troubleshooting and Support

For issues and questions:

1. Check the **Common Issues and Solutions** section above
2. Review COLMAP documentation: https://colmap.github.io/
3. Check logs in the database directory: `<database_path>/logs/`
4. Enable verbose logging for debugging

***

## Conclusion

Minmap provides a production-ready Structure from Motion pipeline optimized for mobile and embedded platforms. By following this guide and leveraging the provided examples, you can efficiently create 3D reconstructions from image sequences. For advanced use cases, refer to the COLMAP documentation and explore the source code comments for additional configuration options.

**Happy Reconstructing! 🎯**
