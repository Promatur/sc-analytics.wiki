The current Google Analytics integration supports multiple property IDs, which can be specified using:

```php
\ScAnalytics\Core\AnalyticsConfig::$googleAnalyticsIDs = ["UA-XXXXXX-X", "UA-000000-2"];
```

As of now, Google Analytics 4 is **not** supported. Please use Universal Analytics instead.

The first ID specified is used to load the `gtag.js` file from the Google Server. When a request is send, it is send using each property ID.

If you have specified both your Google Analytics IDs and your Matomo endpoint, you can force using Google Analytics.

```php
\ScAnalytics\Core\AnalyticsConfig::$preferred = "google analytics";
```

# Consent

The Google Analytics JavaScript tracker is deactivated by default. After a user has given consent, it will be activated with the next pageload. Remember to pass the given consent to the `Scope`.

If you want to enable it at an earlier stage, you can do that using the following code:

```javascript
// Has given consent
sc_tIDs.forEach(t => window["ga-disable-" + t] = false);
```