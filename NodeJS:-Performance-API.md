```typescript
export function performanceMeasured<
  T,
  Target extends { new (...args: any[]): T },
>(target: Target) {
  const keys = new Set<string>();

  for (
    let prototype = target.prototype;
    prototype != undefined;
    prototype = Object.getPrototypeOf(prototype)
  ) {
    if (prototype.constructor.name == Object.name) break;

    for (const key of Object.getOwnPropertyNames(prototype)) {
      if (keys.has(key)) continue;

      const method = prototype[key];
      if (typeof method != 'function') continue;

      keys.add(key);

      Object.defineProperty(prototype, key, {
        value: function (this, ...args: any[]) {
          performance.mark(`${key}#start`);
          const result = method.apply(this, args);
          performance.mark(`${key}#finish`);
          performance.measure(key, `${key}#start`, `${key}#finish`);
          return result;
        },
      });
    }
  }

  return target;
}
```