# Claude Code Configuration

Personal [Claude Code](https://claude.ai/code) configuration — settings, instructions, and customizations applied globally across all projects.

## Usage

To apply this configuration to an existing `.claude` directory:

```sh
git -C ~/.claude init
git -C ~/.claude remote add origin git@github.com:threeal/.claude.git
git -C ~/.claude fetch
git -C ~/.claude checkout -fB main origin/main
```

> The `-fB` flags force the checkout and reset the branch to track `origin/main`, so existing files in the directory are overwritten by the repository contents.

## License

This project is licensed under the [MIT License](LICENSE).
