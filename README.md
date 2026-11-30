# ESLint Config Setup

[![Powered by Sebastian Software](https://img.shields.io/badge/Powered%20by-Sebastian%20Software-00718d?style=flat-square)](https://oss.sebastian-software.com)
[![CI](https://github.com/sebastian-software/eslint-config-setup/actions/workflows/ci.yml/badge.svg)](https://github.com/sebastian-software/eslint-config-setup/actions/workflows/ci.yml)
[![npm version](https://img.shields.io/npm/v/eslint-config-setup.svg)](https://www.npmjs.com/package/eslint-config-setup)
[![npm downloads](https://img.shields.io/npm/dm/eslint-config-setup.svg)](https://www.npmjs.com/package/eslint-config-setup)
[![Codecov](https://img.shields.io/codecov/c/github/sebastian-software/eslint-config-setup)](https://codecov.io/gh/sebastian-software/eslint-config-setup)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Node.js](https://img.shields.io/node/v/eslint-config-setup.svg)](https://nodejs.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0+-blue.svg)](https://www.typescriptlang.org)
[![ESLint](https://img.shields.io/badge/ESLint-10+-4B32C3.svg)](https://eslint.org)

The ESLint config for teams that ship with AI and want to move fast.

Most ESLint configs compose rules at runtime from dozens of plugins. That means version conflicts, plugin mismatches, and "works on my machine" differences. **ESLint Config Setup** resolves every rule at build time — you get a flat, pre-built config where every rule is already decided. No runtime composition of rules, no surprises. The one thing applied at load time is the optional `spellcheck` setting.

- **AI guardrails** — a dedicated `ai` mode that enforces what code review can't: explicit types, strict naming, no magic values, complexity limits. Rules that humans find tedious are trivial for an AI to follow. The AI doesn't push back. It just fixes the code.
- **OxLint-ready** — a single `oxlint` flag disables every ESLint rule that OxLint already covers, and `getOxlintConfig()` generates a matching OxLint config. No manual migration, no rule conflicts, no coverage gaps. Run both linters and keep the full rule surface.
- **30 lint integrations, one import** — TypeScript (`strictTypeChecked`), React 19, import cycles, security, browser compat, spell checking, formatter-conflict support, and more. Rules pre-resolved at build time; `spellcheck` options applied at load time. No plugin conflicts, no version mismatches.

```typescript
// eslint.config.ts
import { getEslintConfig } from "eslint-config-setup"

export default await getEslintConfig({ react: true, ai: true })
```

## Quick Start

```bash
npm install -D eslint-config-setup eslint typescript
```

```typescript
// eslint.config.ts
import { getEslintConfig } from "eslint-config-setup"

export default await getEslintConfig({ react: true })
```

Requires Node.js >= 22, ESLint >= 10, and TypeScript >= 5.0.

## Configuration flags

| Flag | Default | What it does |
|------|---------|--------------|
| `react` | `false` | React 19+ with Hooks, Compiler, JSX-A11y, Storybook, Testing Library |
| `node` | `false` | Node.js globals, `eslint-plugin-n`. Disables browser compat checks. |
| `ai` | `false` | Strict guardrails for AI-generated code (naming, types, complexity) |
| `oxlint` | `false` | Disables ESLint rules already covered by OxLint |

Flags are independent. Combine them however you need.

### Spell checking

Spell checking (`@cspell/eslint-plugin`, on identifiers and comments) is on by default and comes with a runtime cost: it is by far the most expensive rule in the config, and on large codebases it can dominate total lint time. In codebases that are not written in English it also reports ordinary words in large numbers. Configure it with the `spellcheck` option, or turn it off:

```typescript
// Turn spell checking off
const config = await getEslintConfig({ react: true, spellcheck: false })

// Or add a language and accepted words
const config = await getEslintConfig({
  spellcheck: { language: "en,de", words: ["Mandant"] },
})
```

`spellcheck` is not a build-time flag. It does not change which pre-built config is loaded and is applied when the config loads. See the [configuration guide](https://sebastian-software.github.io/eslint-config-setup/guide/configuration) for languages, dictionaries and measurements.

## Customizing rules

```typescript
import { getEslintConfig, disableRule, addRule } from "eslint-config-setup"

const config = await getEslintConfig({ react: true, ai: true })

disableRule(config, "@typescript-eslint/no-magic-numbers", { scope: "tests" })
addRule(config, "no-console", "off", { scope: "scripts" })

export default config
```

## Documentation

- [Getting Started](https://sebastian-software.github.io/eslint-config-setup/guide/getting-started) — installation and setup
- [React Linting](https://sebastian-software.github.io/eslint-config-setup/guide/react) — React 19 rules, compat layer, and OxLint acceleration
- [AI Mode](https://sebastian-software.github.io/eslint-config-setup/guide/ai-mode) — why AI-generated code needs different rules
- [OxLint Integration](https://sebastian-software.github.io/eslint-config-setup/guide/oxlint) — run ESLint + OxLint without conflicts
- [Included Plugins](https://sebastian-software.github.io/eslint-config-setup/guide/plugins) — what's included and why
- [Configuration](https://sebastian-software.github.io/eslint-config-setup/guide/configuration) — flags and usage examples
- [Rule API](https://sebastian-software.github.io/eslint-config-setup/guide/rule-api) — rule manipulation and scoped overrides
- [File Conventions](https://sebastian-software.github.io/eslint-config-setup/guide/file-conventions) — automatic test/config/story/script overrides
- [Modular Imports](https://sebastian-software.github.io/eslint-config-setup/guide/modular-imports) — compose individual config blocks manually
- [Architecture](https://sebastian-software.github.io/eslint-config-setup/guide/architecture) — how pre-generation works
- [Contributing](https://sebastian-software.github.io/eslint-config-setup/guide/contributing) — monorepo workflow, self-linting, and hooks

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for development setup, architecture overview, and PR guidelines.

## License

[MIT](LICENSE)

---

<!-- sebastian-software-branding:start -->
<p align="center">
  <a href="https://oss.sebastian-software.com">
    <img src="https://brand.sebastian-software.com/sebastian-software/logo-software.svg" alt="Sebastian Software" width="240" />
  </a>
</p>

<p align="center">
  <a href="https://oss.sebastian-software.com">Open Source at Sebastian Software</a><br />
  Copyright &copy; 2026 Sebastian Software GmbH
</p>
<!-- sebastian-software-branding:end -->
