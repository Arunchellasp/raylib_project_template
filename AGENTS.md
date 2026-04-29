# Agent Guidelines for Raylib Project

This document provides coding conventions and build instructions for AI agents working in this raylib C codebase.

---

## Build Commands

### Standard Build
```batch
build.bat              # Debug build (default)
build.bat debug        # Explicit debug build
build.bat release      # Release build (optimized)
```

### Running the Application
```batch
local\run.bat          # Run the built executable
build\main.exe         # Direct execution
```

### Debugging
```batch
local\debug.bat        # Launch raddbg debugger
```

### Development Utilities
```batch
local\timed_build.bat  # Build with timing metrics
local\count_lines.bat  # Count lines of code
```

### Build Output
- Executable: `build/main.exe`
- Intermediate files: `build/*.obj`, `build/*.pdb`
- Entry point: `code/main/main.c` (compiles all via unity build)

**Note**: This project uses a **unity build** system - only `main.c` is compiled, which includes all other `.c` files. Changing any source file requires rebuilding the entire project.

---

## Project Structure

```
code/
├── base/              # Foundation layer (types, memory, math)
│   ├── base_types.h   # Type definitions, macros, utilities
│   ├── base_arena.h   # Arena memory allocator
│   ├── base_math.h    # Math utilities (vectors, ranges)
│   └── base_inc.h     # Base layer aggregator
├── raylib/            # Graphics library
│   ├── raylib.h       # Main raylib API
│   ├── raymath.h      # Math extensions
│   └── raylib_inc.h   # Raylib aggregator
├── project/           # Application layer
│   ├── app.h          # App_State structure
│   ├── app.c          # App implementation (init, update, render)
│   ├── app_inc.h      # Project includes aggregator
│   ├── app_inc.c      # Project sources aggregator
│   └── window/        # Window management subsystem
│       └── window.h   # Window wrapper
└── main/
    └── main.c         # Entry point (includes app_inc.h/c)
```

**Layering**: base → raylib → project → main. Never include higher layers from lower layers.

---

## Code Style Guidelines

### Naming Conventions

**Types**: PascalCase with underscores
```c
typedef struct App_State App_State;
typedef union Rng2F32 Rng2F32;
```

**Functions**: snake_case with module prefix
```c
Arena *arena_alloc(u32 size);
void window_init(Window *window);
void app_update(App_State *app);
```

**Variables**: snake_case
```c
Arena *thread_arena;
r32 dock_left_w;
App_State *app;
```

**Constants/Macros**: UPPERCASE
```c
#define KB(val) (1024 * (val))
#define ARENA_HEADER_SIZE 32
```

**Function-like Macros**: PascalCase
```c
#define ArrayCount(arr) (sizeof(arr) / sizeof(arr[0]))
#define MemoryCopy(dest, src, size) memmove((dest), (src), (size))
```

### Type Definitions (base_types.h)

Use custom type aliases consistently:
```c
i8, i16, i32, i64      // Signed integers
u8, u16, u32, u64      // Unsigned integers
r32, r64               // Floating-point (real numbers)
b8, b32, b64           // Booleans
```

**Never use**: `int`, `unsigned`, `float`, `double`, `bool` directly in project code.

### Header Guards

```c
#ifndef MODULE_NAME_H
#define MODULE_NAME_H

// ... content ...

#endif //MODULE_NAME_H
```

Format: `[MODULE]_H` in uppercase, closing comment includes guard name.

### Comments

**Section markers with tags**:
```c
// NOTE(ARUN): @function_name
{
    // Implementation
}
```

**Regular comments**:
```c
// Brief explanation of the next line(s)
```

**Date stamps** (for new files):
```c
/* date = Month DDth YYYY HH:MM am/pm */
```

### Visibility/Linkage

Use these instead of `static`:
```c
internal         // File-local functions (static)
local_persist    // Function-local persistent variables (static)
global_variable  // Global variables (static)
```

**Example**:
```c
global_variable Arena *thread_arena[2];

internal void helper_function(void) {
    local_persist i32 call_count = 0;
    call_count++;
}
```

### Struct Definitions

