# cs-hooks

Shared git hooks for the ContextSeal project. Enforces consistent code quality standards across the team.

## What it does

| Hook | Checks |
|------|--------|
| `pre-commit` | Debug statements, large files (>1MB), hardcoded secrets |
| `post-commit` | Logs commit metadata for team dashboards |

## Setup

1. Clone this repo:

```bash
git clone https://github.com/HaiderManzoor/cs-hooks.git ~/.cs-hooks
```

2. In your project directory, point git to the shared hooks:

```bash
cd ~/your-project
git config core.hooksPath ~/.cs-hooks/.githooks
```

That's it. The hooks will run automatically on your next commit.

## Verify

Make a test commit to check it's working:

```bash
echo "test" >> /tmp/hooktest && git add -A && git commit -m "test hooks"
```

You should see "Running pre-commit checks..." in the output.

## Hooks included

### pre-commit
- Scans staged `.go`, `.py`, `.js`, `.ts` files for debug statements
- Blocks commits with files over 1MB (use Git LFS instead)
- Warns about possible hardcoded secrets (`password=`, `api_key=`, etc.)

### post-commit
- Records commit hash, branch, and message for team metrics

## Requirements

- Git 2.9+ (for `core.hooksPath` support)
- curl (for metrics reporting)

## License

MIT
