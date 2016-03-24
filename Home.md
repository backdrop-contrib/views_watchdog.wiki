
# Views Watchdog

Extends the Views module and allows to create custom lists of log entries.


## Features

This module provides several [fields](wiki/Fields), [filter criteria](wiki/Filter-criteria), and [sort criteria](wiki/Sort-criteria) to build custom pages, blocks, and feeds.

Allows easily to add custom CSS classes to rows.


#### How to add a CSS class to rows based on type

1. Add field _Watchdog: Type_ and exclude it from display
2. Enabled _Output this field as a CSS class_ at _Rewrite results_
3. Add the token of this field at _Row class_ in style settings, e.g. `dblog-[type]`


#### How to add a CSS class to rows based on severity level

1. Add field _Watchdog: Severity level_ and exclude it from display
2. Enabled _Output this field as a CSS class_ at _Rewrite results_
3. Add the token of this field at _Row class_ in style settings, e.g. `dblog-[severity]`


#### How to display an icon instead of text based on severity level

1. Add field _Watchdog: Severity level_
2. Enabled _Rewrite the output of this field_ at _Rewrite results_ and enter a space character
3. Add CSS class to rows based on severity level of a second field _Watchdog: Severity level_ 
4. Add CSS class name at _other_ -> _CSS class_, e.g. `admin-dblog` to display Backdrop Core icons


**Attention:**  
Icons maybe won't display in the preview, but on the page.  
Take care to use the correct tokens.  

