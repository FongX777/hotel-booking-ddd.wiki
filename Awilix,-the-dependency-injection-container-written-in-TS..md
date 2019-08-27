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