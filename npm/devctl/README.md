# @maktouch/devctl

Easily start developing in monorepos with docker-compose.

This package ships a native binary (written in [Blood](https://blood-lang.org/)) for macOS 14.4+ and Linux,
x64 and arm64. The right binary is selected automatically through an
optionalDependency; the `devctl` command is a thin launcher.

```sh
pnpm add -g @maktouch/devctl
devctl init
devctl switch
```

Documentation: https://github.com/maktouch/devctl
