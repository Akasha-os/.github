# Contributing to Akasha

Thank you for your interest in contributing. Akasha is an open source project
and contributions of all kinds are welcome — bug reports, documentation
improvements, new connectors, and code contributions.

---

## Ways to contribute

### Report a bug
Open an issue in the relevant repository. Include:
- What you expected to happen
- What actually happened
- Steps to reproduce
- Your environment (OS, Docker version, AI provider)

### Suggest a feature
Open an issue with the `enhancement` label. Describe the problem you're
trying to solve, not just the solution. We'll discuss before you build.

### Build a connector
The fastest way to contribute something useful. See the
[connector authoring guide](https://github.com/akasha-os/connector-sdk)
for a step-by-step walkthrough.

### Improve the docs
Documentation lives in [akasha-os/docs](https://github.com/akasha-os/docs).
Fixing typos, improving explanations, and adding examples are all valuable.

### Submit a code contribution
For anything beyond small fixes, open an issue first so we can discuss
the approach before you invest time building it.

---

## Development setup

### Requirements

- Node.js 20+
- Docker + Docker Compose
- An AI provider API key, or Ollama running locally

### Getting started

```bash
git clone https://github.com/akasha-os/akasha
cd akasha
npm install
cp .env.example .env
docker compose up
```

See the [README](https://github.com/akasha-os/akasha) for full setup instructions.

---

## Pull request process

1. **Fork** the repository and create your branch from `main`
2. **Name your branch** descriptively — `fix/ingestion-retry`, `feat/github-connector`
3. **Write tests** for new behaviour where applicable
4. **Update documentation** if your change affects behaviour or configuration
5. **Open a pull request** with a clear description of what and why
6. **Keep it focused** — one concern per PR

PRs are reviewed by maintainers. We aim to respond within a few days.

### Commit style

We use conventional commits:

```
feat: add GitHub connector
fix: retry extraction on LLM timeout
docs: update connector authoring guide
chore: bump dependencies
refactor: simplify entity resolution logic
```

---

## Code style

- TypeScript throughout — no `any` without justification
- Zod for all validation — no raw type assertions on external data
- NestJS conventions for backend modules
- Prettier + ESLint — run `npm run lint` before submitting

---

## Community standards

All contributors are expected to follow our
[Code of Conduct](./CODE_OF_CONDUCT.md).

We are committed to a welcoming, respectful community. Harassment,
discrimination, and dismissive behaviour will not be tolerated.

---

## Questions

Open a discussion in [GitHub Discussions](https://github.com/akasha-os/akasha/discussions)
rather than an issue for general questions, ideas, or conversation.