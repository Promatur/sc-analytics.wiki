# Adding new Parameters

Requests can be manually enriched with custom parameters. While all requests contain necessary and useful parameters, it might be helpful to sometimes add some extra data.

```php
$request = new MPageViewRequest();
$request->setParameter(MParameter::$JAVA, true);
```

# Changing Parameters

Of course, it is possible to change the value of certain parameters of a request, even after calling the constructor. By setting a parameter which is already defined, the function will override its current value.

```php
$request = new MLogoutRequest();
$request->setParameter(MParameter::$USERID, 1);
```

# Removing Parameters

SC-Analytics supports removing any parameter from a request. This is helpful, when you don't want to track a certain piece of information. Take care **not** to remove necessary parameters.

```php
$request = new MPageViewRequest();
$request->setParameter(MParameter::$GENERATIONTIME, null);
```