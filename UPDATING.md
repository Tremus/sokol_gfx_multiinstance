# Updating sokol_gfx.h

Checklist for pulling a new upstream `sokol_gfx.h` into this fork. The patches are small and have been the same for every update so far. Line numbers change between releases, so search for the snippets below instead of relying on them.

## 0. Get upstream

- [ ] Download the latest `sokol_gfx.h` from https://github.com/floooh/sokol and save it next to the fork as e.g. `sokol_YYYY_MM_DD.h`.
- [ ] Note the upstream commit hash for the README.
- [ ] Check whether upstream now does any of the following itself. If it does, skip that step.
  - Multi-instance/context support (unlikely)
  - Metal completed-handler capture (step 4)

## 1. Global state as a pointer (mechanical)

Run this on a copy of upstream:

```sh
cp sokol_YYYY_MM_DD.h sokol_gfx.h
perl -pi -e 's/(?<![A-Za-z0-9_])_sg\./_sg->/g; s/_SG_CLEAR_ARC_STRUCT\(_sg_state_t, _sg\)/_SG_CLEAR_ARC_STRUCT(_sg_state_t, (*_sg))/g' sokol_gfx.h
```

- [ ] `grep -c '[^A-Za-z0-9_]_sg\.' sokol_gfx.h` returns 0.
- [ ] `grep -n '[^a-zA-Z0-9_"]_sg[^a-zA-Z0-9_-]' sokol_gfx.h` lists only the declaration (`static _sg_state_t _sg;`) and the `_SG_CLEAR_ARC_STRUCT(..., (*_sg))` calls in `sg_setup`/`sg_shutdown`. If anything else appears, such as `&_sg` or `sizeof(_sg)`, fix it by hand.

## 2. Named struct and forward declaration

- [ ] Find the state struct, which ends in `} _sg_state_t;` followed by `static _sg_state_t _sg;`.
  - Change its opening `typedef struct {` to `struct _sg_state_t {`.
  - Change the closing to:

```c
};
static _sg_state_t* _sg = NULL;

SOKOL_API_IMPL void sg_set_global(_sg_state_t* v)
{
    _sg = v;
}
```

## 3. Public declarations

- [ ] Under `// setup and misc functions` (just after `} sg_desc;`), add the forward declaration and change the signatures:

```c
struct _sg_state_t;
typedef struct _sg_state_t _sg_state_t;

// setup and misc functions
SOKOL_GFX_API_DECL _sg_state_t* sg_setup(const sg_desc* desc);
SOKOL_GFX_API_DECL void sg_shutdown(_sg_state_t*);
SOKOL_GFX_API_DECL void sg_set_global(_sg_state_t*);
```

## 4. Metal: completed handler must not read the global

The command buffer's completed handler runs on another thread. By then `_sg` may point at a different instance or be NULL, so capture the pointer before the block. As of 2026-10 this code lives in `_sg_mtl_acquire_cmd_buffer`. Earlier it was in `_sg_mtl_begin_pass`.

- [ ] Search for `addCompletedHandler` and apply this change:

```c
        [_sg->mtl.cmd_buffer enqueue];
        _sg_state_t* state_copy = _sg;
        [_sg->mtl.cmd_buffer addCompletedHandler:^(id<MTLCommandBuffer> cmd_buf) {
            // NOTE: this code is called on a different thread!
            _SOKOL_UNUSED(cmd_buf);
            dispatch_semaphore_signal(state_copy->mtl.sem);
        }];
```

- [ ] Search for any other Objective-C blocks (`\^(` and `\^{`) and any WebGPU or Vulkan callbacks that run asynchronously. Any of them that reads `_sg` needs the same capture.

## 5. sg_setup / sg_shutdown

- [ ] Rewrite `sg_setup` so that it allocates the state and returns it. Drop upstream's `SOKOL_ASSERT(!_sg->valid)`, because `_sg` is NULL at that point. Keep the rest of upstream's body (between the clear and `valid = true`) as it is, because it may have changed.

```c
SOKOL_API_IMPL _sg_state_t* sg_setup(const sg_desc* desc) {
    SOKOL_ASSERT(desc);
    SOKOL_ASSERT((desc->_start_canary == 0) && (desc->_end_canary == 0));
    SOKOL_ASSERT((desc->allocator.alloc_fn && desc->allocator.free_fn) || (!desc->allocator.alloc_fn && !desc->allocator.free_fn));

    SOKOL_ASSERT(_sg == NULL);
    if (desc->allocator.alloc_fn)
        _sg = desc->allocator.alloc_fn(sizeof(*_sg), desc->allocator.user_data);
    else
        _sg = malloc(sizeof(*_sg));
    SOKOL_ASSERT(_sg);

    if (0 == _sg) {
        _SG_PANIC(MALLOC_FAILED);
        return NULL;
    }

    _SG_CLEAR_ARC_STRUCT(_sg_state_t, (*_sg));
    // ... upstream body unchanged ...
    _sg->valid = true;

    return _sg;
}
```

- [ ] Rewrite `sg_shutdown` to take the instance and free it. Copy the allocator out **before** `_SG_CLEAR_ARC_STRUCT`, which zeroes `_sg->desc.allocator`.

```c
SOKOL_API_IMPL void sg_shutdown(_sg_state_t* v) {
    sg_set_global(v);
    SOKOL_ASSERT(_sg->valid);
    // ... upstream discard calls unchanged ...
    sg_allocator allocator = _sg->desc.allocator;
    _SG_CLEAR_ARC_STRUCT(_sg_state_t, (*_sg));

    if (allocator.free_fn)
        allocator.free_fn(_sg, allocator.user_data);
    else
        free(_sg);

    sg_set_global(NULL);
}
```

- [ ] Check that `MALLOC_FAILED` still exists in the `_SG_LOG_ITEMS` xmacro list and that `<stdlib.h>` is still included in the implementation.

## 6. Features that used to be patched in (now upstream)

Both of these are upstream now, so there is nothing to do. They're listed here so you don't add them a second time.

- [ ] Dual-source blending: `SG_BLENDFACTOR_SRC1_COLOR`, `SG_BLENDFACTOR_ONE_MINUS_SRC1_COLOR`, `SG_BLENDFACTOR_SRC1_ALPHA` and `SG_BLENDFACTOR_ONE_MINUS_SRC1_ALPHA`. This was fork commit `17fe10e`.
- [ ] `sg_mtl_command_queue()`. This was fork commit `87bd5e9`.

## 7. Verify

- [ ] Compile-check the backends that can be built on the current machine. On Windows:

```sh
for b in SOKOL_D3D11 SOKOL_GLCORE SOKOL_DUMMY_BACKEND; do
  printf '#define %s\n#define SOKOL_GFX_IMPL\n#include "sokol_gfx.h"\n' $b > t.c
  clang -c -Wall -Wextra -Wno-unused-parameter -I. t.c -o t.o
done
```

- [ ] Run a test program on D3D11 and on Metal.
  - Upstream API changes may require edits in calling code.
  - Create two instances at once with `sg_setup` to exercise multi-instance support.
- [ ] Delete `sokol_YYYY_MM_DD.h`.
- [ ] In `README.md`, update the upstream commit links for sokol, sokol-tools and sokol-tools-bin. Shaders must be recompiled with a sokol-shdc that matches the new header.
