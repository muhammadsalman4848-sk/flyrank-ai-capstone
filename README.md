# FlyRank AI Capstone

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Node.js](https://img.shields.io/badge/Node.js-18%2B-green.svg)](https://nodejs.org/)

A professional GitHub repository for the **AI Fluency Internship Capstone** at FlyRank. This project documents my journey learning AI-assisted software development while applying industry-standard practices for version control, documentation, and collaboration.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Objectives](#objectives)
- [Technology Stack](#technology-stack)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
- [Repository Structure](#repository-structure)
- [Development Workflow](#development-workflow)
- [License](#license)
- [Author](#author)

---

## Project Overview

This repository serves as the central workspace for my AI Fluency Internship assignments and capstone project. It is designed to demonstrate how modern developers can combine traditional software engineering practices with AI-powered tools to write cleaner code, ship faster, and maintain professional repositories.

**Key focus areas:**

- Building and maintaining a production-ready GitHub repository
- Using AI assistants (Cursor, Claude, ChatGPT) as collaborative development partners
- Following Conventional Commits and clean coding conventions
- Documenting decisions, setup steps, and project progress clearly

As the capstone evolves, this repository will grow to include application code, configuration files, and additional documentation.

---

## Objectives

| # | Objective | Status |
|---|-----------|--------|
| 1 | Set up a professional GitHub repository with README, LICENSE, and `.gitignore` | ✅ Complete |
| 2 | Learn AI-assisted development workflows with Cursor and Claude | 🔄 In Progress |
| 3 | Follow [Conventional Commits](https://www.conventionalcommits.org/) for all changes | 🔄 In Progress |
| 4 | Build a capstone project using Node.js and modern tooling | ⏳ Planned |
| 5 | Improve collaboration skills between developer and AI assistants | 🔄 In Progress |

---

## Technology Stack

### Runtime & Tools

| Category | Technology |
|----------|------------|
| **Runtime** | [Node.js](https://nodejs.org/) (v18+) |
| **Version Control** | [Git](https://git-scm.com/) & [GitHub](https://github.com/) |
| **IDE** | [Cursor](https://cursor.com/) |
| **AI Assistants** | [Claude](https://claude.ai/), [ChatGPT](https://chat.openai.com/) |

### Conventions

- **Commit messages:** [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `docs:`, etc.)
- **Code style:** Clean, readable code with meaningful variable names
- **Documentation:** Step-by-step explanations for learning and onboarding

---

## Getting Started

### Prerequisites

Before cloning this repository, ensure you have the following installed:

| Tool | Minimum Version | Download |
|------|-----------------|----------|
| Git | 2.30+ | [git-scm.com](https://git-scm.com/downloads) |
| Node.js | 18.x+ | [nodejs.org](https://nodejs.org/) |
| Cursor IDE | Latest | [cursor.com](https://cursor.com/) |

Verify your installations:

```bash
git --version
node --version
npm --version
```

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/muhammadsalman4848-sk/flyrank-ai-capstone.git
cd flyrank-ai-capstone
```

**2. Review project documentation**

- Read this `README.md` for project context and setup
- Review `CLAUDE.md` for AI assistant guidelines and coding conventions used in this project

**3. Install dependencies (when available)**

When a `package.json` is added to the project, install dependencies with:

```bash
npm install
```

**4. Configure environment variables (when applicable)**

If the project requires environment variables, copy the example file and fill in your values:

```bash
cp .env.example .env
```

> **Note:** Never commit `.env` files or secrets to the repository. They are excluded via `.gitignore`.

---

## Repository Structure

```
flyrank-ai-capstone/
├── README.md          # Project documentation (this file)
├── LICENSE            # MIT License
├── CLAUDE.md          # AI assistant guidelines and coding conventions
└── .gitignore         # Git ignore rules for Node.js projects
```

---

## Development Workflow

1. **Create a branch** for each feature or assignment:

   ```bash
   git checkout -b feat/your-feature-name
   ```

2. **Make changes** with AI assistance in Cursor, following the conventions in `CLAUDE.md`.

3. **Commit using Conventional Commits**:

   ```bash
   git add .
   git commit -m "feat: add user authentication module"
   ```

4. **Push and open a pull request** on GitHub for review.

---

## License

This project is licensed under the **MIT License**. See [LICENSE](LICENSE) for full details.

---

## Author

**Muhammad Salman Khan**

- GitHub: [@muhammadsalman4848-sk](https://github.com/muhammadsalman4848-sk)
- Project: FlyRank AI Fluency Internship Capstone
