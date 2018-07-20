# 🎉 Welcome to Leverage v3.0.0! 🎉

This version contains breaking API changes as well as a few other improvements. Here is a comprehensive guide on what to change in order to upgrade. If anything is missing, please [file an issue](https://github.com/jakehamilton/leverage/issues/new).

## Interface Simplification

The TypeScript interface definitions for units have been renamed and simplified, here is a mapping from the old names to the new ones:

+ `LeverageUnit` -> `Unit`
+ `LeverageConfig` -> `Config`
+ `LeverageInstance` -> `Instance`
+ `LeverageConfigInstanceWithDependencies` -> `ConfigInstance`
+ `PluginInstanceWithDependencies` -> `PluginInstance`
+ `ServiceInstanceWithDependencies` -> `ServiceInstance`
+ `ComponentInstanceWithDependencies` -> `ComponentInstance`
+ `MiddlewareInstanceWithDependencies` -> `MiddlewareInstance`
+ `PluginConfigWithDependencies` -> `PluginConfigInstance`
+ `ServiceConfigWithDependencies` -> `ServiceConfigInstance`
+ `ComponentConfigWithDependencies` -> `ComponentConfigInstance`
+ `MiddlewareConfigWithDependencies` -> `MiddlewareConfigInstance`

## Unit Configs Are Optional!

Finally! You no longer have to supply a `config` property on your units!

### Example

v2
```typescript
{
  config: {
    type: '...'
  }
}
```

v3
```typescript
{
  type: '...'
}
```

## Component Type

The component type has been moved from `component.config.type` to `component.type`.

### Example

v2
```typescript
{
  config: {
    type: '...'
  }
}
```

v3
```typescript
{
  type: '...'
}
```

## Plugin Type

The plugin type has been moved from `plugin.config.type` to `plugin.type`.

### Example

v2
```typescript
{
  config: {
    type: '...'
  }
}
```

v3
```typescript
{
  type: '...'
}
```

## Middleware Type

The middleware type has been moved from `middleware.config.type` to `middleware.type`.

### Example

v2
```typescript
{
  config: {
    type: '...'
  }
}
```

v3
```typescript
{
  type: '...'
}
```

## Service Name

The service name has been moved from `service.config.name` to `service.name`.

### Example

v2
```typescript
{
  config: {
    name: '...'
  }
}
```

v3
```typescript
{
  name: '...'
}
```

## Decorators

The decorator pattern has been removed and replaced with a class that can be instantiated or extended for each unit.

### Example (this is the same for all units)

v2
```typescript
import { Component } from '@leverage/core';

@Component
class C {}
```

v3
```typescript
import { Component } from '@leverage/core';

class C extends Component {}
```