# wgpu-host

A minimal WebGPU starter template using Rust and the `wgpu` library.

## Features

- **Cross-platform**: Works on Windows, macOS, and Linux
- **Modern Graphics**: Uses WebGPU API through the wgpu-rs library
- **Simple Setup**: Minimal boilerplate to get started with GPU programming
- **Window Management**: Integrated with winit for cross-platform windowing

## Prerequisites

- [Rust](https://www.rust-lang.org/tools/install) (latest stable version)
- A GPU with Vulkan, Metal, DX12, or WebGPU support

## Getting Started

### Build and Run

```bash
cargo run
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
├── Cargo.toml           # Project dependencies and configuration
└── README.md            # This file
```

## What's Included

This starter template includes:

1. **WebGPU Initialization**: Sets up a WebGPU instance, adapter, device, and queue
2. **Window Creation**: Creates a window using winit
3. **Surface Configuration**: Configures a surface for rendering
4. **Render Loop**: Basic event loop with clear color rendering
5. **Window Events**: Handles resize events and window close

## Customization

The template renders a solid color (dark blue) to the screen. You can customize this by:

1. **Change Clear Color**: Modify the RGB values in the `render()` method
2. **Add Shaders**: Create vertex and fragment shaders for custom rendering
3. **Add Geometry**: Create buffers for vertices and indices
4. **Add Textures**: Load and bind textures to your pipeline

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

1. Add shader files (WGSL format)
2. Create render pipelines with vertex and fragment shaders
3. Add vertex buffers for drawing shapes
4. Implement camera controls
5. Add texture loading and sampling

## Resources

- [wgpu Documentation](https://docs.rs/wgpu/)
- [WebGPU Specification](https://www.w3.org/TR/webgpu/)
- [Learn wgpu](https://sotrh.github.io/learn-wgpu/)

## License

See LICENSE file for details.