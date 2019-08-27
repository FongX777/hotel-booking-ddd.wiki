## Reference: [Awilix](https://github.com/jeffijoe/awilix)
## 1. Installation
`npm install awilix --save`
## 2. Usage
* Create a container (PROXY or CLASSIC mode)
* Register some modules in it (asFunction, asValue, asClass)
* Resolve and use
> src/booking/di-container/repository/hotelier/memory-repository.ts
`
//target class
import { MemeryHotelierRepository } from '../../../adapter/repository/hotelier/memory-repository'; 
//import awilix
const awilix = require('awilix');
const container = awilix.createContainer({
  injectionMode: awilix.InjectionMode.Proxy
})
container.register({
  memoryHotelierRepository: awilix.asClass(MemeryHotelierRepository)
})
export { container };
`
