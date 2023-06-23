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

## Injectable Token decorator
## Injectable Token options - `injectable-token.options.ts`

```typescript
export type InjectableTokenOptions = {
  ids: string[];
};
```

## Injectabla Token decorator - `injectable-token.decorator.ts`


```typescript
import { InjectableTokenOptions } from './injectable-token.options.ts';
import { SetInjectionIds } from './injection.metadata';
import { getInjectionToken } from './get-injection-token';

export function InjectableToken(options: InjectableTokenOptions): ClassDecorator {
  const { ids } = options;
  const InjectionIds = ids.map(getInjectionToken);

  return (target) => {
    SetInjectionIds(target, InjectionIds);
    return target;
  };
}
```

## Custom Provider

### Custom Provider - `custom-provider.ts`

```typescript
import { ClassProvider, Scope, Type } from '@nestjs/common';

export class CustomProvider<T> implements ClassProvider<T> {
  public readonly scope: Scope;

  private constructor(
    public readonly useClass: Type<T>,
    public readonly provide: string,
  ) {
    this.scope = Scope.TRANSIENT;
  }

  public static forClass<T>(useClass: Type<T>) {
    return (provide: string) => new this(useClass, provide);
  }
}

```

## Resolve custom provider

### Custom Provider Service - `custom-provider.service.ts`

```typescript
import { Injectable } from '@nestjs/common';
import { ModuleRef } from '@nestjs/core';
import { getInjectionToken } from './get-injection-token';

@Injectable()
export class CustomProviderService {
  constructor(private readonly ref: ModuleRef) {}

  public async getProvier(id: string): Promise<any> {
    const token = getInjectionToken(id);
    return this.tryResolveProvider(token);
  }

  private async tryResolveProvider(token: string) {
    try {
      return await this.ref.resolve(token);
    } catch (error) {
      throw new Error(`Provider for token "${token}" not found`);
    }
  }
}

```

## Custom Provider Module

### Module factory - `custom-provider.module.ts`

```typescript
import {
  ClassProvider,
  DynamicModule,
  Logger,
  Module,
  Provider,
  Type,
} from '@nestjs/common';
import { CustomProviderService } from './custom-provider.service';
import { GetInjectionIds } from './injection.metadata';
import { CustomProvider } from './custom.provider';

type CustomProviderModuleOptions = {
  providers: Array<Type>;
};

@Module({})
export class CustomProvideModule {
  private static readonly logger = new Logger(CustomProvideModule.name);

  public static register(options: CustomProviderModuleOptions): DynamicModule {
    const providers = new Array<Provider>();

    providers.push(CustomProviderService);

    options.providers.forEach((useClass) => {
      const ids = GetInjectionIds(useClass);
      if (ids == undefined) return;

      ids.map(CustomProvider.forClass(useClass)).forEach((provider) => {
        this.logger.debug(`Register provider for ${provider.provide}`);
        providers.push(provider);
      });
    });

    return {
      module: CustomProvideModule,
      global: false,
      providers,
      exports: [CustomProviderService],
    };
  }
}
```