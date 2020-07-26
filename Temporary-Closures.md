If a meeting is marked with the `TC` format then it will be excluded from results.  If it marked as a [[Virtual Meetings]] as well then it will be returned by with no physical address details.

If you want the text from the format description to be returned add `TC` to `include_format_details`.  Example: 

```php
static $include_format_details = ['TC', 'VM', 'HY'];
```