# <img src="favicon.svg" width="40" height="40" align="absmiddle" alt=""> ccmjs Framework

![version](https://img.shields.io/badge/version-29.1.1-blue)
![License](https://img.shields.io/github/license/ccmjs/framework)
![Docs](https://img.shields.io/badge/docs-wiki-brightgreen)
![Build](https://img.shields.io/badge/build-none-lightgrey)
![Runtime](https://img.shields.io/badge/runtime-browser-blue)
![Declarative](https://img.shields.io/badge/config-declarative-blueviolet)
![Versioning](https://img.shields.io/badge/versioning-isolated-important)

> **Buildless. Composable. Runtime.**  
> No installation. No build. Just include and start.

**ccmjs** is a lightweight JavaScript framework that implements the **Client-side Component Model (CCM)** — an architecture for building modular, reusable, and dynamically composed web apps.

Components are loaded, configured, and instantiated dynamically at runtime — even across different framework and component versions.

## 🚀 Quick Start

Include ccmjs:

```html
<script src="https://ccmjs.github.io/framework/ccm.js"></script>
```

Start a component:

```js
ccm.start(component, config, area);
```

## 💡 Quick Example

```html
<!doctype html>
<script src="https://ccmjs.github.io/framework/ccm.js"></script>
<script type="module">
  const component = "https://cdn.jsdelivr.net/gh/ccmjs/quiz@v1.0.0/ccm.quiz-1.0.0.mjs";
  const config = {
    questions: [
      {
        text: "Does this example work?",
        type: "radio",
        answers: [
          { text: "Yes", correct: true },
          { text: "No" }
        ]
      }
    ]
  };
  const area = document.body;
  ccm.start(component, config, area);
</script>
<body></body>
```

This loads the quiz component dynamically, instantiates it, and renders it into the page.

## ✨ Beyond the Basics

ccmjs also provides:

- 🔍 Full code transparency (inspect original source at runtime)
- 🗄️ Flexible data management (in-memory, local, or remote)
- 🔐 Security by design (isolation, SRI, encapsulation)
- 🧩 Dynamic composition of complex apps
- 🌐 Integration of independently developed components

On top of that, ccmjs can be used to build:

- 🧱 Digital Makerspaces (for non-developers)
- 💾 Data-sovereign apps
- 🖥️ Modular web-based environments (e.g. web desktops)

## 📚 Documentation

Full documentation is available in the [ccmjs Wiki](https://github.com/ccmjs/framework/wiki).

See the [changelog](CHANGELOG.md) for changes in each version.

## 📌 Use a specific version

To pin your app to a specific framework release, load it from jsDelivr:

```html
<script src="https://cdn.jsdelivr.net/gh/ccmjs/framework@v29.1.0/ccm-29.1.0.min.js"></script>
```

This URL selects version **29.1.0**. For another release, replace the version in both the tag (`@v29.1.0`) and the filename (`ccm-29.1.0.min.js`). You can also use this URL as the `ccm` dependency in a component.

<details>
<summary>Optional: Verify integrity with SRI</summary>

Subresource Integrity (SRI) lets the browser verify that the downloaded file
matches the expected contents:

```html
<script
  src="https://cdn.jsdelivr.net/gh/ccmjs/framework@v29.1.0/ccm-29.1.0.min.js"
  integrity="sha384-+Ra3mH+gwP++yhMqYTOSnzIpDlhdMQINbkbEI8POBy4y7CYFng/c+KxtSJXiLsJA"
  crossorigin="anonymous"
></script>
```

This hash applies to the minified **29.1.0** file. When changing versions, update
both the URL and the integrity hash.

</details>

## 📄 License

ccmjs is released under the **MIT License**.
