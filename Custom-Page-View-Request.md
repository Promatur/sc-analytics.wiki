You might want to replace the default page view request, for example with a `SearchRequest`. You can specify your custom request using

```php
$GLOBALS['sc_pageView'] = new MSearchRequest($pageData, $searchKeyword, $results);
```

This request will be sent upon the generation of the JavaScript code using `$analytics->loadJS($pageData);`.

**Important!** For Matomo, the request has to be a child of `MPageViewRequest`.