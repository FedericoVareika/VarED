# VarED

A small text editor written from scratch in C.

> **Warning:** this is very rough. It is a pet project for learning, not a
> usable editor. Expect crashes, missing features and bugs.

![VarED editing its own source](docs/screenshot.png)

## Platform

Linux only for now. Windowing and input go through SDL2, so it should run on
both X11 and Wayland.

## Dependencies

- `gcc`
- `pkg-config`
- SDL2
- FreeType
- OpenGL (3.3 core)
- `ctags` (optional, the build script generates a `tags` file)

[xxHash](https://github.com/Cyan4973/xxHash) is vendored in `src/third_party`.

If you use Nix, `flake.nix` has a dev shell with all of this (`nix develop`,
or `direnv allow`).

## Building

```sh
./build.sh
./build/vared
```

It is a single translation unit build: `build.sh` compiles
`src/linux_vared.c`, which includes everything else. Before compiling it runs
the C preprocessor over the `*.macros.c` / `*.macros.h` files and writes the
output to the `generated/` folders.

Run it from the repo root: fonts and shaders are loaded from `data/`.

## UI

The UI is custom, an immediate-mode style box/layout system drawn with
OpenGL. It is heavily inspired by Ryan Fleury's
[RAD Debugger](https://github.com/EpicGamesExt/raddebugger) and his UI
articles. The arena allocator and base layer also follow raddbg closely.

## Text data structure

The text is stored as a **piece table**:

- **Buffers** (`TXT_Buffer`) are append-only byte arrays. Opening a file or
  pasting something large gets its own buffer; typed text goes into small 4 KB
  buffers. Each buffer keeps an array of line start offsets, so finding a line
  inside a buffer is a binary search.
- **Pieces** (`TXT_Piece`) point into a buffer with an inclusive
  `[start, end]` range (as line index + offset), plus the piece size and its
  newline count.
- The document (`TXT_Text`) is a doubly linked list of pieces. Inserting or
  deleting splits pieces and links new ones in; the original bytes are never
  touched. Removed piece nodes go to a free list for reuse.

See `src/text/text.h` and `src/text/text.c`.

## Features

- Open a file by typing its path and pressing **Open** (loaded on a worker thread)
- Save with `Ctrl+S`
- Multiple open files, switchable from the tab list
- Cursor movement with arrows, `Ctrl` to jump by word, `Shift` to select
- Mouse click and drag selection, scrolling
- `Ctrl+A`, `Ctrl+C`, `Ctrl+X`, `Ctrl+V` (system clipboard)
- Backspace / Delete, with `Ctrl` to delete words
- Font switching (Iosevka / Google Sans) and font size (slider, or `Ctrl+-` to shrink)
- FreeType glyph rasterization with a glyph atlas cache
- Built-in profiler panel (timing graph and messages)

Not there yet: undo, syntax highlighting (a lexer is in progress), config,
CRLF handling, and lots more. See the TODO list at the top of `src/vared.c`.

## AI usage

AI was only used to write this README. All the code is handwritten.

## License

MIT, see `LICENSE.md`.
