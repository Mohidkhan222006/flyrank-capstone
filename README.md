# FlyRank Capstone

A capstone project built during my internship to practice modern development workflows, AI-assisted coding, and professional Git practices.

> **Status:** Early setup — repository scaffolding is in place. Application code and `package.json` are coming soon.

## Description

This repository is the home for my internship capstone work. The goal is to build a complete Node.js project from the ground up while learning how to collaborate effectively with AI tools, write clean code, and maintain a professional repository that is easy for others to understand and run.

## Tech Stack

- **Node.js** — JavaScript runtime for server-side development
- **JavaScript** — Primary programming language
- **Git** — Version control and collaboration
- **Cursor** — AI-assisted development environment

## Prerequisites

Before you begin, make sure you have the following installed:

- [Node.js](https://nodejs.org/) (v18 or later recommended)
- [Git](https://git-scm.com/)
- A code editor such as [Cursor](https://cursor.com/) or VS Code

Verify your setup:

```bash
node --version
npm --version
git --version
```

## Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/Mohidkhan222006/flyrank-capstone.git
   cd flyrank-capstone
   ```

2. **Install dependencies** *(once `package.json` is added)*

   ```bash
   npm install
   ```

3. **Set up environment variables** *(if required)*

   ```bash
   cp .env.example .env
   ```

   Edit `.env` with your local configuration. Never commit this file.

## Usage

The application entry point will live in `src/` once development begins.

**Start the project** *(after setup is complete)*:

```bash
npm start
```

**Run in development mode with auto-reload** *(if configured)*:

```bash
npm run dev
```

**Run tests** *(if configured)*:

```bash
npm test
```

> **Note:** These scripts will be available after the initial application code and `package.json` are added to the repository.

## Project Goals

- Learn AI-assisted development workflows
- Build a complete, well-structured project from scratch
- Follow [Conventional Commits](https://www.conventionalcommits.org/) for clear Git history
- Maintain clean, readable code suitable for professional review
- Document the project so others can set it up easily

## License

This project is licensed under the [MIT License](LICENSE).
