# Contributing to Topographic Studio

Thank you for your interest in contributing! We appreciate all contributions, from bug reports to pull requests.

## Getting Started

1. Fork the repository
2. Clone your fork: `git clone https://github.com/your-username/repo-name.git`
3. Create a new branch: `git checkout -b feature/your-feature-name`
4. Make your changes
5. Run tests and linting: `bun run test && bun run lint`
6. Commit your changes: `git commit -m "feat: add your feature"`
7. Push to your fork: `git push origin feature/your-feature-name`
8. Open a Pull Request

## Development Setup

### Prerequisites

- [Bun](https://bun.sh) >= 1.0.0
- [Node.js](https://nodejs.org) >= 20.0.0
- [Git](https://git-scm.com) >= 2.40.0

### Installation

```bash
# Clone the repository
gh repo clone leobrival/repo-name

# Install dependencies
bun install

# Run development server
bun run dev
```

## Code Style

We use [Biome](https://biomejs.dev/) for linting and formatting:

```bash
# Check code
bun run lint

# Auto-fix issues
bun run lint:fix
```

### Code Style Guidelines

- Use **tabs** for indentation
- Use **double quotes** for strings
- Follow existing patterns in the codebase
- Write meaningful commit messages

## Commit Convention

We follow [Conventional Commits](https://www.conventionalcommits.org/):

- `feat:` - New feature
- `fix:` - Bug fix
- `docs:` - Documentation changes
- `refactor:` - Code refactoring
- `test:` - Adding or updating tests
- `chore:` - Maintenance tasks

Examples:
```
feat: add user authentication
fix: resolve memory leak in data processing
docs: update installation instructions
```

## Pull Request Process

1. Update documentation if needed
2. Add tests for new features
3. Ensure all tests pass
4. Update CHANGELOG.md
5. Request review from maintainers

## Testing

```bash
# Run all tests
bun run test

# Run tests in watch mode
bun run test:watch

# Run type checking
bun run typecheck
```

## Reporting Bugs

Use GitHub Issues to report bugs. Include:

- Clear description of the issue
- Steps to reproduce
- Expected vs actual behavior
- Environment details (OS, Node version, etc.)

## Feature Requests

We welcome feature requests! Open an issue with:

- Problem you're trying to solve
- Proposed solution
- Alternative solutions considered

## Code of Conduct

Please be respectful and constructive. We're building a welcoming community.

## Questions?

Feel free to open a discussion on GitHub or reach out to maintainers.

## License

By contributing, you agree that your contributions will be licensed under the project's license (MIT unless otherwise specified).
