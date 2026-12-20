# Headings (`<h1>` to `<h6>`)

> Notes from the Zero School HTML course.
> Topic: the six heading tags and how to use them.

---

## 1. What are headings?

**Headings** are titles for sections of a page. HTML has **six levels**, from `<h1>` (most important) to `<h6>` (least important).

```html
<h1>Heading level 1</h1>
<h2>Heading level 2</h2>
<h3>Heading level 3</h3>
<h4>Heading level 4</h4>
<h5>Heading level 5</h5>
<h6>Heading level 6</h6>
```

- `<h1>` is the **biggest and most important**.
- `<h6>` is the **smallest and least important**.
- Each heading needs an **opening and a closing tag**.

---

## 2. Default look in the browser

| Tag | Importance | Default size (approx.) |
|-----|-----------|------------------------|
| `<h1>` | Highest | Biggest (2 times normal text) |
| `<h2>` | High | 1.5 times normal text |
| `<h3>` | Medium | About 1.17 times normal text |
| `<h4>` | Medium-low | Same as normal text |
| `<h5>` | Low | Slightly smaller than normal text |
| `<h6>` | Lowest | Smallest |

All headings are **bold by default** and each one **starts on its own line**.

---

## 3. Think of headings as a book outline

Headings give the page **structure**, like the table of contents of a book:

```
h1  Flower Shop                  <- page title (main topic)
  h2  Our Roses                  <- section
    h3  Red Roses                <- sub-section
    h3  White Roses              <- sub-section
  h2  Our Tulips                 <- section
  h2  Contact Us                 <- section
```

In HTML:

```html
<h1>Flower Shop</h1>

<h2>Our Roses</h2>
<h3>Red Roses</h3>
<h3>White Roses</h3>

<h2>Our Tulips</h2>

<h2>Contact Us</h2>
```

---

## 4. Why headings matter

Headings are not just for making text big. They also help with:

1. **Structure:** readers can scan the page quickly.
2. **Accessibility:** screen readers let blind users jump from heading to heading.
3. **SEO:** search engines use headings to understand what the page is about.

---

## 5. Important rules

1. **Use one `<h1>` per page.** It is the main title of the page.
2. **Don't skip levels.** Go `h1`, then `h2`, then `h3`. Don't jump from `h1` straight to `h4`.
3. **Choose a heading for its meaning, not its size.** If I only want bigger text, I'll use CSS later. Headings are for structure.
4. **Don't use headings for normal text.** Regular text will use `<p>` (paragraph).
5. **Always close the tag** with the same number: `<h2>...</h2>`.

---

## 6. My code

```html
<!DOCTYPE html>
<html>
    <head>
        <meta charset="UTF-8">
        <title>Flower Shop</title>
    </head>
    <body>
        <h1>Flower Shop</h1>
        <h2>Our Roses</h2>
        <h3>Red Roses</h3>
        <h4>Heading 4</h4>
        <h5>Heading 5</h5>
        <h6>Heading 6</h6>
    </body>
</html>
```

---

## 7. Things to remember

- Six levels: **`h1` (biggest) down to `h6` (smallest)**.
- **One `h1` per page**, and don't skip levels.
- Headings are for **structure and meaning**, not just for size.
- They help **readers, screen readers and search engines**.

**Memory trick:** *`h1` is the book title, `h2` the chapters, `h3` the sections inside each chapter, and so on.*

---

