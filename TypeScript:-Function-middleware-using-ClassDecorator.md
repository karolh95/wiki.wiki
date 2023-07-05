Example class

```typescript
class MyClass {
  constructor(protected someValue: string) {}

  public build(someArgument: number) {
    console.log('Build...');
    // some logic
  }
}
```

Type for middleware

```typescript
type Build = typeof MyClass.prototype.build;
type BuildArgs = Parameters<Build>;
```

Middleware

```typescript
function preBuild(this: MyClass, ...args: BuildArgs) {
  console.log('Pre build');
  console.log(JSON.stringify(args));
  console.log(this.someValue);
}
```

Decorator

```typescript
function PreBuild(preBuildFn: Build): ClassDecorator {
  return (target) => {
    const build: Build = target.prototype.build;
    function buildFn(this: MyClass, ...args: BuildArgs) {
      preBuildFn.apply(this, args);
      build.apply(this, args);
    }

    Object.defineProperty(target.prototype, 'build', { value: buildFn })
  };
}
```

Apply decorator
```typescript
@PreBuild(preBuild)
class MyClass {
...
}
```

Example:
```typescript
const myObject = new MyClass('a');
myObject.build(10);
```

Output:
```console
"Pre build"
"[10]"
"a"
"Build..."
```