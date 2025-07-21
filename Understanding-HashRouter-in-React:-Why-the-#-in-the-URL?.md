# 📚 React Routing: Why Use HashRouter and What is the Role of URL Fragments?

When building **Single Page Applications (SPA)** in React, one common point of confusion is why we use parts of the URL that **aren’t sent to the server**, especially when using tools like **HashRouter**. This wiki page explains **why we do that**, what happens behind the scenes, and how it helps in client-side routing.

---

## 🌍 What Happens When You Visit a URL Normally?

Example:  
https://example.com/about

- The browser **sends a request** to the server at `example.com`
- Asks for the page `/about`
- The server returns an HTML page (or a 404 if `/about` doesn’t exist)

This is called **server-side routing**.

---

## ⚛️ What Happens in a React App?

In a **React SPA**:

- The server returns **only one HTML file** (typically `index.html`)
- React loads JavaScript and handles all routing **in the browser**
- When navigating between pages, React:
  - **Does not reload** the browser
  - **Changes the URL**
  - **Renders components dynamically**

---

## 🤔 So Why Even Use URLs?

Even in SPAs, URLs are important because:

- Users want to **bookmark** or **share** pages
- React needs to **know which component to show**
- Browser **Back/Forward** navigation should work

So we **use URLs to store state** — but we don’t always rely on the server to interpret them.

---

## 🔁 Two Main Types of Routing in React

### 1. `BrowserRouter` (HTML5 History API)

```
https://example.com/about
```

- Looks clean ✅
- React handles routing internally
- But: requires server config to serve index.html for any route
- ❌ Refreshing /about may give a 404 without server setup

### 2. `HashRouter` (Uses URL Fragment)

```
https://example.com/#/about
```

- Uses the # (hash) part of the URL
- 🔒 The hash is never sent to the server
- Server always returns the same index.html
- React reads the part after # and decides what to render

---

## 🔍 Why Is # Special in URLs?

- It's called the fragment identifier
- 💡 It was originally used to scroll to specific sections of a page (#section1)
- In SPAs:
  - It is not sent to the server
  - Can be changed without reloading the page
  - Can be used for client-side routing safely

---

## ✅ Why Use HashRouter?

- You don’t control the server (e.g., GitHub Pages, Netlify)
- You want to avoid 404 errors on refresh
- You are deploying to a static hosting environment

In these cases, HashRouter is a safe and reliable choice.

---

## 🌐 Real-World Example: GitHub Pages

Let’s say you deploy to:

```
https://your-username.github.io/my-app/
```

Using BrowserRouter, navigating to /about and refreshing the page will give a ❌ 404 error.

But with HashRouter:

```
https://your-username.github.io/my-app/#/about
```

The server sees just:

```
https://your-username.github.io/my-app/
```

And React uses `#/about` to render the correct component 🎯

---

## 🧠 Summary: Why Use HashRouter?

| Feature               | Benefit                        |
|----------------------|--------------------------------|
| 🔒 URL after #        | Not sent to server              |
| 🧭 Client-side only   | No server config needed         |
| ⚡ Fast               | No reload, React handles all    |
| ✅ Works on static    | GitHub Pages, Netlify, etc.     |
| 🔁 No 404 on refresh  | Always returns index.html       |

---

## 📖 Analogy: The Book Example

> Think of your app like a book:
>
> - `example.com` is the book  
> - `#/about` is the page number  
> - React is the reader flipping the pages  
> - You're not asking the server (the author) for a new book — you're just flipping pages within the same book

---

## 🧪 TL;DR

Use `BrowserRouter` **only if** your server supports route handling.

Use `HashRouter` when:

- Hosting statically
- You want a no-config solution
- You want URLs to be shareable/bookmarkable

```js
import { HashRouter, Route, Switch } from "react-router-dom";

<HashRouter>
  <Switch>
    <Route exact path="/about" component={AboutPage} />
    <Route exact path="/" component={HomePage} />
  </Switch>
</HashRouter>
```

---

🛠 Happy Routing!