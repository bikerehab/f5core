# Security Policy

## Supported Versions

| Version | Supported         |
|---------|-------------------|
| 1.x     | ✅ Fully Supported |
| < 1.0   | ❌ Not Supported   |

Security patches are actively maintained for all 1.x releases.

## Reporting a Vulnerability

**Do not report security vulnerabilities through public issues.**

### Reporting Method
Email security reports to: **security@example.com**

Include:
- Clear description of the vulnerability
- Steps to reproduce
- Potential impact
- Proof of concept (if applicable)

**Response timeline:**
- Acknowledgment within 48 hours
- Assessment within 1 week
- Patch released as soon as possible

We'll credit you in the security advisory unless you prefer anonymity.

## Security Considerations

### Resource Limits

This package includes built-in protection against resource exhaustion:
- **MaxFileSize**: 10MB default (configurable)
- **MaxCoefficients**: Prevents denial-of-service through excessive memory allocation
- Validates all input before processing

### Input Validation

All inputs are validated:
- Coefficient arrays checked for bounds
- Password cannot be empty
- K parameter must be in valid range (1-8)
- File size limits enforced
- Errors are returned with descriptive messages

### Thread Safety

The `F5Extractor` creates fresh PRNG state per extraction call, making it safe for concurrent use.

## About This Implementation

This is a **correct, tested implementation** of the F5 steganographic extraction algorithm:
- Matches Java F5 steganography implementation exactly
- 100% test coverage with extensive fuzz testing
- Memory-safe Go code
- Interface-based design for flexibility

---

**Contact**: security@example.com | **GPG Key**: Available on request
