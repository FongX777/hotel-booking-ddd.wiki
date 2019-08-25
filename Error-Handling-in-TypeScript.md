# Error Handling in TypeScript

This is a design note for handling errors in TypeScript. In this note, I would talk about some practices about error handling.

## Error Handling Methods

In the intuitive and original ways, we would consider 2 methods like `throw` an error and returning `null`.

Both methods have their pros and cons, but they are all not explicit enough for caller to handle. Therefore, we need a more explicit way to handle errors.

Recently, I happened to see some articles using the concept [monad](https://en.wikipedia.org/wiki/Monad_(functional_programming)) from functional programming. 

For example, as the snippet below:

```typescript
export type Either<L, A> = Left<L, A> | Right<L, A>;

export class Left<L, A> {
 readonly value: L;

 constructor(value: L) {
   this.value = value;
 }

 isLeft(): this is Left<L, A> {
   return true;
 }

 isRight(): this is Right<L, A> {
   return false;
 }
}

export class Right<L, A> {
 readonly value: A;

 constructor(value: A) {
   this.value = value;
 }

 isLeft(): this is Left<L, A> {
   return false;
 }

 isRight(): this is Right<L, A> {
   return true;
 }
}

export const left = <L, A>(l: L): Either<L, A> => {
 return new Left(l);
};

export const right = <L, A>(a: A): Either<L, A> => {
 return new Right<L, A>(a);
};
```




## References
* [Flexible Error Handling w/ the Result Class | Enterprise Node.js + TypeScript](https://khalilstemmler.com/articles/enterprise-typescript-nodejs/handling-errors-result-class/)
* [Functional Error Handling with Express.js and DDD | Enterprise Node.js + TypeScript](https://khalilstemmler.com/articles/enterprise-typescript-nodejs/functional-error-handling/)
* [Type-Safe Error Handling In TypeScript](https://dev.to/_gdelgado/type-safe-error-handling-in-typescript-1p4n)
* [Expressive error handling in TypeScript and benefits for domain-driven design](https://medium.com/inato/expressive-error-handling-in-typescript-and-benefits-for-domain-driven-design-70726e061c86)
* [什么是 Monad (Functional Programming)？](https://www.zhihu.com/question/19635359)