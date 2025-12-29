# MicroQuickJS (MQuickJS)

A minimal JavaScript engine for embedded systems by Fabrice Bellard and Charlie Gordon. Runs JS programs in as little as 10KB RAM with ~100KB ROM footprint.

## Building

```sh
make          # builds mqjs (REPL) and example
make test     # runs test suite
make clean    # removes build artifacts
```

Build produces:
- `mqjs` - REPL and script runner
- `example` - C API example program

## Architecture

**Core Engine** (`mquickjs.c`, ~560KB)
- Tracing/compacting garbage collector (not reference counting)
- Custom memory allocator (no malloc/free dependency)
- Stack-based bytecode VM that doesn't use CPU stack
- Strings stored in WTF-8 (UTF-8 + unpaired surrogates)

**Standard Library Build** (`mquickjs_build.c`)
- Compiles JS stdlib to C structures for ROM storage
- Generates `mqjs_stdlib.h` and `mquickjs_atom.h` at build time

**Key Files**
- `mquickjs.h` - Public C API
- `mquickjs_priv.h` - Internal structures
- `mquickjs_opcode.h` - VM opcodes
- `dtoa.c` - Number-to-string conversion
- `libm.c` - Math library (optional soft-float support)

## JavaScript Subset

Strict mode only (ES5-ish with extensions):
- No array holes, no direct eval, no value boxing (`new Number(1)`)
- Properties are always writable/enumerable/configurable
- `for..of` over arrays only (no custom iterators)
- Limited Date support (`Date.now()` only)

Extensions beyond ES5: typed arrays, `for..of`, template strings, exponentiation operator.

## C API Differences from QuickJS

1. No `JS_FreeValue()` - GC handles cleanup
2. Objects can move during allocation - use `JS_PushGCRef()`/`JS_PopGCRef()` to hold values across API calls
3. Context takes a fixed memory buffer: `JS_NewContext(mem_buf, size, &stdlib)`

## Tests

```sh
./mqjs tests/test_closure.js
./mqjs tests/test_language.js
./mqjs tests/test_loop.js
./mqjs tests/test_builtin.js
./example tests/test_rect.js
```

Bytecode compilation: `./mqjs -o output.bin script.js`, then `./mqjs output.bin`
