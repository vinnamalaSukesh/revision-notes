---
title: JS functions for tasks
subject: JavaScript
order: 1
---

## Array

```js
arr.map(x => x * 2)                 // transform each → new array
arr.filter(x => x.active)           // keep matching → new array
arr.find(x => x.id === id)          // first match or undefined
arr.findIndex(x => x.id === id)     // index or -1
arr.some(x => x.done)               // true if any match
arr.every(x => x.done)              // true if all match
arr.includes(3)                     // true / false
arr.indexOf(3)                      // index or -1
arr.slice(0, 10)                    // copy part (start, end) – no mutation
arr.join(', ')                      // array → string
[...arr].sort((a, b) => a - b)      // sort numbers (copy first, sort mutates)
[...arr].sort((a, b) => a.name.localeCompare(b.name))  // sort strings
Array.from({ length: 5 }, (_, i) => i)                 // [0, 1, 2, 3, 4]
```

## Immutable updates (React state)

```js
[...list, item]                                   // add
list.filter(x => x.id !== id)                     // remove
list.map(x => x.id === id ? { ...x, done: true } : x)  // update one
{ ...obj, name: 'new' }                           // update object
const { password, ...rest } = obj                 // remove a key
```

## String

```js
str.trim()
str.toLowerCase()
str.includes('pri')                 // true / false
str.indexOf('pri')                  // index or -1
str.startsWith('a')
str.slice(0, 3)                     // part (start, end)
str.split(' ')                      // string → array
String(5).padStart(2, '0')          // '05' – timers, dates
```

## Object

```js
Object.keys(obj)                    // ['a', 'b']
Object.values(obj)                  // [1, 2]
Object.entries(obj)                 // [['a', 1], ['b', 2]]
Object.fromEntries(entries)         // entries → object
```

## Set

```js
const s = new Set(arr)              // unique values
[...new Set(arr)]                   // remove duplicates
s.has(x); s.add(x); s.delete(x)
```

## Number & Math

```js
Number('42')                        // string → number
Math.max(...arr); Math.min(...arr)
Math.floor(x); Math.ceil(x); Math.round(x)
Math.floor(Math.random() * n)       // 0 … n-1
(3.456).toFixed(2)                  // '3.46'
```

## Timers & storage

```js
const t = setTimeout(fn, 300);    clearTimeout(t)
const i = setInterval(fn, 1000);  clearInterval(i)
Date.now()                          // current time in ms
localStorage.setItem('k', JSON.stringify(data))
JSON.parse(localStorage.getItem('k')) ?? []
```
