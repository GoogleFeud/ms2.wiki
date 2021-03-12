MS2 is a type-safe programming language, but it's type safety features are **implicit**. That means that the end-user does not manually specify the type of variables, parameters or return types. Those are all handled under the hood.

## How implicit types work 

### Variables

Structure fields work in **exactly** the same way.

#### const

Here `a` is of type `number` and can never change it's value or it's type.
```js
const a = 5;
```

#### let

`a` is initially declared as a number, so it's type is locked to `number`. 
```js
let a = 5;
a = "Hello"; // Error
```

In this case `a` is **nullable**. It can be **null** or the **first value that gets assigned to it**. So `null|number` in this case.

```js
let a;
a = 5;
a = "Hello!"; // Error
```

### Arrays

Arrays can contain values of multiple types, but the type of the value at a certain index cannot change.

```js
const arr = [1, 2, "a"];
arr[0] = "Hello" // Error!
arr.push(true); // Fine!
arr[3] = 1; // Error!
arr[3] = false; // Fine!
```

### Function parameters / return values

Function parameters remain **unknown** until the function is called in the code

```js
const myFn = (a, b) => {
return a + b; // MS doesn't know a or b, and the type of the returned value
};

myFn("Hello, I'm ", 5); // MS now knows a is a string, b is a number, and the return value is a string
myFn(5, "Hello, I'm "); // Error! Args types are not compatible
```

## How to provide typings for your imports / exports

A type looks like this:
```js
{
id: number, 
extends?: number,
properties?: Record<string, Typing|number>,
parameters?: Array<Typing|number>,
returns?: Typing|number,
nullable?: boolean
}
```

## Built-in types

```
UNKNOWN: 0,
NULL: 1,
NUMBER: 2,
STRING: 3,
BOOLEAN: 4,
ARRAY: 5,
FUNCTION: 6
```


