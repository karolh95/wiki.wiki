# Type Guard in TypeScript
> A type guard is some expression that performs a runtime check that guarantees the type in some scope.

> To define a type guard, we simply need to define a function whose return type is a type predicate

Define generic type for type guard:
```typescript
type Guard<T extends any> = (value: any | undefined) => value is T;
```

# Implementation

## Define simple enum:
```typescript
enum MyEnum {
  A = 'a',
  B = 'b',
  C = 'c',
}
```

## Define Enum type:
```typescript
type Enum<T> = Record<string, T>;
```

## Create **enumTypeGuard** factory:
```typescript
function enumTypeGuard<T extends any>(
  obj: Enum<T>,
): Guard<T> {
  const values = Object.values(obj);

  return (value): value is T => {
    if (value == undefined) return false;

    return values.includes(value);
  };
}
```

## Usage

```typescript
const isMyEnum = enumTypeGuard(MyEnum);

function someFunction(value: any): MyEnum {
  if(isMyEnum(value)) {
    return value;
  } else {
    return MyEnum.A;
  }
}

```
