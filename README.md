# wgpu-host

A minimal WebGPU starter template using Rust and the `wgpu` library.

## Features

- **Cross-platform**: Works on Windows, macOS, and Linux
- **Modern Graphics**: Uses WebGPU API through the wgpu-rs library
- **Simple Setup**: Minimal boilerplate to get started with GPU programming
- **Window Management**: Integrated with winit for cross-platform windowing
- **Examples**: Includes a triangle rendering example with shaders

## Prerequisites

- [Rust](https://www.rust-lang.org/tools/install) (latest stable version)
- A GPU with Vulkan, Metal, DX12, or WebGPU support

## Getting Started

### Build and Run

Run the basic application (displays a blue background):
```bash
cargo run
```

Run the triangle example (displays a pink triangle):
```bash
cargo run --example triangle
```

### Build for Release

```bash
cargo build --release
```

## Project Structure

```
wgpu-host/
├── src/
│   └── main.rs          # Main application with WebGPU initialization
├── examples/
│   └── triangle.rs      # Example showing triangle rendering with shaders
├── Cargo.toml           # Project dependencies and configuration
└── README.md            # This file
```

## What's Included

### Basic Application (`main.rs`)
- WebGPU initialization: Sets up instance, adapter, device, and queue
- Window creation using winit
- Surface configuration for rendering
- Render loop with clear color (dark blue background)
- Window event handling (resize, close)

### Triangle Example (`triangle.rs`)
- WGSL shader code for vertex and fragment shaders
- Render pipeline creation
- Triangle geometry rendered using vertex indices
- Pink colored triangle on blue background

## Customization

The template provides a foundation that you can customize by:

1. **Change Clear Color**: Modify the RGB values in the `render()` method
2. **Add Shaders**: Create vertex and fragment shaders (see triangle example)
3. **Add Geometry**: Create buffers for vertices and indices
4. **Add Textures**: Load and bind textures to your pipeline
5. **Add Uniforms**: Create bind groups for passing data to shaders

## Dependencies

- `wgpu` - WebGPU implementation in Rust
- `winit` - Cross-platform window creation and management
- `pollster` - Minimal async executor for blocking on futures
- `env_logger` - Logging implementation
- `log` - Logging facade

## Controls

- **ESC**: Close the window
- **Close Button**: Close the window

## Next Steps

To extend this template:

1. Add vertex buffers with custom geometry
2. Implement camera controls and transformations
3. Add texture loading and sampling
4. Create bind groups for uniforms
5. Implement lighting and materials
6. Add compute shaders for GPU computations

## Resources

- [wgpu Documentation](https://docs.rs/wgpu/)
- [WebGPU Specification](https://www.w3.org/TR/webgpu/)
- [Learn wgpu](https://sotrh.github.io/learn-wgpu/)
- [WGSL Specification](https://www.w3.org/TR/WGSL/)

## License

See LICENSE file for details.