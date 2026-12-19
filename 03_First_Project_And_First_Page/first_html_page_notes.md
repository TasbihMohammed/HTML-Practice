# My First HTML Page

> Notes from the Zero School HTML course.
> Topics: the `index` file, the basic HTML skeleton, and tags.

---

## 1. What is an `index` file?

An **index file** is the default page a web server shows when someone visits a website or folder without naming a specific file.

For example, when you visit `https://example.com/`, the server automatically looks for `index.html` in the root folder and displays it. You never have to type `https://example.com/index.html`.

### Key points

- It is the **home page of a folder**. Visiting `example.com/blog/` loads `blog/index.html`.
- The most common name is `index.html`. Other versions include `index.htm` and `index.php`.
- It is a **naming convention**, not a special HTML feature. The filename is what tells the server what to load by default.
- If a folder has no index file, the server may show an error (such as 403 Forbidden) or a plain list of files, depending on its settings.

### Example project structure

```
my-website/
├── index.html      <- homepage (yourdomain.com)
├── about.html      <- yourdomain.com/about.html
├── css/
│   └── style.css
└── blog/
    └── index.html  <- yourdomain.com/blog/
```

**Rule to remember:** name your main page `index.html`.

---

## 2. My first HTML code

```html
<html>
    <head>
        <title>Flower Shop</title>
    </head>
    <body>
        This is a flower shop website :)
    </body>
</html>
```

---

## 3. Line-by-line explanation

| Line | Name | What it does |
|------|------|--------------|
| `<html>` | Opening root tag | Tells the browser that everything until `</html>` is one HTML page. |
| `<head>` | Opening head tag | Starts the hidden information section: settings about the page, not visible content. |
| `<title>Flower Shop</title>` | Title element | The text shown on the browser tab, in bookmarks and in search results. It is not shown inside the page. |
| `</head>` | Closing head tag | Ends the information section. |
| `<body>` | Opening body tag | Starts the visible part of the page: text, images, links, buttons. |
| `This is a flower shop website :)` | Content | Plain text that visitors see on the page. |
| `</body>` | Closing body tag | Ends the visible section. |
| `</html>` | Closing root tag | Ends the whole page. |

---

## 4. Core ideas

### Tags

HTML uses **tags** to label content so the browser knows what each piece is.

- Most tags come in pairs: an **opening tag** `<body>` and a **closing tag** `</body>`.
- The `/` in the closing tag means "end here".
- The text between the tags is the **content** of the element.

### Nesting

Tags go inside other tags, like boxes inside boxes:

```
html
├── head   (hidden info)
│   └── title
└── body   (visible content)
    └── text
```

The indentation in the code mirrors this structure. Browsers do not need it, but it makes the code much easier to read.

### Head vs. body

| `head` | `body` |
|--------|--------|
| Information about the page | What people actually see |
| Not shown on the page | Shown on the page |
| Example: `<title>` | Example: text, images, links |

---

## 5. How to run it

1. Open a text editor (Notepad, TextEdit in plain-text mode, or VS Code).
2. Paste the code and save the file as `index.html`.
3. Double-click the file to open it in your browser. The tab should read **Flower Shop**.
4. After editing the file, save it and refresh the browser (F5) to see the changes.

---

## 6. Things to remember

1. Every opening tag needs a closing tag.
2. Close tags in reverse order: the last tag opened is the first one closed.
3. `title` goes inside `head`.
4. Visible content goes inside `body`.
5. Name your main page `index.html`.

**Memory trick:** a page is a house (`html`) with a brain (`head`) and a face (`body`).

---