**Forward declaration pattern**:
```c
typedef struct Arena Arena;
struct Arena {
    u32 pos;
    u32 size;
};
```

**Designated initializers** (preferred):
```c
Temp result = {.arena = arena, .pos = arena->pos};
Rng2F32 range = {.min = 0.0f, .max = 1.0f};
```

### Memory Management

**Always use arena allocators**. Never use `malloc`/`free` in application code.

```c
Arena *arena = arena_alloc(MB(10));         // Allocate arena
void *ptr = arena_push(arena, size);        // Allocate from arena
arena_pop_to(arena, pos);                   // Reset to position
arena_release(arena);                       // Free entire arena
```

**Type-safe array allocation**:
```c
#define push_array(arena, type, count) \
    (type *)MemoryZero(arena_push(arena, sizeof(type) * count), \
                       sizeof(type) * count)

App_State *app = push_array(arena, App_State, 1);
Window *windows = push_array(arena, Window, 10);
```

**Temporary memory pattern**:
```c
Temp temp = temp_begin(arena);
// ... temporary allocations ...
temp_end(temp);  // Automatically frees
```

**Thread-local arenas** (already initialized in app):
```c
global_variable Arena *thread_arena[2];
```

### Error Handling

Use assertions for invariants:
```c
Assert(pointer != 0);
Assert((arena->pos + size) <= arena->size);
Assert(index < ArrayCount(array));
```

For invalid code paths:
```c
InvalidCodePath;  // Triggers assertion failure
```

For compile-time checks:
```c
StaticAssert(sizeof(Arena) <= ARENA_HEADER_SIZE, arena_header_size_check);
```

### Useful Macros (from base_types.h)

**Memory operations**:
```c
MemoryCopy(dest, src, size)
MemoryCopyStruct(dest, src)
MemoryZero(ptr, size)
MemoryZeroStruct(ptr)
```

**Math**:
```c
Max(a, b)
Min(a, b)
Clamp(min, value, max)
```

**Utilities**:
```c
ArrayCount(array)              // Element count
Swap(Type, a, b)               // Swap two variables
DeferLoop(begin, end)          // Execute begin, then end after loop
```

**Memory sizes**:
```c
KB(val)  // Kilobytes
MB(val)  // Megabytes
GB(val)  // Gigabytes
```

---

## Important Patterns

### Unity Build
- Only `code/main/main.c` is compiled
- It includes `app_inc.c` which includes other `.c` files
- Header-only implementations use `internal` to avoid symbol conflicts
- Changing any file requires full rebuild

### Module Organization
- Each module has a header (`.h`) with implementation
- Aggregator headers (`_inc.h`) collect related modules
- Use `#include` guards to prevent double inclusion

### Window Management
Initialization pattern (from app.c):
```c
Window *window = push_array(arena, Window, 1);
window_init(window);
```

### Rendering Pattern
```c
void app_render(App_State *app) {
    BeginDrawing();
    ClearBackground(RAYWHITE);
    // ... drawing code ...
    EndDrawing();
}
```

---

## When Making Changes

1. **Respect the layering**: base ← raylib ← project ← main
2. **Use arena allocation**: No `malloc`/`free` in project code
3. **Follow naming conventions**: snake_case functions, PascalCase types
4. **Add tagged comments**: `// NOTE(ARUN): @function_name`
5. **Test the build**: Run `build.bat` after changes
6. **Zero-initialize structs**: Use `MemoryZeroStruct` or designated initializers
7. **Use type-safe macros**: Prefer `push_array` over raw `arena_push`

---

## Common Tasks

**Adding a new module**:
1. Create `code/project/module_name/module.h`
2. Add `#include "module_name/module.h"` to `app_inc.h`
3. If it has `.c` file, add `#include "module_name/module.c"` to `app_inc.c`

**Adding to App_State**:
1. Edit `code/project/app.h`
2. Initialize in `app_init()` in `code/project/app.c`
3. Use in `app_update()` or `app_render()`

**Using temporary memory**:
```c
Temp temp = temp_begin(thread_arena[0]);
// Allocate temporary data
char *buffer = push_array(thread_arena[0], char, 1024);
// Use buffer...
temp_end(temp);  // Frees automatically
```
