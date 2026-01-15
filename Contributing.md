# Contributing

## Issues

Create an issue for:
- Bug reports (include steps to reproduce)
- Feature requests (describe the use case)
- Questions (check FAQ first)

Include:
- Clear description
- Environment details (OS, Rona version)
- Relevant logs or error messages

## Pull Requests

Setup:
```bash
git clone https://github.com/your-username/rona.git
cd rona
git remote add upstream https://github.com/rona-rs/rona.git
git checkout -b feature/your-feature
```

Before submitting:
```bash
cargo test
cargo fmt
cargo clippy
```

PR checklist:
- Clear title and description
- Tests for new features
- Updated documentation
- All tests pass

## Guidelines

Code:
- Follow Rust style guide
- Write tests
- Add comments for complex logic

Commits:
- Use conventional commit format
- Clear and descriptive messages

Reviews:
- Be respectful
- Provide constructive feedback
- Respond to comments
