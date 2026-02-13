# @kiruse/marshal

Extensible marshalling/unmarshalling layer for I/O operations. Converts runtime objects to JSON-compatible POJOs and back.

## Installation

```bash
npm install @kiruse/marshal
```

## Usage

### Basic Usage

```typescript
import { marshal, unmarshal } from '@kiruse/marshal';
import fs from 'fs/promises';

const data = {
  name: 'test',
  timestamp: new Date('2024-01-01'),
  count: 12345678901234567890n,
  tags: new Set(['a', 'b', 'c']),
};

// Marshal to JSON-compatible object
const marshalled = marshal(data);
// { name: 'test', timestamp: '2024-01-01T00:00:00.000Z', count: '12345678901234567890', tags: { $set: ['a', 'b', 'c'] } }

// Write to file
await fs.writeFile('data.json', JSON.stringify(marshalled));

// Read and unmarshal
const loaded = unmarshal(JSON.parse(await fs.readFile('data.json', 'utf8')));
```

### Custom Marshaller

```typescript
import { defineMarshalUnit, extendDefaultMarshaller, morph, pass } from '@kiruse/marshal';

class MyClass {
  constructor(public readonly value: string) {}
  static isMyClass(v: unknown): v is MyClass {
    return v instanceof MyClass;
  }
}

const { marshal, unmarshal } = extendDefaultMarshaller([
  defineMarshalUnit<MyClass>(
    (value) => value instanceof MyClass ? morph({ $myClass: value.value }) : pass,
    (value) => typeof value === 'object' && '$myClass' in value
      ? morph(new MyClass(value.$myClass))
      : pass,
  ),
]);

const obj = { item: new MyClass('hello') };
const restored = unmarshal(marshal(obj));
```

### Key Recasing

Convert object keys between conventions (e.g., camelCase to snake_case):

```typescript
import { createMarshaller, RecaseMarshalUnit } from '@kiruse/marshal';

const toSnake = (s: string) => s.replace(/[A-Z]/g, c => `_${c.toLowerCase()}`);
const toCamel = (s: string) => s.replace(/_([a-z])/g, (_, c) => c.toUpperCase());

const marshaller = createMarshaller([
  RecaseMarshalUnit(toSnake, toCamel),
]);

const result = marshaller.marshal({ userName: 'Alice' }); // { user_name: 'Alice' }
```

### Marshal Units

A *marshal unit* is a pair of marshal/unmarshal handlers for a specific type:

```typescript
import { defineMarshalUnit, morph, pass } from '@kiruse/marshal';

const BigintMarshalUnit = defineMarshalUnit<bigint>(
  (value) => typeof value === 'bigint' ? morph(value.toString()) : pass,
  (value) => {
    if (typeof value !== 'string' || !/^\d+$/.test(value)) return pass;
    return morph(BigInt(value));
  }
);
```

The marshal callback receives `(value, context)` where context provides:
- `marshal(value, key)` - Pass value through the marshalling pipeline
- `unmarshal(value, key)` - Pass value through the unmarshalling pipeline
- `key` - Current property key being processed

### Combining Marshallers

```typescript
import { combineMarshallers, defaultMarshaller } from '@kiruse/marshal';
import { customMarshaller } from 'some-library';

const combined = combineMarshallers(customMarshaller, defaultMarshaller);
```

### Finalizers

Add post-processing after unmarshalling:

```typescript
import { addMarshallerFinalizer, defaultMarshaller } from '@kiruse/marshal';

const withFinalizer = addMarshallerFinalizer(defaultMarshaller, (value) => {
  // Post-process unmarshalled value
  if (value && typeof value === 'object' && 'data' in value) {
    return Buffer.from(value.data, 'base64');
  }
  return value;
});
```

## Built-in Marshaller Units

- `BigintMarshalUnit` - bigint to/from string
- `DateMarshalUnit` - Date to/from ISO string
- `ArrayMarshalUnit` - Array recursive marshalling
- `ObjectMarshalUnit` - Plain object recursive marshalling
- `SetMarshalUnit` - Set to/from `{ $set: [...] }` format
- `RecaseMarshalUnit` - Key case transformation
- `ToJsonMarshalUnit` - Supports `.toJSON()` method

## License

ISC
