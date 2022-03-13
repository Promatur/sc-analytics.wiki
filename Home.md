# Getting Started

It is recommended to use SCAnalytics with composer, which is the easiest way to use it. Just add `promatur/sc-analytics`
to your projects requirements.

```shell
composer require promatur/sc-analytics
```

Use some code like this one:

```php
require_once 'vendor/autoload.php';


// - Configure your preferred analytics endpoint
\ScAnalytics\Core\AnalyticsConfig::$matomoID = "1";
\ScAnalytics\Core\AnalyticsConfig::$matomoEndpoint = "https://analytics.example.com/";

// - Initialize the analytics system
\ScAnalytics\Analytics::init();

// - Get your Analytics Handler
$analytics = Analytics::get();

// - Load the Client-Side JavaScript code and initialize the page view
$pageData = new \ScAnalytics\Core\PageData("Help Page", ["Support", "Help Page Overview"])
// Put this anywhere you want to load the JavaScript code
echo $analytics->loadJS($pageData);
```

### Assets

SCAnalytics also provides JavaScript assets. If you want the combination of server-side and client-side analytics,
configure the location of the assets in your `composer.json`:

```json
{
  "extra": {
    "assets-dir": "assets",
    "assets-strategy": "copy"
  }
}
```

If you want to use another folder for the assets, configure it in the config:

```php
\ScAnalytics\Core\AnalyticsConfig::$assets = "my-directory";
```

Learn more about the [Composer Assets Plugin](https://github.com/frontpack/composer-assets-plugin).

### Error handling

This package has an integration of [Sentry](https://github.com/getsentry/sentry-php), which is optional to use. Errors
are automatically handled by Sentry and additional information is added.