## What we need

A lightweight container with basic abilities.

### Must Have 

A container that can contains
* Service
* Repository
* UseCase
* Environment Variables


Also, we need the container to have these abilities:
1. register a new dependency
2. get the dependency
3. decide which dependency to use depending on the environment (ex: `dev`, `test`, `stage`, `production`)

### Nice to Have

* Maintainability
* More GitHub stars
* Update frequently
* Easier to use



## Candidates

Refer to [npm packages for di container comparison](https://www.npmtrends.com/awilix-vs-bottlejs-vs-inversify-vs-jimple-vs-node-dependency-injection)

* awilix
* bottlejs
* inversify

## Final Choice

[awilix](https://github.com/jeffijoe/awilix) wins the battle for
1. more lightweight than inversify
2. better support Typescript than bottleJS
