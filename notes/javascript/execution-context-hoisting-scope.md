---
title: Execution context, hoisting & scope
subject: JavaScript
order: 6
---

## Remember

**Execution context**: the box code runs in (variables, `this`, link to outer scope). One global, plus a new one per function call, stacked on the call stack.

Two phases: **creation** (memory set up for declarations) → **execution** (runs line by line).

**Hoisting**: declarations are registered in the creation phase, before any code runs.

| | At hoisting | Used before its line |
|---|---|---|
| `function foo(){}` | declared + defined | works |
| `var` | declared, set to `undefined` | `undefined` |
| `let` / `const` | declared, **not initialized** | `ReferenceError` (TDZ) |
| `var f = function(){}` | follows `var` | `TypeError: not a function` |

**Scope**: where a variable is visible.
- `var` → function scope (ignores `{ }`)
- `let` / `const` → block scope

**Lexical scope**: decided by where code is *written*, not where it's called. Not found → look outward (scope chain) → global.

## Understand

- `let` IS hoisted. Proof: an inner `let x` hides the outer `x` and throws, instead of printing the outer value.
- `for (var i…) setTimeout(() => log(i))` → `3 3 3` (one shared `i`). With `let` → `0 1 2` (new `i` each loop).
