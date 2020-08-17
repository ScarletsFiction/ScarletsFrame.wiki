This feature is similar to jQuery, built for performance, minimal size, and internal framework feature. If you want to use bootstrap script then you need to use bootstrap-native.

## Polyfill
jQuery may have different API for different version, so you need to polyfill some of them with similar technique to let you feels like at home.

```js
var jQuery = $ = sf.dom;
$.extend = Object.assign;
$.isFunction = function(t){return t && t.constructor === Function};
$.isPlainObject = function(obj){return obj && obj.constructor === Object};
$.fn.bind = $.fn.on;
$.fn.unbind = $.fn.off;
$.fn.one = $.fn.once;
$.fn.outerHeight = function(){return this[0].offsetHeight};
$.fn.each = function(callback){
    Array.prototype.forEach.call(this, callback);
};
```

#### Callback when website's completed
To call a function when the websites's ready you can use similar technique too. Below will being called after `sf.loader` was finished loading and you can access all of your model/component.
```js
$(function(){
    // Called when loading completed...
});
```

#### Callback when website's loaded
This will called once the document body was parsed, script on head was loaded by the browser, and before `$(func)` is called. It's located as a callback on `sf.loader`. 

```js
sf.loader.domReady(function(){
    // DOM Ready..
    $('head title').text('hello world');
});
```

#### Callback when DOM tree's accessible
Well, we don't need to reinvent the wheel because the browser already have this feature.<br>
If you read from upside to down, actually the call priority is from here to the [top](#callback-when-websites-loaded) xD

```js
$(document).once('load', function(){
    // Do stuff here...
});
```

## Call animation with keyframe name
`sf.dom` also has `animateKey` for trigger your CSS animation keyframe.

```js
$('.element').animateKey(name, duration, callback);
```

The `duration` is in seconds (numeric) and also can be the `callback` if you passed a function. `duration` can also being passed with object of:

| key | description |
|---|---|
| duration | The overall animation duration (seconds) |
| delay | Delay before starting the animation (seconds) |
| ease | [Animation playing speed variation](https://developer.mozilla.org/en-US/docs/Web/CSS/animation-timing-function) |
| fill | [Set initial style before animating](https://developer.mozilla.org/en-US/docs/Web/CSS/animation-fill-mode) |
| visible | Does the element should be visible before animation start? |
| iteration | [Number of times for the animation cycles](https://developer.mozilla.org/en-US/docs/Web/CSS/animation-iteration-count) |
| direction | [Set the animation to play backward or forward](https://developer.mozilla.org/en-US/docs/Web/CSS/animation-direction) |

## Note
If you're using `sf.model` or `sf.component` then you will always find `$el` on that scope and you can just call it like you're using `$(...)`.

```js
sf.model('myModel', function(self){
    self.init = function(){
        self.$el('div#delete').remove();
        // and also
        self.$el[0].textContent = 'Change text content of a element';
    }
});
```

When you're using component, `self.$el` will only have single element. But when you're using model, it may contain every element that using that model.

You can read jQuery's [cheatsheet](https://htmlcheatsheet.com/jquery/) for using this, but `sf.dom` may not support some feature yet.