Loaded language are exposed to `sf.lang.list`, and you can explore it from the browser's console.
```js
console.log( sf.lang.list );
```

## Language Interpolation
The interpolate-able is language string "with {this} curly bracket".

#### Use interpolation with object
```js
sf.lang.get('my.name', {name:"Alex"}); // My Name is Alex
```

#### Default interpolation
When you implement this, it's value will be used for interpolate on related language path.
```js
sf.lang.interpolate = {
    name:"Lusia",
    timestamp:Date.now,
    ...
};

sf.lang.get('my.name'); // My Name is Lusia
```

#### Use callback for waiting response from the server side
```js
sf.lang.get('my.name', /* {..interpolate data..}, */function(text){
     text; // My Name is someone
});
```

#### Get multiple path at once
```js
sf.lang.get(['date', 'my.name'], /* {...}, */, function(values){
    /* values = {
        'date': '7 January',
        'my.name': 'My Name is Lusia'
    }*/
});

// You can also do this without callback
var values = sf.lang.get(['date', 'my.name']);
```

#### Directly assign to object
```js
var obj = {
    /* maybe model/component scope? */
   key: "Waiting..."
};

sf.lang.assign(obj, {
    key:'language.path.here'
}, /* {interpolation data} */);
```
