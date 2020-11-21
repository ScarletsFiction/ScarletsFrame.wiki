This feature will help you to obtaining data from the URL and also push/replace the current URL.<br>
Usually `sf.url` will be together with `sf.views` for page routing. But you can also trigger `sf.url` manually.

## Obtaining URL data
`sf.url` has some properties that would be changed everytime `sf.views` doing a page routing.

```js
/* For the example for current URL: 
   http://localhost/my/path?search=myself#myview/route1#;data:an,array
 */

// Trigger the parser manually
sf.url.parse(); // No parameter

// The properties on sf.url will automatically updated
sf.url == {
    path:   "/my/path",         // Main URL path
    routes: {myview:"/route1"}, // Hash routes
    data:   ["an", "array"],    // Data on the URL
    query:  {search:"myself"}   // GET Query data
}

// You can also pass String parameter of URL to parse
// and obtain the Object without modifying sf.url's properties
sf.url.parse("http://url/here"); // String parameter
```

## Push or Replace URL
You can freely modify the properties of `path, routes, data, query` on `sf.url`. When modifying, the URL on the browser's address will not immediately updated and you should trigger push/replace manually.

```js
/* Example of current URL: http://localhost/paths */
// sf.url.path == "/paths"

// Prepare our URL data
sf.url.path = "/new/path";
sf.url.query = {search:"myself"};

// Replace current URL
sf.url.replace();

// Or Push from the current URL
sf.url.push();
```

Using `sf.url.push` will add a new history on the browser, so user can go back to recent history with browser's back button. But using `sf.url.replace` will only replace the current URL history.

## Event Listener
You can also listen to URL changes when the URL was Replaced (with `sf.url.replace`) or Pushed (with `sf.url.push`). Usually `sf.views` will trigger this Event Listener feature automatically.

### Add listener
The available EventName: `path, query, routes, data`
The available Options: `path`

```js
/* sf.url.on(EventName, Options, Callback) */

// For example, we want to listen to GET query changes on the URL
// http://localhost/main/path?search=myself
sf.url.on('query', function(obj){
    console.log(obj.search === "myself"); // true
});

// Or with an options, to trigger the callback on specific main URL path only
sf.url.on('query', {path:'/main/path'}, function(obj){
    console.log(obj.search === "myself"); // true
});

// You can also listen to an event once
// The parameter is similar with sf.url.on(...)
sf.url.once(...);
```

### Remove Listener
To remove specific callback from the `sf.url`.

```js
sf.url.off(EventName, Callback);

// To remove all listener from an event
sf.url.off(Eventname);
```

Usually you must call this if you have registered the listener inside of `sf.component`.
```js
sf.component(..., function(My){
    var MyListener;

    // Register the event after this component was initialized
    // You can also register before initialization by put it outside
    // this function
    My.init = function(){
        sf.url.on('query', MyListener = function(){
            ...
        });
    }

    // Clear the event when this element is destroyed
    My.destroy = function(){
        sf.url.off('query', MyListener);
    }
});
```