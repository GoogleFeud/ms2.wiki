The MS2 syntax is **pretty** similar to javascript, but there are a few differences, missing features, and nice additions.

# Table Of Contents


## Literals

### Comments

There are only inline comments.

```
// Comment...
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
```
(a, b) => {
  return a + b;
}
```
