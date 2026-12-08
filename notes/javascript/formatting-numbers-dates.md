---
title: Formatting numbers & dates
subject: JavaScript
order: 7
---

## Remember

```js
new Intl.NumberFormat('en-IN', { style: 'currency', currency: 'INR' }).format(123456.78)
// ₹1,23,456.78

new Date(iso).toLocaleString('en-IN', {
  day: 'numeric', month: 'short', year: 'numeric', hour: 'numeric', minute: '2-digit',
})
// 3 Nov 2026, 2:15 pm
```

- `'en-IN'` → lakh grouping (12,34,567), `'en-US'` → 1,234,567
- `minimumFractionDigits` pads with zeros, `maximumFractionDigits` rounds
- `roundingMode`: `'ceil'` up, `'floor'` down, `'trunc'` cut, default rounds half up
- `Math.round / ceil / floor / trunc` → number. `toFixed(2)` → string, no commas
- Dates show in the browser's timezone (`Z` = UTC)

## Understand

- Create the formatter **once**, outside the component. Not inside `.map()`.
- `(1.005).toFixed(2)` → `"1.00"`, `0.1 + 0.2` → `0.30000000000000004` (floating point). Store money as **paise integers**, divide by 100 only for display.
