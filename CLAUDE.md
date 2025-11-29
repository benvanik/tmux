# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Build Commands

```bash
# First-time setup (from git clone)
sh autogen.sh
./configure && make

# Regular build after changes
make

# Install (requires root)
sudo make install

# Debug build (enabled by default for development versions)
./configure --enable-debug && make

# Optional features
./configure --enable-utf8proc    # Better Unicode support (recommended on macOS)
./configure --enable-sixel       # Sixel image support
./configure --enable-systemd     # systemd integration
./configure --enable-utempter    # utmp support
```

## Dependencies

- libevent 2.x (required)
- ncurses/curses (required)
- yacc or bison (required)
- autoconf, automake, pkg-config (for building from git)

## Debugging

Run tmux with `-v` or `-vv` flags to generate server and client log files in the current directory.

## Architecture Overview

tmux is a client-server terminal multiplexer. The core components:

### Client-Server Model
- **tmux.c**: Entry point, parses arguments, determines whether to start server or connect as client
- **server.c**: Main server event loop, accepts client connections via Unix socket, manages all sessions/windows/panes
- **client.c**: Client-side logic, connects to server, forwards terminal I/O
- **proc.c**: Low-level process/IPC abstraction using imsg

### Core Data Structures (defined in tmux.h)
- **Session**: Contains windows, has a name, tracks attached clients
- **Window**: Contains panes in a layout, can be linked to multiple sessions via winlinks
- **Window Pane**: A single pty with its own screen buffer, the actual terminal
- **Client**: A connected terminal (can be attached to a session or in control mode)

### Terminal I/O Pipeline
- **input.c**: VT100/ANSI escape sequence parser (state machine based on Paul Williams' DEC parser)
- **screen.c**: Virtual screen abstraction, maintains current terminal state
- **grid.c**: The backing store for screen content (cells with attributes)
- **tty.c**: Output to real terminal, translates screen changes to escape sequences
- **tty-term.c**: terminfo database interface
- **tty-keys.c**: Key sequence parsing from terminal input

### Command System
- **cmd.c**: Command registry and execution framework
- **cmd-*.c**: Individual command implementations (attach-session, new-window, etc.)
- **cmd-parse.y**: Yacc grammar for parsing tmux command syntax
- **cmd-queue.c**: Command queue for deferred/chained command execution
- **arguments.c**: Command argument parsing

### Configuration and Options
- **options.c**: Options storage and manipulation
- **options-table.c**: Definition of all tmux options with types and defaults
- **cfg.c**: Configuration file loading and parsing
- **format.c**: Format string expansion (#{...} syntax)

### Layout System
- **layout.c**: Pane layout management (splits, resizing)
- **layout-set.c**: Predefined layouts (even-horizontal, tiled, etc.)
- **layout-custom.c**: Custom layout string parsing

### Control Mode
- **control.c**: Control mode for programmatic interaction (used by iTerm2, etc.)
- **control-notify.c**: Notifications sent to control mode clients

### Platform Abstraction
- **osdep-*.c**: Platform-specific code (Linux, macOS, FreeBSD, etc.)
- **compat/**: Compatibility implementations for missing functions on various platforms

### Key Bindings
- **key-bindings.c**: Key binding table management
- **key-string.c**: Key name parsing and formatting
- **input-keys.c**: Translating key presses to escape sequences for panes

## Code Style

- ISC license headers on all files
- OpenBSD kernel style (see style(9))
- Use `__dead` for noreturn functions
- Use RB_* and TAILQ_* macros from sys/queue.h and sys/tree.h for data structures
- Memory allocation via xmalloc.h wrappers (xmalloc, xcalloc, xstrdup, etc.)

## Adding New Commands

1. Create `cmd-yourcommand.c`
2. Define `struct cmd_entry cmd_yourcommand_entry` with name, alias, args template, flags, and exec function
3. Add extern declaration in cmd.c and add to `cmd_table[]`
4. Add to Makefile.am's `dist_tmux_SOURCES`
