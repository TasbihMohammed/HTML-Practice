# What Goes Inside `<head>`

> Notes from the Zero School HTML course.
> Topics: `meta`, `title`, `style`, `script` and `link`.

---

## 1. The code

```html
<html>
    <head>
        <meta charset="UTF-8">
        <title> Flower Shop</title>
        <meta name="description" content="This is a flower shop website <3">
        <style></style>
        <script></script>
        <link rel="stylesheet" href="">
    </head>
    <body>
        This is a flower shop website, Welcome :)
    </body>
</html>
```

---

## 2. Big idea

The `<head>` holds **metadata** (data about the page). Visitors don't see it on the page, but the browser and search engines read it.

- `<head>` = the brain: settings, info, and connections to other files.
- `<body>` = the face: what people actually see.

---

## 3. Every tag explained

| Tag | What it means | Simple example |
|-----|---------------|----------------|
| `<meta charset="UTF-8">` | Sets the **character encoding**: how the browser reads letters and symbols. UTF-8 supports almost every language and emoji. | Without it, symbols may show up as strange characters. |
| `<title>` | The page's name, shown on the **browser tab**, in bookmarks and in Google results. | Tab shows "Flower Shop". |
| `<meta name="description" content="...">` | A short **summary of the page**. Search engines often show it under the title in results. | The text after `content=` is the summary. |
| `<style>` | Lets you write **CSS** (the code that controls colors, fonts, sizes and layout) directly inside the HTML file. | `<style> body { color: green; } </style>` |
| `<script>` | Lets you write **JavaScript** (the code that makes the page do things, like reacting to clicks) inside the HTML file. | `<script> alert("Hi!"); </script>` |
| `<link rel="stylesheet" href="...">` | **Connects** an outside CSS file to the page, so you don't have to write the CSS inside the HTML. | `<link rel="stylesheet" href="style.css">` |

---

## 4. Style vs. script vs. link (the easy way)

| Name | Language | Purpose | Memory trick |
|------|----------|---------|--------------|
| `<style>` | CSS | How the page **looks** | Style = fashion and colors |
| `<script>` | JavaScript | What the page **does** | Script = actions, like an actor's script |
| `<link>` | Points to a CSS file | **Connects** an outside file | Link = a chain to another file |

`<style>` and `<script>` hold code **inside** the HTML file. `<link>` **points** to code in a separate file.

---

## 5. Understanding the `<meta>` tag

`<meta>` is a **self-closing** tag: it has no closing tag and no content between tags. All its information goes in **attributes** (the `name="value"` parts):

```html
<meta name="description" content="This is a flower shop website">
```

- `name` says what kind of information this is (here: a description).
- `content` is the information itself.

`<link>` is self-closing too. `<style>` and `<script>` are **not**: they need their closing tags.

---

## 6. Attributes

An **attribute** is extra information placed inside an opening tag, written as `name="value"`.

```html
<link rel="stylesheet" href="style.css">
```

- `rel` = the relationship (this file is a stylesheet)
- `href` = the file's location (hyper reference)

---


## 7. Things to remember

1. Everything in `<head>` is info and connections. It does not show on the page, except the `title` on the tab.
2. Put `<meta charset="UTF-8">` first inside `<head>`.
3. `<style>` = CSS, `<script>` = JavaScript, `<link>` = connect an outside CSS file.
4. `<meta>` and `<link>` have no closing tag. `<style>` and `<script>` do.
5. A `description` should be a short, clear summary of the page.

**Memory trick:** *Head = settings + connections. Body = what people see.*

---
