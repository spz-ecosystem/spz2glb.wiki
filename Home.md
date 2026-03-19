# spz2glb Wiki

Welcome to spz2glb - SPZ to GLB Converter!

## Table of Contents

### Getting Started
- [[Home]] - Welcome page
- [[Installation]] - Installation guide
- [[Quick Start]] - Quick start guide

### Usage
- [[Usage]] - Command line usage
- [[Verification]] - Three-layer verification
- [[Batch Processing]] - Batch processing

### Technical
- [[SPZ Format]] - SPZ file format
- [[GLB Structure]] - GLB file structure
- [[Extensions]] - KHR_gaussian_splatting_compression_spz_2

### Advanced
- [[Performance]] - Performance optimization
- [[Troubleshooting]] - Troubleshooting
- [[FAQ]] - FAQ

### Development
- [[Building]] - Building from source
- [[Testing]] - Testing
- [[Contributing]] - Contributing

---

## Quick Links

- **GitHub Repo**: https://github.com/spz-ecosystem/spz2glb
- **Releases**: https://github.com/spz-ecosystem/spz2glb/releases
- **Issues**: https://github.com/spz-ecosystem/spz2glb/issues
- **Online Version (WASM)**: https://spz-ecosystem.github.io/spz2glb/

---

## Online Version (WASM)

**No installation required - convert SPZ files directly in your browser!**

Visit: https://spz-ecosystem.github.io/spz2glb/

### Features

- Convert SPZ to GLB directly in browser
- No file upload - all processing happens locally
- Works on Windows, macOS, Linux, and mobile browsers
- Clean drag-and-drop interface

### Privacy

All conversion happens locally in your browser. Your files are never uploaded to any server.

---

## Latest Version

Current version: **v1.1.0**

- C++17 compatible
- Zero warning compilation
- Cross-platform (Windows/Linux/macOS)
- **WASM support** - Run in browser
- Three-layer verification
- CI/CD automated builds

---

## What is spz2glb?

spz2glb is a high-performance SPZ to GLB converter:

- **SPZ Format**: Gaussian Splatting compression format
- **GLB Output**: glTF 2.0 binary format
- **SPZ_2 Extension**: KHR_gaussian_splatting_compression_spz_2
- **Lossless Conversion**: Compression stream mode preserves data
- **Cross-Platform**: Windows, Linux, macOS support
- **WASM**: Run directly in browser

---

## Key Features

1. **High Performance**
   - Native C++ implementation
   - Zero-copy data transfer
   - Optimized memory management

2. **Three-Layer Verification**
   - Layer 1: GLB structure validation
   - Layer 2: Binary lossless validation (MD5)
   - Layer 3: Decode consistency validation

3. **Cross-Platform Support**
   - Pre-compiled binaries
   - One-click build
   - CI/CD automation
   - WASM browser support

4. **Quality**
   - C++17 standard
   - Zero warning compilation
   - Complete test coverage

---

## Quick Start

### Online Version (Recommended)

No installation needed! Visit https://spz-ecosystem.github.io/spz2glb/

### Download Pre-compiled

```bash
# Windows
curl -L https://github.com/spz-ecosystem/spz2glb/releases/download/v1.1.0/spz2glb-windows-x64.exe -o spz2glb.exe

# Linux
curl -L https://github.com/spz-ecosystem/spz2glb/releases/download/v1.1.0/spz2glb-linux-x64 -o spz2glb
chmod +x spz2glb

# macOS
curl -L https://github.com/spz-ecosystem/spz2glb/releases/download/v1.1.0/spz2glb-macos-x64 -o spz2glb
chmod +x spz2glb

# Usage
./spz2glb input.spz output.glb

# Verify
./spz_verify all input.spz output.glb
```

---

## Related Resources

- **fastgltf**: https://github.com/spycrab/fastgltf
- **simdjson**: https://github.com/simdjson/simdjson
- **glTF**: https://www.khronos.org/gltf/
- **Gaussian Splatting**: https://github.com/graphdeco-inria/gaussian-splatting
- **Emscripten**: https://emscripten.org/ (WASM build)

---

**Last Updated**: 2026-03-19
**Version**: v1.1.0
