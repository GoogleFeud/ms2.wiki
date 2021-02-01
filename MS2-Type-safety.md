MS2 is a type-safe programming language, but it's type safety features are **hidden**. That means you cannot add variables of different types and get weird results like in javascript, or even worse - errors.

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
        someHook: {type: FUNCTION, returns: BOOLEAN, params: [STRING, NUMBER], required: false}
} 
}
});
```
