## Reference: [Awilix](https://github.com/jeffijoe/awilix)
## 1. Installation
`npm install awilix --save`
## 2. Usage
* Create a container (PROXY or CLASSIC mode)
* Register some modules in it (asFunction, asValue, asClass)
* Resolve and use

### step 1
> ./src/booking/di-container/repository/hotelier/memory-repository.ts

```typescript
// import your target class
import { MemeryHotelierRepository } from '../../../adapter/repository/hotelier/memory-repository';
 
// import awilix
const awilix = require('awilix');

// create container with Proxy mode
const container = awilix.createContainer({
  injectionMode: awilix.InjectionMode.Proxy
})

// register your target class
container.register({
  memoryHotelierRepository: awilix.asClass(MemeryHotelierRepository)
})

// export your container
export { container };
```
### step 2
> ./src/booking/usecase/hotelier/\_\_tests__/login.spec.ts

```typescript
// import your container
import { container } from '../../../di-container/repository/hotelier/memory-repository';

// resolve and get your class instance
const repo = container.resolve('memoryHotelierRepository');

```

## 3. Injection Mode (PROXY & CLASSIC)
register時要不要把參數帶到進去，還是當成一般的object

```InjectionMode.PROXY (default):```Injects a proxy to functions/constructors which looks like a regular object.

``` InjectionMode.CLASSIC:```Parses the function/constructor parameters, and matches them with registrations in the container. __Don't use this if you minify your code!__

## 4. LifeTime Management 
控制被registered的modules中，是建新的 or 若同container則共用 or 全部共用

```Lifetime.TRANSIENT:```This is the default. The registration is resolved every time it is needed. This means if you resolve a class more than once, you will get back a new instance every time.

``` Lifetime.SCOPED:```The registration is scoped to the container - that means that the resolved value will be reused when resolved from the same scope (or a child scope).

``` Lifetime.SINGLETON:```The registration is always reused no matter what - that means that the resolved value is cached in the root container.

## 5. Disposing
像connection pools 的東西可以被釋放

```
import { createContainer, asClass } from 'awilix'
import pg from 'pg'

class TodoStore {
  constructor({ pool }) {
    this.pool = pool
  }

  async getTodos() {
    const result = await this.pool.query('SELECT * FROM todos')
    return result.rows
  }
}

function configureContainer() {
  return container.register({
    todoStore: asClass(TodoStore),
    pool: asFunction(() => new pg.Pool())
      // Disposables must be either `scoped` or `singleton`.
      .singleton()
      // This is called when the pool is going to be disposed.
      // If it returns a Promise, it will be awaited by `dispose`.
      .disposer(pool => pool.end())
  })
}

const container = configureContainer()
const todoStore = container.resolve('todoStore')

// Later...
container.dispose().then(() => {
  console.log('Container has been disposed!')
})
```