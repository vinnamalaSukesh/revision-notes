---
title: Regex
subject: JavaScript
order: 5
---

## Building blocks

```
\d  digit        \w  letter/digit/_     \s  space       .  any char
\D  not digit    \W  not word char      \S  not space
[abc]  one of    [a-z]  range           [^abc]  not one of
^  start         $  end                 ( )  group      a|b  or
*  0+            +  1+                  ?  0 or 1       {3}  exactly 3   {2,5}  2 to 5
\.  literal dot (escape special chars with \)
```

Flags: `g` all matches, `i` ignore case

## Common patterns

```js
/^\d+$/              // only digits
/^\d{6}$/            // exactly 6 digits (OTP, pincode)
/^[6-9]\d{9}$/       // Indian mobile
/^\S+@\S+\.\S+$/     // simple email
s.replace(/\s+/g, " ")   // collapse spaces
s.replace(/\D/g, "")     // keep only digits
```

Validation → always use `^` and `$`

## JS vs Python

| Task | JS | Python |
|---|---|---|
| Validate | `/^\d+$/.test(s)` | `re.fullmatch(r"\d+", s)` |
| First match | `s.match(/\d+/)` | `re.search(r"\d+", s)` |
| All matches | `s.match(/\d+/g)` | `re.findall(r"\d+", s)` |
| Replace all | `s.replace(/x/g, "y")` | `re.sub(r"x", "y", s)` |
| Split | `s.split(/,\s*/)` | `re.split(r",\s*", s)` |

- JS needs `g` to replace all, Python replaces all by default
- Python: use raw strings `r"..."`
