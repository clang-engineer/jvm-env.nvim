# jvm-env.nvim

**Use different JDK versions for jdtls and Gradle without hardcoding paths.**

![JDK detection and health check](demo/demo.gif)

Automatically detects installed JDKs across macOS, Linux, and Windows, including mise/asdf, jEnv, SDKMAN, and system installations.

## Install

Requires Neovim 0.10+ and installed JDKs. With lazy.nvim:

```lua
{
  "clang-engineer/jvm-env.nvim",
  lazy = false,
  priority = 100,
  opts = { jdtls = "21", gradle = "17" },
}
```

## Usage

- `JDTLS_JAVA_HOME` resolves the JDK for the language server.
- `GRADLE_JAVA_HOME` resolves the JDK for the build.
- `:checkhealth jvm-env` shows detection results.
- `:JvmEnvInit 21 17` creates a per-project configuration.

These variables must be explicitly wired into your jdtls configuration; see the [integration example](docs/manual.md#wiring-up-jdtls-lazyvim--nvim-jdtls). The plugin does not install JDKs, start LSP servers, or change the standard JAVA_HOME.

[Full manual](docs/manual.md) — detection order, project configuration, API, and integration examples.

Experimental; used on macOS, partially tested on Linux/Windows. MIT.
