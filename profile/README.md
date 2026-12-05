<p align="center">
  <img src="https://raw.githubusercontent.com/weftwood/weftwood/main/assets/logo.svg" width="96" alt="Weftwood logo">
</p>

<h3 align="center">Weftwood</h3>
<p align="center"><b>Go on the server, signals in the browser, one fabric.</b></p>

Weftwood is an experimental web UI framework for Go developers. Components feel like React,
but they compile to **Go that renders HTML** and **a tiny bit of JavaScript** only where the page
is interactive. Built on web standards, with no Node.js needed to build or run.

- ⚡ **Go-speed rendering**: server HTML comes from plain Go functions
- 🪶 **~1.4 KB runtime**: static parts of a page ship zero JavaScript
- 📦 **One binary**: the bundler runs inside Go, so `go build` gives you the whole app
- 🔒 **Safe by default**: only explicit public types reach the browser, and all output is escaped
- 🎨 **Real look and feel**: Tailwind v4 works as-is; accessible widgets build on native HTML

> **Status: early and experimental.** The runtime and Go rendering work today; the component
> compiler is next. Follow along, try the example, and share ideas.

**Start here:** [weftwood/weftwood](https://github.com/weftwood/weftwood) ·
[design notes](https://github.com/weftwood/weftwood/blob/main/docs/design.md) ·
[research](https://github.com/weftwood/weftwood/tree/main/docs/research)

<sub>In weaving, the <i>warp</i> is the fixed structure and the <i>weft</i> runs through it. Go is the warp; the browser is the weft.</sub>
