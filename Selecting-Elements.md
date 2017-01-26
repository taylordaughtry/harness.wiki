Selecting with Harness is much the same as selecting with any other framework: `$([criteria]);` will select nodes matching your criteria. Because Harness internally uses [QuerySelectorAll](http://caniuse.com/#search=queryselectorall) for selection, you can pass any valid CSS selector.

Here are a few examples:

```js
$('a') // Gives you a nodeList of all paragraphs
$('#sample-id').enable();
$('[attribute-selector*="selection"]');
```

This is the basis of any javascript framework. Chaining off these selections is where the magic happens! [Here's the reference](#) for what's possible for DOM manipulation once you've selected something.