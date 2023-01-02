# jquery-widget
## basic-jquery-widget.tpl
```
define([
    'jquery'
], function ($) {
    'use strict';

    $.widget('{{widget_name}}', {
        /**
         * Default options
         */
        options: {

        },

        /**
         * Creates and initializes widget
         * @private
         */
        _create: function() {

        },
    });

    return $.{{widget_name}};
})

```