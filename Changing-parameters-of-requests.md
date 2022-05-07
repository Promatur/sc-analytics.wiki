# Adding new parameters

Requests can be manually enriched with custom parameters. While all requests contain necessary and useful parameters, it might be helpful to sometimes add some extra data.

```php
$request = new MPageViewRequest();
$request->setParameter(MParameter::$JAVA, true);
```

# Removing parameters

SC-Analytics supports removing any parameter from a request. This is helpful, when you don't want to track a certain piece of information. Take care **not** to remove necessary parameters.

```php
$request = new MPageViewRequest();
$request->setParameter(MParameter::$GENERATIONTIME, null);
```