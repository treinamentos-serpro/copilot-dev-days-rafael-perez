🌐 [Português (BR)](README.pt_BR.md) | [Español](README.es.md)

<div align="center">

# 🎮 Soc Ops

### Social Bingo for in-person mixers — and a hands-on lab for GitHub Copilot Agent Mode

**Find people who match the questions, mark your board, and shout Bingo when you get 5 in a row!**

[📚 Start the Lab Guide](workshop/GUIDE.md) · [🚀 Run it locally](#-quick-start) · [🧠 What you'll learn](#-what-youll-learn)

</div>

---

## ✨ What is this?

**Soc Ops** is a small Java / Spring Boot social bingo game — the perfect real-world playground for practicing **GitHub Copilot's Agent Mode** in VS Code. You'll take a working-but-plain app and level it up: teach the AI about your codebase, redesign the UI, build custom agents, and ship new features with TDD.

No AI experience required — just curiosity and about an hour of your time.

## 🎯 What You'll Learn

| # | Skill | Description |
|---|-------|-------------|
| 1 | **Context Engineering** | Teach AI about your codebase with instructions |
| 2 | **Agentic Primitives** | Use background agents, cloud agents, and custom workflows |
| 3 | **Design-First Development** | Let AI iterate on UI while you guide the vision |
| 4 | **Test-Driven Development** | Use TDD agents for reliable feature development |

## 📚 Lab Guide

| Part | Title |
|------|-------|
| [**00**](workshop/00-overview.md) | Overview & Checklist |
| [**01**](workshop/01-setup.md) | Setup & Context Engineering |
| [**02**](workshop/02-design.md) | Design-First Frontend |
| [**03**](workshop/03-quiz-master.md) | Custom Quiz Master |
| [**04**](workshop/04-multi-agent.md) | Multi-Agent Development |

> 📝 Lab guides are also available in the [`workshop/`](workshop/) folder for offline reading.

---

## 🚀 Quick Start

### Prerequisites

- [Java 21 JDK](https://adoptium.net/) or higher
- [Apache Maven 3.9+](https://maven.apache.org/) (or use the included Maven Wrapper)

### Run

```bash
cd socops
./mvnw spring-boot:run
```

Then open [http://localhost:8080](http://localhost:8080) and start playing.

### Build

```bash
cd socops
./mvnw clean package
```

### Test

```bash
cd socops
./mvnw test
```

---

## 🛠️ Tech Stack

Java 21 · Spring Boot 3.4 · Thymeleaf · Maven — no frontend build pipeline, no external CSS framework.

## 📄 License

See [LICENSE](LICENSE) for details. Deploys automatically to GitHub Pages on push to `main`.
