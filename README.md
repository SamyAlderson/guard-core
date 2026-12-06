# guard‑core

![GitHub release (latest by date)](https://img.shields.io/github/v/release/samyalderson/guard-core?style=flat-square)
![GitHub license](https://img.shields.io/github/license/samyalderson/guard-core?style=flat-square)
![GitHub Workflow Status](https://img.shields.io/github/actions/workflow/status/samyalderson/guard-core/ci.yml?branch=main&label=CI&style=flat-square)
![npm](https://img.shields.io/npm/dt/guard-core?style=flat-square)
![npm](https://img.shields.io/npm/v/guard-core?style=flat-square)

> **guard‑core** – a lightweight, extensible library that provides robust runtime validation and guarding utilities for JavaScript/TypeScript projects.

---

## Table of Contents

- [Features](#features)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Usage](#usage)
- [Architecture Overview](#architecture-overview)
- [Documentation](#documentation)
- [Contributing](#contributing)
- [License](#license)
- [Support & Contact](#support--contact)

---

## Features

- **Improved Documentation** – comprehensive API reference, tutorials, and best‑practice guides.
- **Better Examples** – ready‑to‑run snippets covering common guard patterns.
- **Clear Usage** – intuitive API surface with TypeScript typings out of the box.
- **Extensible** – plug‑in architecture for custom guard strategies.
- **Zero‑Runtime Overhead** – tree‑shakable design for modern bundlers.

---

## Installation

```bash
# npm
npm i guard-core

# yarn
yarn add guard-core

# pnpm
pnpm add guard-core
```

> **Note**: `guard-core` requires **Node.js >= 14** and works with both CommonJS and ES modules.

---

## Quick Start

```ts
import { guard } from 'guard-core';

// Define a simple guard for a user object
const isUser = guard({
  id: 'number',
  name: 'string',
  email: (value: unknown) => typeof value === 'string' && /\S+@\S+\.\S+/.test(value)
});

const payload = { id: 42, name: 'Samy', email: 'sam@example.com' };

if (isUser(payload)) {
  // TypeScript now knows `payload` conforms to the `User` type
  console.log('✅ Valid user:', payload);
} else {
  console.error('❌ Invalid payload');
}
```

Run the example with:

```bash
node examples/quick-start.mjs
```

---

## Usage

### 1. Guard Definitions

Guards can be defined using:

| Definition Type | Description |
|-----------------|-------------|
| **Primitive**   | `"string"`, `"number"`, `"boolean"`, `"bigint"` |
| **Custom fn**   | `(value) => boolean` – any custom validation logic |
| **Nested object** | Recursively defined guards for deep structures |
| **Array**       | `Array.of(guard)` – validates each element |
| **Union**       | `guard.oneOf([guardA, guardB])` – passes if any guard matches |

```ts
import { guard } from 'guard-core';

const isAddress = guard({
  street: 'string',
  city: 'string',
  zip: (v) => typeof v === 'string' && /^\d{5}$/.test(v)
});

const isUser = guard({
  id: 'number',
  name: 'string',
  email: (v) => typeof v === 'string' && v.includes('@'),
  address: isAddress,
  roles: Array.of('string')
});
```

### 2. Guard API

| Method | Description |
|--------|-------------|
| `guard(schema)` | Creates a guard function from a schema. |
| `guard.oneOf([g1, g2, …])` | Returns a guard that succeeds if **any** of the supplied guards succeed. |
| `guard.allOf([g1, g2, …])` | Returns a guard that succeeds only if **all** supplied guards succeed. |
| `guard.optional(g)` | Makes a guard accept `undefined` or `null` as valid values. |
| `guard.withMessage(g, msg)` | Attaches a custom error message when validation fails. |

### 3. Runtime Validation

```ts
if (!isUser(payload)) {
  throw new Error('Invalid user payload');
}
```

When used in TypeScript, the guard narrows the type automatically:

```ts
// Inside the `if` block `payload` is inferred as `User`
payload.email.toUpperCase(); // ✅ safe
```

### 4. Integration with Validation Libraries

`guard-core` can be combined with popular validation pipelines (e.g., `zod`, `yup`) via the `guard.from` helper:

```ts
import { z } from 'zod';
import { guard } from 'guard-core';

const UserSchema = z.object({
  id: z.number(),
  name: z.string(),
  email: z.string().email()
});

const isUser = guard.from(UserSchema);
```

---

## Architecture Overview

```
guard-core
│
├─ src/
│   ├─ index.ts                # Public entry point
│   ├─ guard/
│   │   ├─ Guard.ts            # Core Guard class
│   │   ├─ primitives.ts       # Primitive guard factories
│   │   ├─ combinators.ts      # oneOf, allOf, optional, etc.
│   │   └─ utils.ts            # Type helpers & error handling
│   └─ adapters/
│       └─ zodAdapter.ts       # Bridge to external schema libraries
│
├─ dist/                       # Compiled ESNext & CommonJS bundles
├─ examples/
│   └─ quick-start.mjs
├─ test/
│   └─ guard.test.ts
└─ docs/
    └─ API.md
```

- **Modular design** – each guard type lives in its own module, making tree‑shaking possible.
- **Zero‑dependency core** – only dev‑dependencies (e.g., `typescript`, `jest`) are required for building/testing.
- **Adapter layer** – optional adapters allow seamless interop with external validation schemas.

---

## Documentation

- **API Reference** – https://github.com/samyalderson/guard-core/blob/main/docs/API.md
- **Guides & Tutorials** – https://github.com/samyalderson/guard-core/wiki
- **Examples** – see the `examples/` folder in the repository.

---

## Contributing

Contributions are welcome! Please follow these steps:

1. **Fork** the repository and **clone** your fork.
2. Create a feature branch:

   ```bash
   git checkout -b feat/your-feature-name
   ```

3. Install development dependencies:

   ```bash
   npm install
   ```

4. Run the test suite and ensure everything passes:

   ```bash
   npm test
   ```

5. Add or update documentation as needed.
6. Commit your changes with a clear commit message.
7. Push to your fork and open a **Pull Request** against `main`.

### Code Style

- Use **Prettier** (already configured) – run `npm run format`.
- Lint with **ESLint** – `npm run lint`.
- Write **unit tests** for new functionality (Jest is used).

### Release Process

Maintainers will:

1. Bump the version following [SemVer](https://semver.org/).
2. Generate a changelog entry (`npm run changelog`).
3. Publish to npm (`npm publish`).

---

## License

`guard-core` is licensed under the **MIT License**.

```
MIT License

Copyright (c) 2026 Samy Alderson

Permission is hereby granted, free of charge, to any person obtaining a copy...
```

Full license text is available in the [LICENSE](https://github.com/samyalderson/guard-core/blob/main/LICENSE) file.

---

## Support & Contact

- **Issues** – Open a ticket on GitHub: https://github.com/samyalderson/guard-core/issues
- **Discussions** – Join the community at https://github.com/samyalderson/guard-core/discussions
- **Email** – samy@alderson.dev

Happy guarding! 🚀