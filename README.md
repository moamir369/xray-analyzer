# 🔍 X-Ray Analyzer

<p align="center">
  <b>A CLI tool to inspect and understand software projects quickly.</b>
</p>

<p align="center">
  <a href="https://pypi.org/project/xray-analyzer/"><img src="https://img.shields.io/pypi/v/xray-analyzer?color=00d2ff&style=for-the-badge" alt="PyPI Version"></a>
  <a href="https://pypi.org/project/xray-analyzer/"><img src="https://img.shields.io/pypi/pyversions/xray-analyzer?color=green&style=for-the-badge" alt="Python Version"></a>
  <a href="https://github.com/moamir369/xray-analyzer/blob/main/LICENSE"><img src="https://img.shields.io/github/license/moamir369/xray-analyzer?color=orange&style=for-the-badge" alt="License"></a>
</p>

---

Point **xray** at any project folder and it instantly detects the project type, identifies entry files, parses dependencies, and renders a visual overview — no need to dig through codebases manually.

---

## 📸 Previews

### 1. Project Overview & Quick Inspection
Run `xray` to get an instant breakdown of project status, entry points, detected runtime, and configuration files:

<p align="center">
  <img src="https://raw.githubusercontent.com/moamir369/xray-analyzer/main/assets/overview.png" alt="X-Ray Overview" width="85%">
</p>

---

### 2. Visual Directory Tree
Run `xray --tree` to view a clean tree structure with custom file icons:

<p align="center">
  <img src="https://raw.githubusercontent.com/moamir369/xray-analyzer/main/assets/tree.png" alt="X-Ray Tree View" width="85%">
</p>

---

### 3. CLI Command Options
Run `xray --help` to explore all available flags and capabilities:

<p align="center">
  <img src="https://raw.githubusercontent.com/moamir369/xray-analyzer/main/assets/help.png" alt="X-Ray Help Screen" width="85%">
</p>

---

## ✨ Features

- **Multi-Language Project Detection**: Detects Python, Node.js, Java, C/C++, and Rust setups.
- **Entry Point Finder**: Automatically spots entry scripts (`main`, `app`, `index`, `server`, `cli`, `run`).
- **Dependency Resolution**: Parses `requirements.txt`, `package.json`, `pyproject.toml`, `Cargo.toml`, `pom.xml`, and `CMakeLists.txt`.
- **Interactive Tree & Stats**: Visual directory tree (`--tree`) with depth control (`--depth`) and extension filtering (`--only`).
- **Deep File Inspector**: Inspect imports, functions, classes, and main conditions across 7 major languages using `--inspect`.
- **Project Summary**: Plain-language AI-style summary via `--explain`.

---

## 📦 Installation

Install via `pip`:

```bash
pip install xray-analyzer
```

*Requires **Python 3.10+***

---

## 🚀 Usage Guide

### General Overview
Navigate into any codebase directory and run:

```bash
xray
```

Or target a specific path:
```bash
xray path/to/project
```

### Visual Tree Navigation
```bash
xray --tree                   # Show project directory tree
xray --tree --depth 2         # Limit folder depth
xray --tree --only .py        # Filter tree to show python files only
```

### Code Inspection & Analysis
```bash
xray --stats                  # Show file count breakdown by extension
xray --explain                # Generate a plain-language project summary
xray --inspect path/to/file.py # Deep scan imports, functions, and classes in a file
```

---

## 🛠️ Supported Languages & Detection Matrix

| Language | Entry Point Detection | Dependency Files | Code Inspection (`--inspect`) |
| :--- | :--- | :--- | :--- |
| **Python** | `main.py`, `app.py`, `cli.py` | `requirements.txt`, `pyproject.toml` | `if __name__ == "__main__":` |
| **Node.js** | `index.js`, `server.js` | `package.json` | `require.main === module` |
| **Java** | `Main.java`, `App.java` | `pom.xml`, `build.gradle` | `public static void main` |
| **C / C++** | `main.c`, `main.cpp` | `CMakeLists.txt`, `Makefile` | `int main()` |
| **Rust** | `main.rs`, `lib.rs` | `Cargo.toml` | `fn main()` |

---

## 📄 License

Distributed under the **MIT License**. See `LICENSE` for details.

---

<p align="center">
  Developed by <a href="https://github.com/moamir369">Muhammet Emir Hallek</a>
</p>
