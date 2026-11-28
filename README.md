<div align="center">

# 🐻 Bear Login

### A cute, animated login form where the bear covers its eyes when you type your password.

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](./LICENSE)

</div>

---

## ✨ Overview

**Bear Login** is a single-file, dependency-free login page with a playful touch: when the user focuses on the password field, the little bear above the card politely covers its eyes with its paws — and lowers them again when focus leaves.

Built with pure **HTML, CSS, and inline SVG** — no frameworks, no build step, no JavaScript library. Just open the file and it works.

---

## 🚀 Features

- 🐻 **Animated bear** — floats gently and covers its eyes when you type your password
- 🎨 **Soft gradient background** — warm brown and lavender tones
- 📱 **Fully responsive** — adapts smoothly to mobile screens
- ⚡ **Zero dependencies** — pure HTML, CSS, and vanilla JavaScript
- 🖼️ **Inline SVG artwork** — the bear is drawn with SVG, no external images
- ♿ **Semantic & accessible** — proper labels, `autocomplete` attributes, and `aria-hidden` on decoration

---

## 📂 Project Structure

```
bear-login/
├── index.html      # Everything: markup, styles, and script
├── LICENSE
└── README.md
```

> The entire project lives in a **single `index.html`** file. Ideal for beginners, demos, or embedding into an existing project.

---

## 🛠️ Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Arad883/Bear-Login.git
cd bear-login
```

### 2. Open it in your browser

Just double-click `index.html`, or serve it locally:

```bash
# Python
python -m http.server 8000

# or Node.js
npx serve .
```

Then visit **http://localhost:8000**

---

## 🎨 Customization

All colors are controlled by CSS variables at the top of the `<style>` block:

```css
:root{
  --brown: #8d5b3a;    /* bear fur accent  */
  --accent: #c98b5e;   /* buttons & focus  */
  --ink: #4a3020;      /* text color       */
}
```

### Common tweaks

| What you want to change       | Where to look                                   |
| ----------------------------- | ----------------------------------------------- |
| Button / focus color          | `--accent` in `:root`                           |
| Background gradient           | `body { background: ... }`                      |
| Bear size                     | `.bear-wrap { width: 212px; }`                  |
| Bear floating animation speed | `@keyframes bob` → `animation: bob 4.5s ...`    |
| Paw covering position         | `.bear.covering .paw-l / .paw-r` transforms     |

### Hook up a real backend

The form currently just prevents submission:

```html
<form onsubmit="event.preventDefault();">
```

Replace it with your own handler, e.g.:

```html
<form id="loginForm">
  ...
</form>

<script>
  document.getElementById('loginForm').addEventListener('submit', async (e) => {
    e.preventDefault();
    const data = {
      username: document.getElementById('user').value,
      password: document.getElementById('pass').value,
    };
    // send `data` to your API here
  });
</script>
```

---

## 🧠 How the Magic Works

The bear's paws are two `<circle>` elements inside the SVG with the classes `.paw-l` and `.paw-r`. When the password field gains focus, JavaScript adds a `covering` class to the SVG:

```js
pass.addEventListener('focus', () => bear.classList.add('covering'));
pass.addEventListener('blur',  () => bear.classList.remove('covering'));
```

CSS then smoothly translates the paws upward to sit over the eyes:

```css
.bear.covering .paw-l{ transform: translate(20px, -71px); }
.bear.covering .paw-r{ transform: translate(-20px, -71px); }
```

That's it — simple, readable, and easy to extend.

---

## 🧩 Tech Stack

| Layer     | Used                            |
| --------- | ------------------------------- |
| Markup    | HTML5                           |
| Styling   | CSS3 (custom properties, flex)  |
| Graphics  | Inline SVG                      |
| Behavior  | Vanilla JavaScript (ES6)        |
| Build     | None — just open the file 🎉    |

---

## 🤝 Contributing

Contributions, ideas, and bug reports are welcome!

1. Fork the project
2. Create your branch: `git checkout -b feature/amazing-idea`
3. Commit your changes: `git commit -m "Add amazing idea"`
4. Push: `git push origin feature/amazing-idea`
5. Open a Pull Request

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](./LICENSE) file for details.

---

<div align="center">

Made with ☕ and a little 🐻

If you like this project, consider giving it a ⭐ — it means a lot!

</div>
