---
title: Promises & async/await
subject: JavaScript
order: 4
---

## Promise

A value that arrives later. 3 states → UI:

- **pending** → loading
- **fulfilled** → data
- **rejected** → error

- `useEffect(async () => ...)` ❌. Define an async function inside the effect and call it.

## Combinators

- **Promise.all** – use when all must succeed. Fails as soon as one fails.
- **Promise.allSettled** – waits for all and returns the result of each (success or failure). Never fails.
- **Promise.race** – returns whichever finishes first (success or failure) and ignores the rest.
- **Promise.any** – returns the first success. Fails only if all fail.

```js
const [user, orders] = await Promise.all([
  fetch('/api/user').then(r => r.json()),
  fetch('/api/orders').then(r => r.json()),
])
```
