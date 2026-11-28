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

## Detection order

| OS | Order |
|---|---|
| **All OSes** | 1. mise/asdf `<data>/installs/java/*` (`~/.local/share/mise`, `~/.asdf`, `$MISE_DATA_DIR`, `$ASDF_DATA_DIR`) |
| **macOS** | 2. `jenv prefix <ver>` (if `jenv` is installed) → 3. `jenv versions --bare` filtered to `<ver>.*` (exact fallback) → 4. `/usr/libexec/java_home -v <ver>` → 5. Homebrew `/opt/homebrew/opt/openjdk@<ver>` / `/usr/local/opt/openjdk@<ver>` → 6. `~/.sdkman/candidates/java/<ver>.*` |
| **Linux** | 2. `/usr/lib/jvm/java-<ver>-openjdk` → 3. `/usr/lib/jvm/java-<ver>-openjdk-amd64` → 4. `/usr/lib/jvm/jdk-<ver>` → 5. `/usr/lib/jvm/jdk-<ver>.*` (versioned) → 6. `/usr/lib/jvm/java-<ver>.*` (versioned) → 7. `~/.sdkman/candidates/java/<ver>.*` |
| **Windows** | 2. `%ProgramW6432%` / `%ProgramFiles%` / `C:\Program Files` × Eclipse Adoptium / Java / Microsoft, matching `jdk-<ver>` then `jdk-<ver>.*` → 3. scoop `openjdk<ver>/current` |

The order is: precise version managers first, then standard install paths, then per-manager fallbacks. mise/asdf install directories are verified by reading the actual JDK version instead of trusting the directory name. When multiple patch versions match (e.g. `jdk-21.0.1`, `jdk-21.0.10`), the highest one is selected via natural (numeric) ordering so `21.0.10` outranks `21.0.9`.

`:checkhealth jvm-env` prints detected manager presence, mise/asdf Java installs, and the path each configured version resolves to. If a requested JDK is missing while version-manager Java installs are present, health output suggests checking the requested major version and stale `lazy-lock.json` pins.


## Usage

### Default

```lua
require("jvm-env").setup()
-- fills both env vars with the defaults (jdtls=21, gradle=17)
```

### Custom versions

```lua
require("jvm-env").setup({ jdtls = "21", gradle = "17" })
```

### Disabling one side

Pass `false` to skip detection for that env var entirely (no warning, no value set):

```lua
require("jvm-env").setup({ jdtls = "21", gradle = false })
-- only JDTLS_JAVA_HOME is touched
```

### Wiring up jdtls (LazyVim + nvim-jdtls)

`lua/plugins/java.lua`:

```lua
return {
  {
    "mfussenegger/nvim-jdtls",
    opts = function(_, opts)
      local function present(v) return v ~= nil and v ~= "" end

      -- jvm-env (loaded eagerly above) has already populated these.
      local jdtls_home  = vim.env.JDTLS_JAVA_HOME
      local gradle_home = vim.env.GRADLE_JAVA_HOME
      if not present(jdtls_home) then return opts end

      local cmd = { vim.fn.exepath("jdtls") }
      table.insert(cmd, "--java-executable")
      table.insert(cmd, jdtls_home .. "/bin/java")

      opts.jdtls = vim.tbl_deep_extend("force", opts.jdtls or {}, {
        cmd = cmd,
        cmd_env = present(gradle_home) and {
          JAVA_HOME   = gradle_home,
          GRADLE_OPTS = "-Dorg.gradle.java.home=" .. gradle_home,
        } or nil,
      })
    end,
  },
}
```

Key points:

- `cmd` uses `--java-executable` to pin the JDK that runs jdtls → reads `JDTLS_JAVA_HOME`.
- `cmd_env.JAVA_HOME` isolates the JDK used by the Gradle process spawned by jdtls → reads `GRADLE_JAVA_HOME`.

### Per-project versions via `.nvim.lua`

`.nvim.lua` (loaded per directory via Neovim 0.9+ `exrc`):

```lua
require("jvm-env").setup({ jdtls = "21", gradle = "17" })
```

Or run `:JvmEnvInit 21 17` (versions optional — falls back to the active config) in the project root to write that line for you.

![:JvmEnvInit writes a per-project .nvim.lua](demo/jvminit.gif)

Enable with `vim.o.exrc = true` and `:trust` the file once. Reopening Neovim inside that directory switches to the project-specific versions automatically.



These environment variables are plugin conventions, not automatically consumed by jdtls or Gradle. The plugin does not install JDKs or start LSP servers.

[Full manual](docs/manual.md) — detection order, project configuration, API, and integration examples.

Experimental; used on macOS, partially tested on Linux/Windows. MIT.
