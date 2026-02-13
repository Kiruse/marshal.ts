# AGENTS.md

## Project Overview

`@kiruse/marshal` is an extensible marshalling/unmarshalling layer for I/O operations. It converts runtime objects to JSON-compatible POJOs and back.

## Build, Lint, and Test Commands

```bash
# Build the project (outputs to index.js)
npm run build
# or
tsc -p tsconfig.build.json

# Run tests
npm test
# or
bun test

# Run a single test (using Bun's filter flag)
bun test --filter "test name"
# or
bun test index.test.ts

# Type checking (strict mode enabled)
npx tsc --noEmit
```

## Code Style Guidelines

### General

- Use TypeScript with `strict: true` enabled
- Target ES2020, use CommonJS modules
- No linting tools currently configured (no ESLint, Prettier, etc.)
- Use 2 spaces for indentation

### Imports and Exports

- Use named exports exclusively
- Group imports: external libraries first, then internal imports
- Use absolute imports from package name in published code:
  ```typescript
  import { marshal, unmarshal } from '@kiruse/marshal';
  ```
- For local development/testing, use relative imports:
  ```typescript
  import { marshal, unmarshal } from './index';
  ```

### Type Definitions

- Use `interface` for public API types (e.g., `MarshalUnit`, `MarshalResult`)
- Use `type` for unions, aliases, and function types:
  ```typescript
  export type MarshalCallback = (value: unknown, ctx: MarshalUnitContext) => MarshalResult<unknown>;
  export type MarshalResult<T> =
    | { success: true; value: T }
    | { success: false; };
  ```
- Prefix internal types with underscore if needed

### Naming Conventions

- **Types**: PascalCase (e.g., `MarshalUnit`, `MarshalResult`)
- **Functions**: camelCase (e.g., `createMarshaller`, `extendDefaultMarshaller`)
- **Variables**: camelCase
- **Constants**: camelCase or UPPER_SNAKE_CASE for true constants
- **Marshal Units**: Suffix with `MarshalUnit` (e.g., `DateMarshalUnit`, `BigintMarshalUnit`)
- **Files**: kebab-case (e.g., `index.ts`, `index.test.ts`)

### Code Patterns

#### Defining Marshal Units

Use the `defineMarshalUnit` factory function:

```typescript
export const DateMarshalUnit = defineMarshalUnit<Date>(
  (value) => value instanceof Date ? morph(value.toISOString()) : pass,
  (value) => {
    if (typeof value !== 'string') return pass;
    // ... validation logic
    return morph(date);
  }
);
```

#### Result Pattern

Use `morph` for success and `pass` for "not handled":

```typescript
// Success: value was transformed
export const morph = <T>(value: T): MarshalResult<T> => ({ success: true, value });

// Pass: this marshaller doesn't handle this value
export const pass: MarshalResult<any> = ({ success: false });
```

#### Context Usage

Marshal callbacks receive a context object with:

- `marshal(value, key)` - loopback to re-marshal values
- `unmarshal(value, key)` - loopback to re-unmarshal values
- `key` - current property key being processed (null at root)

### Error Handling

- Do NOT throw errors during normal marshalling/unmarshalling
- Use the result pattern (`morph`/`pass`) to indicate success/failure
- Validate input and return `pass` if validation fails
- Let downstream handlers process invalid data

### Testing

- Test file naming: `*.test.ts` (e.g., `index.test.ts`)
- Use Bun's test framework (`bun:test`)
- Use `describe` blocks to group related tests
- Use `expect` for assertions

Example test structure:

```typescript
import { describe, expect, test } from 'bun:test';
import { marshal, unmarshal, defineMarshalUnit, morph, pass } from './index';

describe('feature name', () => {
  test('should do something specific', () => {
    const result = marshal(someValue);
    expect(result).toEqual(expected);
  });
});
```

### Documentation

- Use JSDoc comments for public APIs
- Include usage examples in docstrings for complex functions
- Document the `generic` flag behavior for marshal units

### Common Patterns

#### Extending Default Marshaller

```typescript
const { marshal, unmarshal } = extendDefaultMarshaller([
  defineMarshalUnit(/* ... */),
]);
```

#### Combining Marshallers

```typescript
const combined = combineMarshallers(customMarshaller, defaultMarshaller);
```

#### Adding Finalizers

```typescript
const finalized = addMarshallerFinalizer(marshaller, (value) => {
  // Post-process unmarshalled value
  return value;
});
```
