Configure your Matomo endpoint using the following code:

```php
\ScAnalytics\Core\AnalyticsConfig::$matomoID = "1";
\ScAnalytics\Core\AnalyticsConfig::$matomoEndpoint = "https://analytics.example.com/";
```

Please note, that the endpoint URL **doesn't contain** the matomo.php file!

If you have specified both your Google Analytics IDs and your Matomo endpoint, you can force using Matomo.

```php
\ScAnalytics\Core\AnalyticsConfig::$preferred = "matomo";
```

# Token

Optionally, you can specify a token.

```php
\ScAnalytics\Core\AnalyticsConfig::$matomoToken = "wihquDruq9qpCi9Hqv6AgPWBl1rKEc";
```

If this token is specified, additional data like the IP address is sent with the page view. This is only possible, if an access token is specified.

Learn more about this token in the [Matomo FAQ](https://matomo.org/faq/general/faq_114/).