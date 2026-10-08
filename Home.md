# @fatdevcon/utilities Wiki

A zero-dependency TypeScript utility library for exact decimal math, `bigint`, dates, time zones, formatting, collections, validation, and async workflows.

## Installation

```bash
npm install @fatdevcon/utilities
```

## Quick example

```ts
import { summary, formatCurrency, addMonths } from "@fatdevcon/utilities";

summary(0.1, 0.2); // 0.3
formatCurrency("1234567.89", "USD");
addMonths(new Date(2026, 0, 31), 1); // 28 February 2026
```

## Official resources

- [Documentation and live playground](https://phanhoangquoctu.github.io/fatdevcon-utilities/)
- [Full API reference](https://phanhoangquoctu.github.io/fatdevcon-utilities/#api)
- [npm package](https://www.npmjs.com/package/@fatdevcon/utilities)
- [GitHub Releases](https://github.com/PhanHoangQuocTu/fatdevcon-utilities/releases)
- [Report a bug or request a feature](https://github.com/PhanHoangQuocTu/fatdevcon-utilities/issues)
- [Community Discussions](https://github.com/PhanHoangQuocTu/fatdevcon-utilities/discussions)

## Main capabilities

- Exact decimal math without floating-point surprises
- Safe `bigint` and large numeric-string calculations
- Calendar, ISO date, and IANA timezone utilities
- Locale-aware currency, number, bytes, and duration formatting
- Unicode-safe text, immutable collections, and safe object helpers
- Type guards, validation helpers, and async utilities
- ESM, CommonJS, and first-class TypeScript declarations

## Support and contribution

Use [GitHub Issues](https://github.com/PhanHoangQuocTu/fatdevcon-utilities/issues) for reproducible bugs and implementation-ready feature requests.

Use [GitHub Discussions](https://github.com/PhanHoangQuocTu/fatdevcon-utilities/discussions) for questions, ideas, feedback, and sharing projects built with the library.

For security vulnerabilities, please follow the repository's Security Policy rather than opening a public issue.