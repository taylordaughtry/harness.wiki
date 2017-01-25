If you've used jQuery, Harness will seem somewhat similar. However, Harness will encourage you to use vanilla JS where possible by returning the actual nodes of whatever you're working with. This is intentional to keep you as close to vanilla JS as possible.

Harness came about as a realization that many developers I meet have 'taught' themselves into a dependence on jQuery to do anything with Javascript. **If all you have is a hammer, everything looks like a nail.**

### Harness Prefers Native Javascript
Harness seeks to 'force' users into using the easier parts of native javascript, while abstracting some of the not-so-friendly aspects of it.

Things like sending an AJAX request take a bit more work than most jQuery developers realize, so it's abstracted in Harness.

However, understanding that all the `node` elements you're selecting off the DOM have properties, and those properties vary depending on what element you're retrieving *should be basic knowledge*, but this knowledge is lacking in many of those people that use jQuery.

It's my hope that using Harness will get you more comfortable with native javascript, and one the right path towards becoming a better developer.