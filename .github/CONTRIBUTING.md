# Contributing

Thank you for considering contributing to this project! We follow a PR-based workflow with code review requirements.

## Pull Request Workflow

All changes must go through pull requests - direct pushes to `main` are not allowed.

### Quick Start

1. **Fork and clone** the repository
2. **Create a branch**: `git checkout -b feature/your-feature`
3. **Make your changes** following our coding standards
4. **Run tests locally**: Ensure 100% coverage and linting passes
5. **Submit a pull request** using our PR template
6. **Wait for CI checks**: Test, Lint, Build, and Fuzz must pass
7. **Auto-merge**: PR merges automatically once all checks pass (or manually if preferred)

### Branch Protection Rules

The `main` branch is protected with these requirements:
- All **status checks must pass** (Test, Lint, Build, Fuzz Summary)
- **Branches must be up-to-date** before merging
- No force pushes allowed
- No branch deletions allowed

**Note:** Manual review is optional but encouraged for complex changes. Branch protection relies on automated tests to ensure quality.

## Code Review Expectations

### For Contributors

- Respond to review comments within 48 hours
- Keep PRs focused (ideally <500 lines changed)
- Provide clear PR descriptions explaining **why**, not just **what**
- Self-review your code before requesting review
- Ensure all tests pass **locally** before pushing

### For Reviewers

- Review within 48 hours of request
- Be constructive and specific in feedback
- Focus on correctness, clarity, and maintainability
- Approve when satisfied, even if you'd do it differently
- Request changes only for significant issues

## Code Quality Requirements

- All tests must pass with 100% coverage
- Code must pass `golangci-lint run`
- Follow standard Go conventions (gofmt, goimports)
- No external dependencies (zero-dependency package)

## Testing

```bash
# Run tests with coverage
go test -v -coverprofile=coverage.out ./...

# Run fuzz tests
go test -fuzz=FuzzF5Extract_MalformedCoefficients -fuzztime=1m

# Run linter
golangci-lint run
```

## Commit Messages

Use conventional commits format:
```
feat: add new feature
fix: fix bug
docs: update documentation
test: add tests
```

## Good PR Examples

### Example 1: Bug Fix

**Title:** `fix: correct coefficient extraction for edge case`

**Description:**
```
The F5 extractor incorrectly handled certain coefficient patterns
when the k parameter was at boundary values, causing incomplete extraction.

This fix ensures boundary k parameters are handled correctly,
matching the Java F5 implementation exactly.

Fixes #42
```

### Example 2: New Feature

**Title:** `feat: add ExtractBytes convenience method`

**Description:**
```
Adds ExtractBytes() function to return raw bytes without the
ExtractionResult struct for simpler use cases.

This maintains backward compatibility while providing flexibility for
users who only need the extracted data.

**Breaking Changes:** None
**Dependencies:** None (maintains zero-dependency policy)
```

### Example 3: Documentation

**Title:** `docs: add performance benchmarks to README`

**Description:**
```
Documents performance characteristics and includes benchmark results
for various coefficient array sizes.

Helps users make informed decisions about memory usage and performance.

**Changes:**
- Added benchmark results table
- Included memory usage analysis
- Linked to benchmark code
```

## Security Issues

**DO NOT** open public issues for security vulnerabilities.

**Reporting Process:**
1. Email: security@example.com
2. Include detailed description and reproduction steps
3. Allow 48 hours for initial acknowledgment
4. Coordinate disclosure timeline

See [SECURITY.md](SECURITY.md) for full details.

## Automated Dependency Updates

This repository uses **fully automated dependency updates with direct commits** (no PRs).

**How it works:**
1. Automated workflow runs daily at midnight UTC
2. Updates all Go dependencies and GitHub Actions
3. Runs all tests automatically (Test, Lint, Build, Fuzz)
4. If all checks pass, commits **directly to main**
5. If any check fails, no changes are committed
6. Automatically bumps patch version for Go dependency updates

**Benefits:**
- Zero manual intervention required
- Always up-to-date with latest security patches
- No PRs to review or merge
- Failed updates don't create noise (just skip)
- Automatic semantic versioning

**Workflows:** `.github/workflows/auto-update-dependencies.yml` and `.github/workflows/auto-version-bump.yml`

## Alternative Ways to Contribute

Not everyone has time to contribute code, and that's okay! There are other valuable ways to support the developer:

### Financial Support

If you find this project useful but don't have time to contribute code, consider **[sponsoring the developer](.github/SPONSORS.md)**. Sponsorships help the developer:
- Cover infrastructure and maintenance costs
- Support continued development across projects
- Fund security audits
- Enable faster response to issues

See [SPONSORS.md](.github/SPONSORS.md) for sponsorship options.

### Non-Code Contributions

- Improve documentation
- Report bugs with detailed reproduction steps
- Suggest features or enhancements
- Star the repository
- Share the project with others
- Write blog posts or tutorials

## License

By contributing, you agree your contributions will be licensed under the project's MIT license.
