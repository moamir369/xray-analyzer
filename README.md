```markdown
# 🔍 xray-analyzer

<p align="center">
  <b>A CLI tool to inspect and understand software projects quickly.</b>
</p>

<p align="center">
  <a href="https://pypi.org/project/xray-analyzer/"><img src="https://img.shields.io/pypi/v/xray-analyzer?color=00d2ff&style=for-the-badge" alt="PyPI Version"></a>
  <a href="https://pypi.org/project/xray-analyzer/"><img src="https://img.shields.io/pypi/pyversions/xray-analyzer?color=green&style=for-the-badge" alt="Python Version"></a>
  <a href="https://github.com/moamir369/xray-analyzer/blob/main/LICENSE"><img src="https://img.shields.io/github/license/moamir369/xray-analyzer?color=orange&style=for-the-badge" alt="License"></a>
</p>

---

Point **xray** at any project folder and it detects the project type, finds entry files and dependencies, and gives you a quick overview — no need to dig through the codebase manually.

---

## 📸 Previews

### 1. Overview Report
Run `xray` to generate an immediate project summary showing status, project type, suggested run command, entry points, and dependency files:

<p align="center">
  <img src="https://raw.githubusercontent.com/moamir369/xray-analyzer/main/assets/overview.png" alt="xray overview" width="85%">
</p>

---

### 2. Visual Project Tree
Run `xray --tree` to render a clear visual folder layout:

<p align="center">
  <img src="https://raw.githubusercontent.com/moamir369/xray-analyzer/main/assets/tree.png" alt="xray tree" width="85%">
</p>

---

### 3. CLI Options & Help
Run `xray --help` to see all available execution flags:

<p align="center">
  <img src="https://raw.githubusercontent.com/moamir369/xray-analyzer/main/assets/help.png" alt="xray help" width="85%">
</p>

---

## ⚡ Installation

Install directly via `pip`:

```bash
pip install xray-analyzer

```

**Requirements:** Python 3.10+

---

## 🚀 Usage

Run inside (or point at) any project directory:

```bash
xray                             # overview report: type, status, run command
xray --tree                      # visual project tree
xray --tree --depth 2            # limit tree depth
xray --tree --only .py           # filter tree by extension
xray --stats                     # file counts by extension
xray --explain                   # plain-language summary of the project
xray --inspect path/to/file.py   # imports, functions, classes in one file

```

---

## 🔍 What it detects

* **Project type:** Python, Node.js, Java, C/C++, Rust
* **Entry files:** Files matching common patterns (`main`, `app`, `index`, `server`, `cli`, `run`)
* **Dependencies:** `requirements.txt`, `package.json`, `pyproject.toml`, `pom.xml`, `Cargo.toml`, `CMakeLists.txt`
* **Suggested run command:** Automatically generated based on the detected project type

### File Inspection (`--inspect`)

`--inspect` supports **Python**, **JavaScript**, **TypeScript**, **Java**, **C**, **C++**, and **Rust** — extracting imports, functions/methods, classes (or their closest equivalent per language), and whether the file has a recognizable entry point:

* `if __name__ == "__main__":` in Python
* `public static void main` in Java
* `int main()` in C/C++
* `fn main()` in Rust
* `require.main === module` in Node.js

---

## 📄 License

Distributed under the **MIT** License.

---
