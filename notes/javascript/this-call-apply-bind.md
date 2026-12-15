---
title: this, call, apply & bind
subject: JavaScript
order: 9
---

**this**: decided at call time, not write time — it's the object to the left of the dot. No dot = `window` (or `undefined` in strict mode).

**call**: `fn.call(thisArg, arg1, arg2)` — call now, args as comma list.

**apply**: `fn.apply(thisArg, [arg1, arg2])` — call now, args as array.

**bind**: `fn.bind(thisArg)` — returns a new function with `this` permanently locked. Does not call immediately.
