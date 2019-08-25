## What we need

A container that can contains
* Service
* Repository
* UseCase
* Environment Variables


Also, we need the container to have these abilities:
1. register a new dependency
2. get the dependency
3. decide which dependency to use depending on the environment (ex: `dev`, `test`, `stage`, `production`)



## Candidates

Refer to [npm packages for di container comparison](https://www.npmtrends.com/awilix-vs-bottlejs-vs-inversify-vs-jimple-vs-node-dependency-injection)

* awilix
* bottlejs
* inversify
