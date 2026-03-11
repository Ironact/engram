# Contributing to Engram

Thanks for your interest in contributing! 🧠

## Getting Started

```bash
git clone https://github.com/Ironact/engram.git
cd engram
pnpm install
pnpm build
pnpm test
```

## Project Structure

```
packages/
  core/       # Memory engine — the brain
  server/     # REST API — the interface
  openclaw/   # OpenClaw plugin — the integration
  cli/        # CLI tool — the control panel
```

## How to Contribute

### Bug Reports
Open an issue with:
- What happened
- What you expected
- Steps to reproduce
- Your environment (OS, Node.js version, OpenClaw version)

### Feature Requests
Open an issue describing:
- The problem you're trying to solve
- Your proposed solution
- Alternatives you've considered

### Pull Requests
1. Fork the repo
2. Create a branch (`feat/my-feature` or `fix/my-bug`)
3. Write tests for your changes
4. Make sure `pnpm test` passes
5. Submit a PR with a clear description

## Areas We Need Help

- **Storage backends**: Postgres+pgvector, Milvus, Weaviate adapters
- **Agent framework adapters**: Claude Code MCP, LangChain, CrewAI
- **Embedding models**: Benchmarks for multilingual (especially CJK)
- **Memory lifecycle**: Decay algorithms, dedup strategies
- **Documentation**: Tutorials, examples, translations

## Code Style
- TypeScript strict mode
- Prettier for formatting
- ESLint for linting
- Conventional Commits for messages

## License
By contributing, you agree that your contributions will be licensed under MIT.
