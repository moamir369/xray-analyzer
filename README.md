# 🔍 XRAY Project Analyzer

**Understand any software project before diving into its code.**

XRAY Project Analyzer is an open-source command-line tool that helps developers quickly explore software projects, identify their structure, locate potential entry points, and understand their dependencies.

Instead of manually searching through folders and source files, use `xray` to get a clear overview of your project directly from the terminal.

[![PyPI Version](https://img.shields.io/pypi/v/xray-analyzer?color=00D2FF\&style=for-the-badge)](https://pypi.org/project/xray-analyzer/)
[![Python Versions](https://img.shields.io/pypi/pyversions/xray-analyzer?style=for-the-badge)](https://pypi.org/project/xray-analyzer/)
[![License: MIT](https://img.shields.io/github/license/moamir369/xray-analyzer?color=orange\&style=for-the-badge)](https://github.com/moamir369/xray-analyzer/blob/main/LICENSE)

---

## ✨ Features

* **📋 Project Overview** — Get a quick summary of the project type, status, potential entry points, dependency files, and suggested run command.
* **🌳 Visual Project Tree** — Explore files and directories in a readable tree format.
* **📊 Project Statistics** — View file counts and statistics grouped by extension.
* **🎯 Extension Filtering** — Focus on specific file types to reduce noise.
* **🧠 Project Explanation** — Generate a plain-language summary of the project's structure and components.
* **🔎 Source Code Inspection** — Analyze supported source files to identify imports, functions, classes, and recognizable entry points.

## 📸 Screenshots

### 1. Project Overview

Get an immediate summary of a project's structure and detected information.

![XRAY Project Overview](https://github.com/moamir369/xray-analyzer/blob/main/assets/overview.png)

### 2. Visual Project Tree

Explore your project's files and directories with a clear, hierarchical layout.

![XRAY Project Tree](https://github.com/moamir369/xray-analyzer/blob/main/assets/tree.png)

### 3. Command-Line Interface

Discover available commands and options using the built-in help menu.

![XRAY CLI Help](https://github.com/moamir369/xray-analyzer/blob/main/assets/help.png)

---

## 📦 Installation

**Requirements:** Python 3.10 or newer.

Install XRAY directly from PyPI:

```bash
python -m pip install xray-analyzer
```

Verify the installation:

```bash
xray --version
```

Display the available commands:

```bash
xray --help
```

## 🚀 Quick Start

Navigate to a project directory and run:

```bash
xray
```

To analyze a specific project, provide its path:

```bash
xray /path/to/your/project
```

XRAY will generate an overview using its project detection and analysis features.

## 🛠️ Usage

| Command                          | Description                                            |
| -------------------------------- | ------------------------------------------------------ |
| `xray`                           | Display the project overview for the current directory |
| `xray /path/to/project`          | Analyze a specific project directory                   |
| `xray --tree`                    | Display the project directory tree                     |
| `xray --tree --depth 2`          | Limit the tree depth to two levels                     |
| `xray --tree --only .py`         | Show files filtered by the `.py` extension             |
| `xray --stats`                   | Display project statistics                             |
| `xray --explain`                 | Generate a plain-language project explanation          |
| `xray --inspect path/to/file.py` | Inspect a source code file                             |
| `xray --version`                 | Display the installed version                          |
| `xray --help`                    | Display all available options                          |

### Examples

**Explore a project's structure:**

```bash
xray --tree --depth 2
```

**Focus on Python files:**

```bash
xray --tree --only .py
```

**View project statistics:**

```bash
xray --stats
```

**Inspect a source file:**

```bash
xray --inspect src/main.py
```

**Get a project explanation:**

```bash
xray --explain
```

## 🔍 Project Detection

XRAY recognizes common project structures and configuration files to help developers understand unfamiliar codebases.

### Supported Project Types

* Python
* JavaScript / Node.js
* Java
* C / C++
* Rust

### Entry Point Detection

XRAY searches for common entry-file naming patterns, including:

`main`, `app`, `index`, `server`, `cli`, and `run`.

Detected entry points and suggested run commands depend on the project structure and available files.

### Dependency and Configuration Files

XRAY recognizes common dependency and build configuration files, including:

| Ecosystem            | Files                                |
| -------------------- | ------------------------------------ |
| Python               | `requirements.txt`, `pyproject.toml` |
| JavaScript / Node.js | `package.json`                       |
| Java                 | `pom.xml`                            |
| Rust                 | `Cargo.toml`                         |
| C / C++              | `CMakeLists.txt`                     |

## 🔬 Source Code Inspection

The `--inspect` command supports the following languages:

* Python
* JavaScript
* TypeScript
* Java
* C
* C++
* Rust

It extracts relevant code information, such as imports, functions or methods, class declarations, and recognizable entry-point patterns.

Examples of entry-point patterns include:

**Python**

```python
if __name__ == "__main__":
```

**Java**

```java
public static void main(String[] args)
```

**C / C++**

```cpp
int main()
```

**Rust**

```rust
fn main()
```

**Node.js**

```javascript
require.main === module
```

The information extracted depends on the language and the structure of the inspected file.

## 🧰 Built With

* **[Python](https://www.python.org/)** — Core programming language
* **[Typer](https://typer.tiangolo.com/)** — Command-line interface
* **[Rich](https://rich.readthedocs.io/)** — Readable terminal output and formatting

## 🗺️ Roadmap

XRAY Project Analyzer is an evolving project, and there is more to come! 🚀

Planned improvements for future releases include:

* 🤖 **AI-Powered Analysis** — Integrate artificial intelligence to help developers better understand codebases and explore unfamiliar projects.
* 🧠 **Intelligent Code Explanation** — Provide clearer explanations of code, functions, and project components using AI.
* 🔍 **Advanced Project Analysis** — Improve project structure analysis and dependency detection.
* 🌐 **Expanded Language Support** — Add support for more programming languages and build systems.
* 📊 **Enhanced Reports** — Provide more detailed and insightful project analysis reports.

These features are planned for future updates and are not yet available in the current release.

Stay tuned for upcoming improvements! ✨


## 🤝 Feedback and Contributions

Feedback, bug reports, and feature suggestions are welcome.

If you find XRAY useful, consider starring the repository on GitHub ⭐

**GitHub Repository:**
https://github.com/moamir369/xray-analyzer

**PyPI Package:**
https://pypi.org/project/xray-analyzer/

## 📄 License

XRAY Project Analyzer is distributed under the **MIT License**. See the [LICENSE](https://github.com/moamir369/xray-analyzer/blob/main/LICENSE) file for details.

---

**Built to make exploring software projects simpler, faster, and more intuitive.** 🔍
