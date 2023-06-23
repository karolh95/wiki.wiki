# NestJS
## MetaData - `injection.metadata.ts`
### MetaData key

```typescript
const INJECTION_IDS = 'injection:ids';
```

### Set MetaData function

```typescript
export function SetInjectionIds(target: any, ids: string[]) {
  Reflect.defineMetadata(INJECTION_IDS, ids, target);
}
```

### Get MetaData function


```typescript
export function GetInjectionIds(target: any): string[] {
  return Reflect.getMetadata(INJECTION_IDS, target);
}
```

## Injection Token - `get-injection-token.ts`

### Get injection token function

```typescript
const INJECTION_TOKEN_PREFIX = 'CustomInjectionToken';

export function getInjectionToken(id: string) {
  return `${INJECTION_TOKEN_PREFIX}::${id}`;
}
```
