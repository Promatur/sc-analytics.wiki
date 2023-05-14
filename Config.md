There are global and user-specific config options available. 

# Global

Global configuration can be done in the `AnalyticsConfig` class.

| Configuration | Default Value | Example Value | Description |
|---|---|---|---|
|`AnalyticsConfig::$debug`|`false`|`true`|Enable debug to send all requests to the debug endpoints of the analytics endpoints.|
|`AnalyticsConfig::$version`|`null`|`"1.0.0"`|Optional. Specify the version of your own app here.|
|`AnalyticsConfig::$assets`|`"libraries"`|`"assets"`|Has to be same as `extra.assets-dir` in the _composer.json_.|
|`AnalyticsConfig::$relativeAssetsPrefix`|`""`|`"my-site/"`|A prefix for the path to the assets. Useful for websites in subdirectories or when composer is not located in the root directory. Include a trailing slash.|
|`AnalyticsConfig::$preferred`|`"auto"`|`"matomo"`|Your preferred analytics handler. Possible options: 'auto', 'matomo', 'google analytics'.|
|`AnalyticsConfig::$matomoID`|`""`|`"2"`|Unique Matomo site ID of this website. **Required** for Matomo.|
|`AnalyticsConfig::$matomoEndpoint`|`""`|`"https://analytics.example.com/"`|URL to the matomo Endpoint without the matomo.php file. **Required** for Matomo.|
|`AnalyticsConfig::$matomoEndpoint`|`""`|`"RCmmQo3mOBfuEwF5OI9l23DcbHymRa6I"`|Optional. Allows sending additional information like the IP address. Treat this token as confidential. [Documentation](https://matomo.org/faq/general/faq_114/).|
|`AnalyticsConfig::$googleAnalyticsIDs`|`[]`|`["UA-000000-2", "UA-XXXXXX-X"]`|Google Analytics IDs. Supports multiple IDs. Required for Google Analytics.|

# User

User-specific settings can be configured in a `Scope`:
```php
$scope = new \ScAnalytics\Core\Scope();
$scope
    ->setLanguage("de-de")
    ->setCustomDimension(1, "Plus")
    ->setCustomDimension(2, "1")
    ->setAnalyticsConsent(true)
    ->setClientId("992a41ae-6137-46ee-94de-7d7b081c5491")
    ->setUserID("43");
Analytics::init($scope);
```