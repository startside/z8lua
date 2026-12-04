# z8lua

This is a fork of Lua 5.2 that implements the [PICO-8](https://www.lexaloffle.com/pico-8.php)
dialect and adds useful features for emulator implementations. It was written by Samuel Hocevar
([samhocevar/z8lua](https://github.com/samhocevar/z8lua)), forked by Jon Bell for
[fake-08](https://github.com/jtothebell/fake-08) ([jtothebell/z8lua](https://github.com/jtothebell/z8lua)),
and this fork is the Lua of side-08, a fork of fake-08 that runs PICO-8 carts in WebAssembly.

### Branches

 - `side-08-next`: the branch side-08 uses. It is jtothebell's `z8lua-3ds-switch`, the branch
   fake-08 takes its Lua from, with side-08's own fixes on top, as few as possible.
 - `side-08`: side-08's earlier branch, on an older `z8lua-3ds-switch`. Kept so that side-08's
   earlier commits still find the Lua they were built with; nothing new goes there.
 - `z8lua-3ds-switch` and the other branches (`master`, `pico8`, `eris`, `oua`, `zepto8`, …):
   copies of jtothebell's branches, as he has them, which include Samuel Hocevar's feature
   branches. They are not changed here.

## PICO-8 features

 - short `if` syntax (on one line)
 - short `print` syntax (`?"hello"`)
 - compound assignment operators: `+=` `/=` etc.
 - C style not equal operator: `!=`
 - C++ style comments with `//`
 - fixed-point arithmetic with overflows, infinity etc.
 - the PICO-8 math library (`shr`, `atan2`, `flr` etc.)
 - binary literals: `0b1001001.10010`
 - works in Windows, Linux, OS X, and many embedded systems

### Limitations

 - Lua functions that rely on the PICO-8 state, particularly the VM memory, are beyond the scope
   of this software; for a more complete PICO-8 implementation, see the [zepto8
   emulator](https://github.com/samhocevar/zepto8) which is based on z8lua. The only exceptions
   are the `@`, `%` and `$` operators (see next section).
 - the `^` (power) operator is implemented using floating point, which is inelegant and a
   potential performance issue, and which also means the results are not bit-by-bit equivalent to
   the original PICO-8.

## API extensions

```c
LUA_API void lua_setpico8memory (lua_State *L, unsigned char const *p);
```

Provide the Lua VM with a 64-KiB address space for use with the `@`, `%` and `$` operators
(shorthands for `peek`, `peek2`, and `peek4`). Otherwise these operators will always return 0.
