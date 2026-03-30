<p align="center">
  <img src="https://raw.githubusercontent.com/almide/almide/main/docs/assets/almide.svg" alt="Almide" width="80" />
</p>

<h3 align="center">Almide</h3>
<p align="center">The language LLMs can write most accurately.</p>

<p align="center">
  <a href="https://almide.github.io/playground/">Playground</a> ·
  <a href="https://github.com/almide/almide">Compiler</a> ·
  <a href="https://github.com/almide/docs">Docs</a>
</p>

---

Almide is a functional programming language that compiles to **Rust** and **WebAssembly**. Every design decision serves one metric: **modification survival rate** — how often LLM-generated code compiles and runs correctly on the first try.

### Packages

| Package | Description |
|---------|-------------|
| [yaml](https://github.com/almide/yaml) | YAML parser and serializer |
| [toml](https://github.com/almide/toml) | TOML v1.0 parser and serializer |
| [csv](https://github.com/almide/csv) | CSV parser and serializer |
| [base64](https://github.com/almide/base64) | Base64 encoding and decoding |

### Tooling

| Tool | Description |
|------|-------------|
| [almide-bindgen](https://github.com/almide/almide-bindgen) | Universal FFI binding generator (20 languages) |
| [almide-lander](https://github.com/almide/almide-lander) | Cross-language package exporter |
| [vscode-almide](https://github.com/almide/vscode-almide) | VS Code extension |
| [tree-sitter-almide](https://github.com/almide/tree-sitter-almide) | Tree-sitter grammar |
