Selecting with Harness is much the same as selecting with any other framework: `$([criteria]);` will select nodes matching your criteria. Because Harness internally uses [QuerySelectorAll](http://caniuse.com/#search=queryselectorall) for selection, you can pass any valid CSS selector.

Here are a few examples:

```js
$('a') // Gives you a nodeList of all paragraphs
$('#sample-id');
$('[attribute-selector*="selection"]');
```

### NodeLists

The goal of Harness is to get as close to native javascript without actually taking on the inconvenience of browser-workarounds. In keeping with this goal, Harness returns a `NodeList` with your selections. This is a _live_ selection, which means that any changes you make are immediately applied to the `DOM`. 

If you're familiar with native javascript, you'll also know that modifying a `NodeList` can have strange effects, particularly if you're removing or changing node locations. Harness loops through your selections _backwards_, avoiding any issues commonly related to `NodeList` selections.

### Moving Deeper

This is the basis of any javascript framework. Chaining off these selections is where the magic happens! [Here's the reference](#) for what's possible for DOM manipulation once you've selected something.