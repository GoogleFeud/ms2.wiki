The MS2 syntax is **pretty** similar to javascript, but there are a few differences, missing features, and some nice additions.

# Table Of Contents

- [Literals](https://github.com/GoogleFeud/ms2/wiki/MS2-syntax#literals)
    - [Comments](https://github.com/GoogleFeud/ms2/wiki/MS2-syntax#comments)
    - [Meta](https://github.com/GoogleFeud/ms2/wiki/MS2-syntax#meta-tags)
    - [Numbers](https://github.com/GoogleFeud/ms2/wiki/MS2-syntax#numbers)
    - [Boolean](https://github.com/GoogleFeud/ms2/wiki/MS2-syntax#boolean)
    - [Strings](https://github.com/GoogleFeud/ms2/wiki/MS2-syntax#strings)
    - [Null](https://github.com/GoogleFeud/ms2/wiki/MS2-syntax#null)
    - [Arrays](https://github.com/GoogleFeud/ms2/wiki/MS2-syntax#arrays)
    - [Structures / Objects](https://github.com/GoogleFeud/ms2/wiki/MS2-syntax#objects--structs)
    - [Functions](https://github.com/GoogleFeud/ms2/wiki/MS2-syntax#functions)
- [Expressions](https://github.com/GoogleFeud/ms2/wiki/MS2-syntax#expressions)
    - [Assignment](https://github.com/GoogleFeud/ms2/wiki/MS2-syntax#assignment)
    - [Comparison](https://github.com/GoogleFeud/ms2/wiki/MS2-syntax#comparison)
    - [And / Or](https://github.com/GoogleFeud/ms2/wiki/MS2-syntax#and)
    - [Ternery](https://github.com/GoogleFeud/ms2/wiki/MS2-syntax#ternery)
    - [Not](https://github.com/GoogleFeud/ms2/wiki/MS2-syntax#not)
    - [Call](https://github.com/GoogleFeud/ms2/wiki/MS2-syntax#call)
    - [Call Pipeline](https://github.com/GoogleFeud/ms2/wiki/MS2-syntax#call-pipeline)
    - [Property Access](https://github.com/GoogleFeud/ms2/wiki/MS2-syntax#property-access)
- [Statements](https://github.com/GoogleFeud/ms2/wiki/MS2-syntax#statements)
    - [Declaration](https://github.com/GoogleFeud/ms2/wiki/MS2-syntax#declaration)
    - [If](https://github.com/GoogleFeud/ms2/wiki/MS2-syntax#if)
    - [Loop](https://github.com/GoogleFeud/ms2/wiki/MS2-syntax#loop)
    - [Export](https://github.com/GoogleFeud/ms2/wiki/MS2-syntax#export)

## Literals

### Comments

Inline:

```
// Comment...
```

Multiline:

```
/* Comment
Comment */
```

### Meta tags

Meta tags don't get compiled to bytecode, they get returned by the `parse` function. The meta tag value can be a raw literal - `string`, `number`, `boolean`, or `null`.

```js
meta name = "something"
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

### Objects / Structs

Declaring a structure:
```js
struct Person {
    name,
    age = 18, // Default values
    skills? // Nullable
}
```

Instantiating a structure:
```
const me = Person{name: "GoogleFeud"};
print(me); // {name: "GoogleFeud", age: 18}
```

Once a structure field has a default value, it's type cannot change.

**Why strucutres?**    
Structures are the best way to guarantee type safety while also doing it implicitly.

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

### Property access

The `[]` notation **CANNOT** be used on objects!

```
const obj = X{a: 1, b: 2, c: 3};
obj.a;
const arr = [1, 2, 3, 4, 5];
arr[4];
```

**Optional chaining:**

```
const obj = X{a: { b: { c: null } } };
obj.a?.b?.c?.d;
```

## Statements

### Declaration

```js
let name = "value";
const constantName = 3.14;
```

Once a let variable is declared with an initializor, it's type cannot be changed after assignment.

### If

```js
if (expression) {

} else if (expression) {

} else {

}
```

### Loop

```
loop(check) {
 // Loop through an iterator
}
```

```
loop(check; after) {
   // code
}  
```

```
loop(init; check; after) {
   // code
} 
```

```
loop {
  // Infinite loop
}
```

### Export

```js
const something = 5;
export something;
```