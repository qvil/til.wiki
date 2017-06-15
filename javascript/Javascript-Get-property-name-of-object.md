# Javascript Get property name of object

```js
for (var key in obj) {
   console.log(' name=' + key + ' value=' + obj[key]);

   // do some more stuff with obj[key]
}
```

```js
Object.getOwnPropertyNames ( obj )
```

```js
Object.keys( obj )
```

```js
Object.keys(obj).forEach(function (key) {
      console.log( key , obj[key] );
});
```



## 참고

- [Stack over flow](https://stackoverflow.com/questions/1876485/how-to-iterate-through-property-names-of-javascript-object)