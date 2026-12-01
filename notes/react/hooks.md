---
title: Hooks
subject: React
order: 1
---

## Rules

- Call hooks only at the top level — not inside `if`, loops or nested functions.
- Call hooks only in components or custom hooks.
- Why: React tracks hooks by their call order.

## useMemo

Cache a calculated value.

```jsx
const total = useMemo(() => items.reduce((s, i) => s + i.price, 0), [items])
```

## useCallback

Cache a function (same reference between renders).

```jsx
const handleClick = useCallback(() => console.log(id), [id])
```

## React.memo

Skip re-rendering a child when parent re-renders, if its props are the same (shallow `===`).
Pass functions with `useCallback` and objects with `useMemo`, otherwise memo is useless.

```jsx
const Child = React.memo(function Child({ name, onClick }) {
  return <button onClick={onClick}>{name}</button>
})
```

## useContext

Read shared data without prop drilling.

```jsx
const ThemeContext = createContext('light')

<ThemeContext.Provider value="dark"><App /></ThemeContext.Provider>

const theme = useContext(ThemeContext)
```

## useReducer

useState for complex state logic — many related values or many ways to update them (cart, forms).

- **state** – current data
- **action** – object describing what happened → `{ type: 'add', payload: item }`
- **reducer** – pure function `(state, action) => newState`, never mutates
- **dispatch** – sends an action to the reducer

```jsx
const initialState = { items: [], total: 0 }

function cartReducer(state, action) {
  switch (action.type) {
    case 'add':
      return {
        items: [...state.items, action.payload],
        total: state.total + action.payload.price,
      }
    case 'remove': {
      const item = state.items.find((i) => i.id === action.payload)
      return {
        items: state.items.filter((i) => i.id !== action.payload),
        total: state.total - item.price,
      }
    }
    case 'clear':
      return initialState
    default:
      return state
  }
}

function Cart() {
  const [state, dispatch] = useReducer(cartReducer, initialState)

  return (
    <>
      <button onClick={() => dispatch({ type: 'add', payload: { id: 1, name: 'Pen', price: 10 } })}>
        Add Pen
      </button>
      {state.items.map((i) => (
        <p key={i.id}>
          {i.name} <button onClick={() => dispatch({ type: 'remove', payload: i.id })}>x</button>
        </p>
      ))}
      <p>Total: {state.total}</p>
      <button onClick={() => dispatch({ type: 'clear' })}>Clear</button>
    </>
  )
}
```

- **useState** → simple, independent values
- **useReducer** → related values updated together, all update logic in one place
