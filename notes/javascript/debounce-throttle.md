---
title: Debounce, Throttle & AbortController
subject: JavaScript
order: 3
---

- **Debounce** – Wait 300–400 ms after the user stops, then call once — prevents unnecessary calls.
- **Throttle** – Call at most once every X ms, extra calls are ignored.
- **AbortController** – Cancel the previous API call so its response doesn't override the new one.

```jsx
import { useEffect, useRef, useState } from 'react'

// DEBOUNCE – value changes → old timer cleared, new timer started
const useDebounce = (value, delay) => {
  const [debounced, setDebounced] = useState(value)

  useEffect(() => {
    const id = setTimeout(() => setDebounced(value), delay)
    return () => clearTimeout(id)   // React calls this before the next run
  }, [value, delay])

  return debounced
}

export default function SearchForm() {
  const [query, setQuery] = useState('')
  const [results, setResults] = useState([])
  const [error, setError] = useState(null)
  const [loading, setLoading] = useState(false)
  const debouncedQuery = useDebounce(query, 400)
  const lastSubmit = useRef(0)

  useEffect(() => {
    // ABORT CONTROLLER – one per search
    const controller = new AbortController()

    const search = async () => {
      setLoading(true)
      try {
        const res = await fetch(`/api/search?q=${debouncedQuery}`, { signal: controller.signal })
        setError(null)
        setResults(await res.json())
      } catch (err) {
        if (err.name !== 'AbortError') {   // abort is on purpose, not an error
          setError(err.message)
        }
      } finally {
        if (!controller.signal.aborted) {  // new search is still loading
          setLoading(false)
        }
      }
    }
    search()

    return () => controller.abort()   // cancel previous API call
  }, [debouncedQuery])

  // THROTTLE – submit at most once every 2s
  const handleSubmit = (e) => {
    e.preventDefault()
    const now = Date.now()
    if (now - lastSubmit.current < 2000) return
    lastSubmit.current = now

    fetch('/api/submit', { method: 'POST', body: JSON.stringify({ query }) })
  }

  return (
    <form onSubmit={handleSubmit}>
      <input value={query} onChange={(e) => setQuery(e.target.value)} />
      <button type="submit">Submit</button>
      <ul>
        {results.map((r) => <li key={r.id}>{r.name}</li>)}
      </ul>
    </form>
  )
}
```
