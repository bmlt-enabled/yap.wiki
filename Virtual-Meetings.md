If a meeting is marked as `VM` or `HY` with a format then you should be able to automatically have the `virtual_meeting_link` and `phone_meeting_number` returned in the SMS.

If you want the links (for some reason), to be said in voice responses, you can enable this with `say_links` set to `true`.

If you want the text from the format description to be returned add `VM` or `HY` to `include_format_details`.  Example: 

```php
static $include_format_details = ['TC', 'VM', 'HY'];
```