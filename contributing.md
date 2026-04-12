# Contributing

Testing Locally:

```shell
asdf plugin test <plugin-name> <plugin-url> [--asdf-tool-version <version>] [--asdf-plugin-gitref <git-ref>] [test-command*]

# TODO: adapt this
asdf plugin test tmux-prebuilt https://github.com/benmtz/asdf-tmux-prebuilt.git "tmux --help"
```

Tests are automatically run in GitHub Actions on push and PR.
