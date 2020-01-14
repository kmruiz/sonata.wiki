In Sonata we don't have variables, they are constants and can not be mutated. This complicates having mutable state that is hard to reason about.

Constants are defined with the `let`, keyword, which is really important in Sonata because it will be used also for defining functions. Now, let's stick with constants. A constant has the following format:

```
let myConst[: type] = value
```

For example, if we want to define a number, we would do:

```
let meaningOfLife: number = 42
```

Typing in Sonata is optional, if the compiler is not able to infer the type, it will fail (*right now it fallbacks to the `any` type*).

```
let meaningOfLife = 42
```