# f5core

Core primitives and constants for F5 steganography.

[![Tests](https://github.com/0verkilll/f5core/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/0verkilll/f5core/actions)
[![Fuzz](https://github.com/0verkilll/f5core/actions/workflows/fuzz.yml/badge.svg?branch=main)](https://github.com/0verkilll/f5core/actions)
[![Nightly Fuzz](https://github.com/0verkilll/f5core/actions/workflows/nightly-fuzz.yml/badge.svg?branch=main)](https://github.com/0verkilll/f5core/actions)
[![SBOM](https://github.com/0verkilll/f5core/actions/workflows/sbom.yml/badge.svg?branch=main)](https://github.com/0verkilll/f5core/actions)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

**Platform Support:** Linux • macOS • Windows

## Installation

```bash
go get github.com/0verkilll/f5core
```

## Quick Start

```go
import "github.com/0verkilll/f5core"

// Get the de-zigzag index for coefficient at position 10
dezigzagIndex := f5core.DeZigZag[10]  // Returns 8

// Transform a zigzag index to de-zigzag order
result := f5core.ApplyDeZigZag(66)  // Returns 69

// Use F5 algorithm constants
maxSize := f5core.MaxMessageSize  // Maximum message limit
```

**See [examples/](examples/)** for complete usage patterns:
- [basic/](examples/basic/) - De-zigzag table and constants usage

## Features

- De-zigzag lookup table for JPEG coefficient reordering
- `ApplyDeZigZag` function for index transformation
- Core constants for F5 algorithm parameters
- Zero external dependencies

## Constants

| Constant | Value | Description |
|----------|-------|-------------|
| `MaxMessageSize` | 8,388,607 | Maximum embeddable message size (bytes) |
| `DefaultMaxFileSize` | 10,485,760 | Default extraction size limit (10MB) |
| `HeaderSize` | 32 | F5 header size (bits) |
| `MinKParameter` | 1 | Minimum matrix encoding k value |
| `MaxKParameter` | 8 | Maximum matrix encoding k value |
| `BlockSize` | 64 | JPEG DCT block size (8x8) |
| `CoefficientMin` | -2048 | Minimum DCT coefficient value |
| `CoefficientMax` | 2047 | Maximum DCT coefficient value |

## Security & Best Practices

**Input Validation:** All functions validate input parameters

**Fuzzing:** Fuzz tests in CI/CD test all code paths

**SBOM:** Auto-generated on releases

See [SECURITY.md](.github/SECURITY.md) for security policy.

## Testing

```bash
go test -v ./...                    # Run all tests
go test -cover ./...                # With coverage
golangci-lint run                   # Linter
```

## Contributing

Contributions welcome! See [CONTRIBUTING.md](.github/CONTRIBUTING.md) for guidelines.

## License

MIT - See [LICENSE](LICENSE) for details.

**AI Training Notice:** Using this code for AI/ML model training requires explicit written permission. Contact: security@example.com

## Citation

Research citation metadata available in [CITATION.cff](CITATION.cff).

## Related Packages

- [f5coefficient](https://github.com/0verkilll/f5coefficient) - Coefficient operations
- [f5matrix](https://github.com/0verkilll/f5matrix) - Matrix encoding operations
- [f5interfaces](https://github.com/0verkilll/f5interfaces) - Common interfaces

## Sponsors

Support this project! [Learn more →](.github/SPONSORS.md)

