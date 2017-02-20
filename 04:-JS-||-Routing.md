Harness is unique in its implementation of Javascript Routing; few other frameworks have this feature. While relatively simple to use, the performance gains can be significant, while providing a solid foundation on which to build your site's functionality.

## How Routing Works

When a user visits a page on your site, Harness boots up and begins processing. It grabs the URL, compares it to the various segments you have set for routes, and determines if any need to be fired. If they do, it fires the `init` method of that controller object.

### Controllers

To tell Harness about a new route you'd like to declare, it's just one method:

```js
Harness.routes.make('about', {
    init: function() {
        console.log('controller fired.'); // Fired when the /about page is loaded
    }
});
```

By using objects as controllers for routes, Harness makes it easier to practice good JS development. Here's an example of a more involved controller:

```js
Harness.routes.make('contact', {
    init: function() {
        this.bindEvents();
    },

    bindEvents: function() {
        var self = this;

        $('ref:contactForm').on('submit', self.submitForm);
    },

    submitForm: function(e) {
        Harness.fetch({
            url: window.location.pathname,
            method: 'POST',
            data: $(this).serializeForm(),
            success: function(response) {
                // ...
            }
        });

        e.preventDefault();
    }
});
```
