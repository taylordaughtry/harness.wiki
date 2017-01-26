Harness provides an `each` method to loop through nodes. Again, since Harness seeks to stay as close as possible to native javascript, the `el` provided to your function is the actual node, so you're free to save or modify anything that a native javascript node might have on it.

```js
var crazyElements = $('.crazy-element');

$(crazyElements).each(function(el) {
  el.className = 'cant-even';
});
```