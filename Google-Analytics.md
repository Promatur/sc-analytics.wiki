The current Google Analytics integration supports multiple property IDs, which can be specified using:

```php
\ScAnalytics\Core\AnalyticsConfig::$googleAnalyticsIDs = ["UA-XXXXXX-X", "UA-000000-2"];
```

The first ID specified is used to load the `gtag.js` file from the Google Server. When a request is send, it is send using each property ID.

If you have specified both your Google Analytics IDs and your Matomo endpoint, you can force using Google Analytics.

```php
\ScAnalytics\Core\AnalyticsConfig::$preferred = "google analytics";
```