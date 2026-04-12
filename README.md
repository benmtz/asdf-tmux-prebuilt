<div align="center">

# asdf-tmux-prebuilt [![Build](https://github.com/benmtz/asdf-tmux-prebuilt/actions/workflows/build.yml/badge.svg)](https://github.com/benmtz/asdf-tmux-prebuilt/actions/workflows/build.yml) [![Lint](https://github.com/benmtz/asdf-tmux-prebuilt/actions/workflows/lint.yml/badge.svg)](https://github.com/benmtz/asdf-tmux-prebuilt/actions/workflows/lint.yml)

[tmux-prebuilt](https://github.com/tmux/tmux-builds) plugin for the [asdf version manager](https://asdf-vm.com).

</div>

# Contents

- [Dependencies](#dependencies)
- [Install](#install)
- [Contributing](#contributing)
- [License](#license)

# Dependencies

**TODO: adapt this section**

- `bash`, `curl`, `tar`, and [POSIX utilities](https://pubs.opengroup.org/onlinepubs/9699919799/idx/utilities.html).
- `SOME_ENV_VAR`: set this environment variable in your shell config to load the correct version of tool x.

# Install

Plugin:

```shell
asdf plugin add tmux-prebuilt
# or
asdf plugin add tmux-prebuilt https://github.com/benmtz/asdf-tmux-prebuilt.git
```

tmux-prebuilt:

```shell
# Show all installable versions
asdf list-all tmux-prebuilt

# Install specific version
asdf install tmux-prebuilt latest

# Set a version globally (on your ~/.tool-versions file)
asdf global tmux-prebuilt latest

# Now tmux-prebuilt commands are available
tmux --help
```

Check [asdf](https://github.com/asdf-vm/asdf) readme for more instructions on how to
install & manage versions.

# Contributing

Contributions of any kind welcome! See the [contributing guide](contributing.md).

[Thanks goes to these contributors](https://github.com/benmtz/asdf-tmux-prebuilt/graphs/contributors)!

# License

See [LICENSE](LICENSE) © [Ben MERTZ](https://github.com/benmtz/)
