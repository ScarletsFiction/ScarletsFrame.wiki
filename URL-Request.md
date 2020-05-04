This feature will help load/obtain data from the server via HTTP request.

```js
sf.request(method, url, data, options, callback);

// Parameter 3,4,5 are optional
// And you can pass the callback from parameter 3 or 4 too
sf.request('GET', 'http://example.com', function(data, statusCode){
  // ...
});
```

|parameter|required|description|
|---|---|---|
|method|yes|This HTTP method must be specified with uppercase character like `GET`,`POST`,`DELETE`|
|url|yes|Target HTTP URL|
|data|-|Data to be sent to the server, can be an `Object` or `FormData`|
|options|-|Will be explained below|
|callback|-|Success callback when the request completed without error|

The available options are:
```js
options = {
   sendType:'JSON',    // Send data with application/json Content-Type
   receiveType:'JSON', // Automatically parse server response with JSON.parse
   beforeOpen:function(xhr){
      // Callback before XMLHttpRequest is being opened
   },
   beforeSend:function(xhr){
      // Callback before XMLHttpRequest is being sent
   }
}
```

After you call `sf.request`, it will return `XMLHttpRequest` with additional function for you to add more callback.
```js
sf.request('GET', 'http://example.com')
  .done(function(data, statusCode){
    // Callback when request success without error
  })
  .fail(function(statusCode, data){
    // Callback when request have an error like request rejected or JSON parse error
  })
  .always(function(statusCode){
    // Callback after .done() and .fail() have been called
  })
  .progress(function(ev){
    // Callback when download progress is running
    console.log(ev.loaded, ev.total);
  })
  .uploadProgress(function(ev){
    // Callback when upload progress is running
    console.log(ev.loaded, ev.total);
  });
```

To abort a request you can use `.abort()`.
```js
var xhr = sf.request('GET', 'http://example.com');
xhr.abort();
```

Similar to ajax, this framework give you some shortcut on `sf.dom`.

```js
$ = sf.dom;

$.get(url, data, options, callback);
$.post(url, data, options, callback);
$.getJSON(url, data, options, callback);
$.postJSON(url, data, options, callback);
```

The `data, options, callback` parameter are optional too, and these function will return `XMLHttpRequest` with additional function for adding a callback just like `sf.request`.