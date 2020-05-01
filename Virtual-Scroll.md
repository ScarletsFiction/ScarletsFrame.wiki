This feature will significantly reduce rendering time of your large list, and improve overall performance of your application. If you have no idea, you can try [this example](https://playcode.io/224164?tabs=model.js&output).

To activate virtual scroll mode on your list of element. You need to add `sf-virtual-list` on the parent element. But if you have dynamic/different row height, then you also need to add `sf-list-dynamic`.
If you think you need to update the content on the bottom more early, you could reduce the bottom scroll bounding with `scroll-reduce-floor="112"` in pixels.

```js
sf.model('example', function(self){
    self.list = [{text:'Hello'}, {text:'world'}, ...];
});
```
```html
<ul class='sf-virtual-list sf-list-dynamic'>
    <li sf-repeat-this="x in list">
        <label>{{x.text}</label>
    </li>
</ul>
```

This feature can also be combined with [scrollbar library](https://github.com/Grsmto/simplebar).

## Available method for virtual scrolling
Virtual Scroll enabled list will have `$virtual` on the array. With above example you can access it with `self.list.$virtual`.

|function|arguments|description|
|---|---|---|
|scrollTo|(index)|Instantly scroll to element on that index|
|refresh|()|Recalculate scroll bounding|
|offsetTo|(index)|Get an offset that can be used for `scrollTop`. Only available on static element height|

<!--
### Obtain all DOM elements
Elements on the virtual DOM will be combined with visible DOM element and return array of element that have the same index with the actual data.
```js
// This will return the parent of the list element
var elements = test.list1.$virtual.elements();

var $elem = $(elements);
$elem.find('.something');
```
-->