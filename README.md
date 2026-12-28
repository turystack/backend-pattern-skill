<div align="center">
  <a href="https://tury.dev"><img src="https://tury.dev/logo.svg" alt="Turystack" width="88" height="88" /></a>
  <h1>@turystack/backend-pattern</h1>
  <p>An agent skill that says how each layer of a Turystack backend is written.</p>
  <p>
    <a href="https://www.npmjs.com/package/@turystack/backend-pattern"><img src="https://img.shields.io/npm/v/@turystack/backend-pattern" alt="npm version" /></a>
    <a href="https://github.com/turystack/backend-pattern-skill/actions/workflows/validate.yml"><img src="https://github.com/turystack/backend-pattern-skill/actions/workflows/validate.yml/badge.svg?branch=main" alt="Validate" /></a>
    <a href="https://github.com/turystack/backend-pattern-skill/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT license" /></a>
  </p>
  <p>
    <a href="https://tury.dev/libs/backend-pattern">Documentation</a> ·
    <a href="https://www.npmjs.com/package/@turystack/backend-pattern">npm</a> ·
    <a href="https://github.com/turystack/backend-pattern-skill/issues">Issues</a>
  </p>
</div>

## What it solves

Backend engineering constitution skill — how each layer and cross-cutting concern is written in a turystack backend. Installed into .claude/skills and/or .codex/skills via the turystack CLI.

- **One file per layer:** schemas, controllers, use cases, repositories, entities, adapters and background handlers.
- **The concerns that cross them:** events, errors, security, telemetry, resilience, idempotency and search.
- **Testing:** what gets a test, and which kind.

## Installation

```bash
pnpm add -D @turystack/backend-pattern
```

## Usage

The Turystack CLI copies the skill into the project, where the agent finds it:

```bash
npx @turystack/cli skills --skills backend --claude --yes   # .claude/skills
npx @turystack/cli skills --skills backend --codex --yes    # .codex/skills
```

It lands as `turystack-backend-pattern` and is rewritten on every install: a project reads it and never edits it. `turystack create` installs it into `.claude/skills` by itself.

## Contents

- [Backend Engineering Standards](00-overview.md)
- [Project Structure & Domain Boundaries](01-project-structure.md)
- [Schemas](02-schemas.md)
- [Controllers](03-controllers.md)
- [Use Cases](04-use-cases.md)
- [Repositories & Persistence Policy](05-repositories.md)
- [Entities](06-entities.md)
- [Adapters](07-adapters.md)
- [Background Handlers](08-background-handlers.md)
- [Events](09-events.md)
- [Error Handling](10-error-handling.md)
- [Security](11-security.md)
- [Testing](12-testing.md)
- [Telemetry Policy](13-telemetry.md)
- [Resilience](14-resilience.md)
- [Idempotency](15-idempotency.md)
- [Search](16-search.md)
- [Storage](17-storage.md)
- [Skill manifest](SKILL.md)

## Documentation

**https://tury.dev/libs/backend-pattern**

## Development

```bash
npx @turystack/proof-mode-gates skill .
```

## License

[MIT](https://github.com/turystack/backend-pattern-skill/blob/main/LICENSE) © Turystack
