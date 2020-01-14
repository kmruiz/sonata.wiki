Sonata is a statically compiled language that generates JavaScript code. It is designed to empower good design practices and to ease the burden of writing concurrent applications.

Sonata has been inspired by Scala, Ponylang and JavaScript.

Sonata is expected to be easy to use and learn, there are few keywords and constructs, but they have been designed to be versatile and composable together.

Sonata is both an object oriented and a functional language, and opinionated, providing a baseline of best practices that can be easily iterated for teams.

## Hello World

We just need to give you the hello world example, for this introduction to be complete.

```
; Requires the functions and objects that are part of the std.io module, bundled with the compiler.
requires std.io
; Comments start with a ';' and span until the end of line
; This calls the println function, bundled in the std.io module.
; Strings are wrapped in simple quotes, and it's the only way to write strings.
println('Hello World!')
```