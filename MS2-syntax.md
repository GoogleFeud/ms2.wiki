The MS2 syntax is **pretty** similar to javascript, but there are a few differences, missing features, and nice additions.

# Table Of Contents

- [Literals](https://github.com/GoogleFeud/ms2/wiki/MS2-syntax#literals)
    - [Comments](https://github.com/GoogleFeud/ms2/wiki/MS2-syntax#comments)
    - [Meta](https://github.com/GoogleFeud/ms2/wiki/MS2-syntax#meta-tags)
    - [Numbers](https://github.com/GoogleFeud/ms2/wiki/MS2-syntax#numbers)
    - [Boolean](https://github.com/GoogleFeud/ms2/wiki/MS2-syntax#boolean)
    - [Strings](https://github.com/GoogleFeud/ms2/wiki/MS2-syntax#strings)
    - [Null](https://github.com/GoogleFeud/ms2/wiki/MS2-syntax#null)
    - [Arrays](https://github.com/GoogleFeud/ms2/wiki/MS2-syntax#arrays)
    - [Objects](https://github.com/GoogleFeud/ms2/wiki/MS2-syntax#objects)
    - [Functions](https://github.com/GoogleFeud/ms2/wiki/MS2-syntax#functions)
- [Expressions](https://github.com/GoogleFeud/ms2/wiki/MS2-syntax#expressions)
    - [Assignment](https://github.com/GoogleFeud/ms2/wiki/MS2-syntax#assignment)
    - [Comparison](https://github.com/GoogleFeud/ms2/wiki/MS2-syntax#comparison)
    - [And / Or](https://github.com/GoogleFeud/ms2/wiki/MS2-syntax#and)
    - [Ternery](https://github.com/GoogleFeud/ms2/wiki/MS2-syntax#ternery)
    - [Not](https://github.com/GoogleFeud/ms2/wiki/MS2-syntax#not)
    - [Call](https://github.com/GoogleFeud/ms2/wiki/MS2-syntax#call)
    - [Call Pipeline](https://github.com/GoogleFeud/ms2/wiki/MS2-syntax#call-pipeline)


## Literals

### Comments

There are only inline comments.

```
// Comment...
```

### Meta tags

Meta tags don't get compiled to bytecode, they get returned by the `parse` function. The meta tag value can be a raw literal - `string`, `number`, `boolean`, `null`, `array` (of raw literals) or an `object` (of raw literals)

```js
#name "something"
```

### Numbers

```js
1
3.14
200_000 // 200 000
```

### Boolean

```js
true
false
```

### Strings

Strings literals only work with double quotes. You can use variables inside strings by placing a `$` before the variable name.

```js
"Hello, World!"
"Thank you, $variable"
```

### Null

There is no `undefined` in MS2. 

```js
null
```

### Arrays

```js
[1, 2, null, true, "Hello!"]
```

### Objects

```js
{
a: 1,
b: 2,
c: null
}
```

### Functions

This is the only way to define functions. Functions are treated as first-class citizens, they can be assigned to variables and passed as arguments. 
```js
(a, b) => {
  return a + b;
}
```
Functions can also have only one expression as their body:
```js
(a, b) => a + b;
```

## Expressions

### Assignment

Returns the value. This also accounts for `+=`, `-=`, `*=` and `/=`.

```js
variableName = "value";
```

### Comparison

Same for `>`, `<`, `>=`, `<=`, `!=`. Unlike javascript, there's only strict comparison, which means `1 == "1"` will yield `false`.

```js
variableName == "something"
```

### And

Same for `||`. `&&` returns the second one if both are true, and `||` will return the second one if the first one is falsey.

```js
variable1 && variable
```

### Ternery

```
a > b ?? ifTrue:ifFalse 
```

### Not

```!value```

### Call

```js
func(arg1, arg2, arg3);
```

### Call pipeline

```
expression |> function |> function1 |> ...
```

