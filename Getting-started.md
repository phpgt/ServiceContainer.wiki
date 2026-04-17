In this section we will build the smallest useful setup from scratch.

The public API is deliberately small. Most applications only need one `Container` to store services and one `Injector` to call functions with those services.

## 1. Install the library

```bash
composer require phpgt/servicecontainer
```

## 2. Create a service class

```php
class Greeter {
	public function greet(string $name = "you"):string {
		return "Hello, $name!";
	}
}
```

This is just a normal PHP class. The service container does not require your classes to extend or implement anything special.

## 3. Register an object in the container

```php
use GT\ServiceContainer\Container;

$container = new Container();
$container->set(new Greeter());
```

The `set()` method stores object instances by class name. The same call also makes the object available through any interfaces or parent classes it implements.

## 4. Read the object back

```php
$greeter = $container->get(Greeter::class);
echo $greeter->greet("Cody");
```

Lookups are case-insensitive, but it is still best to use `::class` wherever possible.

## 5. Invoke a function with automatic injection

The injector reflects the callable's parameter list and asks the container for the matching service type.

```php
use GT\ServiceContainer\Injector;

$injector = new Injector($container);

$output = $injector->invoke(null, function(Greeter $greeter):string {
	return $greeter->greet("Cody");
});

echo $output;
```

The injector is the main feature of this library. It allows a function to have any parameters in any order, and as long as the correctly typed objects exist in the container, the function will be invoked automatically, with all the correct paramters.

## 6. Invoke an object method

```php
class PageActions {
	public function home(Greeter $greeter):string {
		return $greeter->greet();
	}
}

$page = new PageActions();
echo $injector->invoke($page, "home");
```

Pass the object instance as the first argument and the method name as the second.

## 7. Supply non-service values explicitly

Services are matched by type. If a callable also needs another typed value that should not come from the container, pass it in the third argument:

```php
$date = new DateTime("2026-04-17");

$output = $injector->invoke(null, function(
	Greeter $greeter,
	DateTime $today,
):string {
	return $greeter->greet($today->format("l"));
}, [
	DateTime::class => $date,
]);
```

The key must match the parameter type name.

---

The basics are now in place. Next, move on to [[Container class]] to see exactly how services are stored and resolved.
