MS2 is a type-safe programming language, but it's type safety features are **hidden**. That means that the end-user does not manually specify the type of variables, parameters or return types. Those are all handled under the hood.


## Import types

You should always provide typings to the objects you import. For example:

```js
const Evaler = new MS2({
   typings: {
     imports: {
      player: { type: OBJECT, properties: { name: STRING, id: NUMBER } },
      someArr: { type: ARRAY, of: [STRING, NUMBER], readonly: true }
} 
}
});
``` 

## Export types

Same for the export types. In order to make sure you are getting all the exports you need, specify them:

```js
const Evaler = new MS2({
   typings: {
     exports: {
        name: STRING,
        someHook: {type: FUNCTION, returns: BOOLEAN, params: [STRING, NUMBER], allowNull: false}
} 
}
});
```

## All typings settings

- `type` - The type
- `returns` - Only applicable to functions, the return type of the function
- `params` - Only applicable to functions, the parameters of the function
- `allowNull` - If the import/export can be `null`
- `properties` - Only applicable to objects, the properties of the object
- `of` - Only applicable to arrays, the types of the values inside the array
- `readonly` - Only applicable to imported variables, if the variable can be overridden
- `locked` - Only applicable to imported objects, if any of the properties of the object can be modified
