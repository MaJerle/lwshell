# LwSHELL — Lightweight command line shell for embedded systems

[![Build & Test](https://github.com/MaJerle/lwshell/actions/workflows/build-and-test.yml/badge.svg?branch=develop)](https://github.com/MaJerle/lwshell/actions/workflows/build-and-test.yml)
[![Release](https://img.shields.io/github/v/release/MaJerle/lwshell)](https://github.com/MaJerle/lwshell/releases)
[![PlatformIO Registry](https://badges.registry.platformio.org/packages/majerle/library/LwSHELL.svg)](https://registry.platformio.org/libraries/majerle/LwSHELL)
[![License: MIT](https://img.shields.io/github/license/MaJerle/lwshell)](LICENSE)
[![Documentation](https://img.shields.io/badge/docs-docs.majerle.eu-blue)](https://docs.majerle.eu/projects/lwshell/)

LwSHELL is a lightweight, platform independent command line shell for embedded systems, written in C11.
Connect it to a UART, USB CDC or any other character stream, register your commands, and control or debug the device
from a remote terminal. Input is parsed into `argc`/`argv` arguments, like in a standard C `main` function, with no dynamic memory.

**[📖 Documentation](https://docs.majerle.eu/projects/lwshell/)** · **[Changelog](CHANGELOG.md)** · **[Releases](https://github.com/MaJerle/lwshell/releases)**

## Features

- Written in C (C11), compatible with `stdint.h` data types
- Lightweight command-line shell for embedded systems
- Platform independent and very easy to port
- No dynamic (heap) memory allocation, with runtime command registration up to a compile-time configurable limit
- Optional static, ROM-based command tables as an alternative to runtime registration, to save RAM
- Supports quoted arguments to allow spaces inside a single parameter
- Basic line editing with backspace and delete key support
- Optional `listcmd` command to list all registered commands
- Optional output callback to send shell responses back to the application
- Multiple independent shell instances through `_ex` API functions
- Helper macros to parse arguments as `int`, `long` or `double`
- Highly configurable
- Simple help-text with `cmd -h` option
- User friendly MIT license

## Quick start

```c
#include <stdio.h>
#include <string.h>
#include "lwshell/lwshell.h"

/* Command function, receives arguments like main() */
static int32_t
mycmd_fn(int32_t argc, char** argv) {
    printf("mycmd_fn called. Number of argv: %d\r\n", (int)argc);
    for (int32_t i = 0; i < argc; ++i) {
        printf("ARG[%d]: %s\r\n", (int)i, argv[i]);
    }
    return 0;
}

int
main(void) {
    const char* input_str = "mycmd param1 \"param 2 with space\"\r\n";

    /* Initialize library and register commands */
    lwshell_init();
    lwshell_register_cmd("mycmd", mycmd_fn, "Prints all arguments");

    /* Pass received characters to the shell, for example from UART.
       The command is executed when a new line is received */
    lwshell_input(input_str, strlen(input_str));
    return 0;
}
```

Output:

```
mycmd_fn called. Number of argv: 3
ARG[0]: mycmd
ARG[1]: param1
ARG[2]: param 2 with space
```

### Static commands

To save RAM, commands can be defined in a constant table, placed in flash, when `LWSHELL_CFG_USE_STATIC_COMMANDS` is enabled:

```c
static const lwshell_cmd_t cmds[] = {
    {.name = "mycmd", .fn = mycmd_fn, .desc = "Prints all arguments"},
};

lwshell_register_static_cmds(cmds, LWSHELL_ARRAYSIZE(cmds));
```

More examples are in [examples](examples) and in the [documentation](https://docs.majerle.eu/projects/lwshell/).

## Configuration

Maximum number of commands, arguments and input length, static or dynamic commands, output callback and `listcmd` are configured in the `lwshell_opts.h` file.
Copy [lwshell/src/include/lwshell/lwshell_opts_template.h](lwshell/src/include/lwshell/lwshell_opts_template.h) to your project, rename it to `lwshell_opts.h`,
and override the defaults listed in [lwshell_opt.h](lwshell/src/include/lwshell/lwshell_opt.h).
See _Getting started_ in the [documentation](https://docs.majerle.eu/projects/lwshell/) for details.

## Add to your project

### CMake

```cmake
set(LWSHELL_OPTS_FILE ${CMAKE_CURRENT_LIST_DIR}/lwshell_opts.h) # Optional, default options are used otherwise
add_subdirectory(path/to/lwshell/lwshell)
target_link_libraries(${PROJECT_NAME} PRIVATE lwshell)
```

Optional compiler options and definitions can be set with `LWSHELL_COMPILE_OPTIONS` and `LWSHELL_COMPILE_DEFINITIONS`, see [lwshell/library.cmake](lwshell/library.cmake).

### Any other build system

1. Copy the `lwshell` folder to your project
2. Add `lwshell/src/include` to the include path
3. Add the source files from `lwshell/src/lwshell/` to the build
4. Create `lwshell_opts.h` in a folder on the include path (see [Configuration](#configuration))

### PlatformIO

LwSHELL is available in the [PlatformIO Registry](https://registry.platformio.org/libraries/majerle/LwSHELL). Add it to your `platformio.ini`:

```ini
lib_deps =
    majerle/LwSHELL
```

## Contribute

Fresh contributions are always welcome. Simple instructions to proceed:

1. Fork Github repository
2. Follow [C style & coding rules](https://github.com/MaJerle/c-code-style) and use `clang-format` to format the code
3. Create a pull request to `develop` branch with new features or bug fixes

Alternatively you may:

1. Report a bug
2. Ask for a feature request

## License

LwSHELL is released under the [MIT license](LICENSE).
