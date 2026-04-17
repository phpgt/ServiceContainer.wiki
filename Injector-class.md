The `Injector` class is responsible for invoking callables and filling their parameters from the container.

It uses reflection to inspect the callable signature, then requests each typed dependency from the `Container`.

## Constructing an injector

```php
use GT\ServiceContainer\Container;
use GT\ServiceContainer\Injector;

$container = new Container();
$injector = new Injector($container);
```

Most applications create one injector for one container.

## Invoking a standalone function or closure

Pass `null` as the first argument and the callable as the second:

```php
$result = $injector->invoke(null, function(Greeter $greeter):string {
	return $greeter->greet();
});
```

The injector reflects the closure's parameters and resolves `Greeter` from the container.

## Invoking an object method

To call a method on an existing object, pass the object instance and the method name:

```php
class ExamplePage {
	public function go(Greeter $greeter):string {
		return $greeter->greet();
	}
}

$page = new ExamplePage();
$result = $injector->invoke($page, "go");
```

This is the pattern commonly used in framework code where the object instance already exists.

## Supplying explicit argument values

The optional third argument lets you provide values that should not come from the container:

```php
$result = $injector->invoke($page, "showBirthday", [
	DateTime::class => new DateTime("1988-04-05 17:24"),
]);
```

These values are matched by parameter type name and take precedence over container lookups.

This is especially useful for request-specific values or test doubles.

## Nullable parameters

If a parameter type allows `null` and the container cannot resolve it, the injector supplies `null` instead of throwing an exception:

```php
class ExamplePage {
	public function go(?Greeter $greeter):void {
		if($greeter) {
			echo $greeter->greet();
		}
	}
}
```

If the parameter is not nullable, unresolved services still raise `ServiceNotFoundException`.

## Important limitation

This injector expects typed parameters so it knows what to request from the container. Untyped parameters are not part of the library's public contract.

In practical terms, treat typed parameters as required when using `Injector`.

---

For the error types exposed by the library, continue to [[Exception handling]].
