# Doctype, Standards Mode and Quirks Mode

> Notes from the Zero School HTML course.
> Topic: `<!DOCTYPE html>` and how browsers decide how to read my page.

---

## 1. What is the doctype?

```html
<!DOCTYPE html>
```

The **doctype** (document type) is a line at the **very top** of an HTML file. It tells the browser:

> **"This page is written in modern HTML. Read it by the modern rules."**

### Key facts

- It is **not an HTML tag**. It is a **declaration** (an instruction to the browser), which is why it starts with `!`.
- It has **no closing tag**.
- It is **not case-sensitive**: `<!doctype html>` works too. Most people write `<!DOCTYPE html>`.
- It must come **first**, before `<html>`.
- It is **invisible**: it does not show anything on the page.

---

## 2. Why does it matter? The two modes

Browsers have **two ways** of rendering (drawing) a page:

| | **Standards mode** | **Quirks mode** |
|---|---|---|
| **What it means** | The browser follows the **modern rules** of HTML and CSS | The browser copies **old 1990s behavior** |
| **Triggered by** | **Having** `<!DOCTYPE html>` | **Missing** or wrong doctype |
| **Results** | Pages look **predictable and consistent** across browsers | Pages may look **different or "weird"** from browser to browser |
| **Use it for** | **All new pages** | **Nothing**. It exists only so very old websites don't break |

**Why quirks mode exists:** in the early web, browsers handled things in their own odd ways. When the rules were standardized, browsers kept the old behavior as a fallback so old websites would not break. The doctype is the signal that says: "this page is modern, use the new rules."

---

## 3. The simple rule

> **Always write `<!DOCTYPE html>` on the first line of every HTML file.**

- With it: **standards mode** (good)
- Without it: **quirks mode** (bad, unpredictable)

There is also a third mode called **almost standards mode** (or limited-quirks). It is very rare and mostly affects old pages, so I don't need to worry about it.

---

## 4. My code, before and after

### Before (no doctype, so quirks mode)

```html
<html>
    <head>
        <meta charset="UTF-8">
        <title>Flower Shop</title>
    </head>
    <body>
        This is a flower shop website, Welcome :)
    </body>
</html>
```

### After (with doctype, so standards mode)

```html
<!DOCTYPE html>
<html>
    <head>
        <meta charset="UTF-8">
        <title>Flower Shop</title>
    </head>
    <body>
        This is a flower shop website, Welcome :)
    </body>
</html>
```

---

## 5. How to check which mode my page is in

1. Open the page in the browser.
2. Press **F12** to open Developer Tools and go to the **Console** tab.
3. Type this and press Enter:

```js
document.compatMode
```

| Result | Meaning |
|--------|---------|
| `"CSS1Compat"` | **Standards mode** (good) |
| `"BackCompat"` | **Quirks mode** (missing doctype) |

Try it once **without** the doctype and once **with** it to see the difference.

---

## 6. Things to remember

1. `<!DOCTYPE html>` goes on the **first line** of **every** HTML file.
2. It is a **declaration**, not a tag. It has no closing part.
3. **Doctype = standards mode. No doctype = quirks mode.**
4. **Standards mode** = modern, predictable. **Quirks mode** = old, unpredictable.
5. It is **invisible** on the page, but it **changes how the whole page is rendered**.

**Memory trick:** *The doctype is the page's ID card at the door. Without it, the browser treats the page like an ancient website.*

---
