# HTML Comments

> Notes from the Zero School HTML course.
> Topic: what comments are and when to use them.

---

## 1. What is a comment?

A **comment** is a note written inside the code for humans to read. The browser **ignores it completely**, so it never shows on the page.

### Syntax

```html
<!-- This is a comment -->
```

- It starts with `<!--`
- It ends with `-->`
- Everything between them is the comment

### Multi-line comments

A comment can span several lines:

```html
<!--
    This is a longer comment.
    It can be as many lines as I want.
-->
```

---

## 2. Use cases

### 1. Explain the code

Notes help me (and anyone else) understand what each part does.

```html
<!-- Page title shown on the browser tab -->
<title>Flower Shop</title>
```

### 2. Label sections

Comments act like signs that make a long file easier to scan.

```html
<!-- ===== Header ===== -->
<!-- ===== Main content ===== -->
<!-- ===== Footer ===== -->
```

### 3. Temporarily disable code

Wrapping code in a comment "turns it off" without deleting it. Remove the comment markers to turn it back on.

```html
<!-- <link rel="stylesheet" href="style.css"> -->
```

This is useful for testing: "What does my page look like without this line?"

### 4. Leave reminders (TODO)

```html
<!-- TODO: add a real CSS file here -->
```

---

## 3. Important rules

1. A comment starts with `<!--` and ends with `-->`. Forgetting the end makes the rest of the page disappear.
2. **Do not put a comment inside another comment.** The first `-->` ends it, and the rest breaks.
3. **Comments are not private.** Anyone can see them by right-clicking the page and choosing **View page source**. Never put passwords or secrets in a comment.
4. Keep comments **short and useful**. Explain *why* or *what*, not obvious things.
5. A comment can go almost anywhere in the file, in `head` or in `body`.

---

## 4. Things to remember

- Comment = a note for humans. The browser ignores it.
- Write it as `<!-- note -->`.
- Use comments to **explain**, **label sections**, **turn code off**, and **leave reminders**.
- Never put secrets in comments.

**Memory trick:** *A comment is a sticky note on the code. Visitors never see it on the page.*

---