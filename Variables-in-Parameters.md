Some parameters have a changing variable in their key. For example the 'GParameter::$PRODUCTSKU` has the key `pr%p1%id` with `%p1%` being the variable. This is useful, when adding multiple parameters with the same name to a request and happens for example in a lot of eCommerce requests. The event of completing a purchase may contain a varying amount of products, so a parameter with a variable in it is the be best solution.

# Solution

SC-Analytics supports this behavior out of the box, by offering the `withValue($value)` function. It can be called on any parameter, but will only work on parameters with one or more variables in it. An example:

```php
echo GParameter::$PRODUCTSKU->withValue(1)->getName(); 
// pr1id
```

The `withValue($value)` function returns a new instance of the parameter, which should be used in further steps. The original instance will not be changed:

```php
$para = GParameter::$PRODUCTSKU
echo $para->withValue(1)->getName(); 
echo $para->getName();
// pr1id
// pr%p1%id
```

# Multiple Variables

Multiple variables in one parameter are supported as well. Multiple calls of `withValue($value)` can be chained together and will automatically replace the variables in their numeric order:

```php
echo GParameter::$PRODUCTCUSTOMDIMENSION->withValue(1)->withValue(4)->getName(); 
// pr1cd4
```