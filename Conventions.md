 
## Directory Structure

```
`src/main/java
├── server
│   └── ... (java files)
├── usecase
│   ├── OneUseCase.java
│   ├── AnotherUseCase.java
│   └── YetAnotherUseCase.java
├── domain
│   ├── model
│   │   ├── model1
│   │   │   └── index.ts
│   │   └── model2
│   │       └── index.ts
│   └── service
│       └── service1
└── infrastructure
    ├── persistence
    │   └── ... (java files)
    ├── logging
    │   └── ... (java files)
    └── httpclient
        └── ... (java files)`
```

### Resources

* [Domain Driven Design and package organization](https://codeforfunandmoney.wordpress.com/2016/07/13/domain-driven-design-and-package-organization/)

## File Naming

The final decision is
* file name: kebab Case

From Airbnb JS styles:
* [23.6 A base filename should exactly match the name of its default export.](https://github.com/airbnb/javascript#naming--filename-matches-export)
* [23.7 Use camelCase when you export-default a function. Your filename should be identical to your function’s name.](https://github.com/airbnb/javascript#naming--camelCase-default-export)
* [23.8 Use PascalCase when you export a constructor / class / singleton / function library / bare object.](https://github.com/airbnb/javascript#naming--PascalCase-singleton)

From [typescript-book](https://github.com/basarat/typescript-book/blob/master/docs/styleguide/styleguide.md)
* Name files with camelCase. E.g. accordian.tsx, myControl.tsx, utils.ts, map.ts etc. (Reason: Conventional across many JS teams.)

From [Folder and file structure for the test project](https://subscription.packtpub.com/book/application_development/9781787280038/7/ch07lvl1sec50/folder-and-file-structure-for-the-test-project)
![img](https://static.packt-cdn.com/products/9781787280038/graphics/8db28d0e-565c-4ed9-91cf-73411a0d403c.png)


https://github.com/microsoft/vscode
https://github.com/ant-design/ant-design/tree/master/components/button
https://github.com/microsoft/web-build-tools
https://github.com/typeorm/typeorm/blob/master/src/common/ObjectLiteral.ts

### Resources

* https://shunnien.github.io/2017/06/07/naming-conventions/



## Style Guide


