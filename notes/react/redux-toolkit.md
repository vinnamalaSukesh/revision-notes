---
title: Redux Toolkit
subject: React
order: 2
---

Global state store for the whole app — same idea as useReducer, but shared by every component.

- **store** – one place holding all global state
- **slice** – one feature's state + its reducers (cart, user…)
- **useSelector** – read from the store
- **useDispatch** – send actions to the store
- Can write `state.x = y` inside slices — Immer makes it immutable behind the scenes

## 1. Slice — `cartSlice.js`

```js
import { createSlice } from '@reduxjs/toolkit'

const cartSlice = createSlice({
  name: 'cart',
  initialState: { items: [], total: 0 },
  reducers: {
    addItem(state, action) {
      state.items.push(action.payload)
      state.total += action.payload.price
    },
    removeItem(state, action) {
      const item = state.items.find((i) => i.id === action.payload)
      state.items = state.items.filter((i) => i.id !== action.payload)
      state.total -= item.price
    },
    clearCart() {
      return { items: [], total: 0 }
    },
  },
})

export const { addItem, removeItem, clearCart } = cartSlice.actions
export default cartSlice.reducer
```

## 2. Store — `store.js`

```js
import { configureStore } from '@reduxjs/toolkit'
import cartReducer from './cartSlice'

export const store = configureStore({
  reducer: { cart: cartReducer },
})
```

## 3. Provider — `main.jsx`

```jsx
import { Provider } from 'react-redux'
import { store } from './store'

<Provider store={store}>
  <App />
</Provider>
```

## 4. Use in any component

```jsx
import { useDispatch, useSelector } from 'react-redux'
import { addItem, removeItem } from './cartSlice'

function Cart() {
  const { items, total } = useSelector((state) => state.cart)
  const dispatch = useDispatch()

  return (
    <>
      <button onClick={() => dispatch(addItem({ id: 1, name: 'Pen', price: 10 }))}>Add Pen</button>
      {items.map((i) => (
        <p key={i.id}>
          {i.name} <button onClick={() => dispatch(removeItem(i.id))}>x</button>
        </p>
      ))}
      <p>Total: {total}</p>
    </>
  )
}
```

## API calls

**createAsyncThunk** – handles API calls in Redux; gives `pending`, `fulfilled`, `rejected` states, handled in `extraReducers`.

## Zustand

Simpler global store — no Provider, no actions, just a hook.

```js
import { create } from 'zustand'

const useCart = create((set) => ({
  items: [],
  addItem: (item) => set((state) => ({ items: [...state.items, item] })),
}))

const items = useCart((state) => state.items)
```

## useReducer vs Context vs Redux vs Zustand

- **useReducer** → complex state inside one component
- **Context** → simple global data (theme, user); every consumer re-renders on change
- **Redux Toolkit** → large shared state, strict pattern, DevTools; re-renders only when selected data changes
- **Zustand** → same as Redux but much less code, no Provider
