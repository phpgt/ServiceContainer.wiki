PHP.GT/ServiceContainer is a small dependency injection library centred around two classes: `Container` stores services, and `Injector` invokes functions or methods with those services supplied automatically.

It is intentionally small: There's no compiled container, no configuration format, and no separate definition step. Object instances are registered directly, or lazy loaders can be registered that know how to build them later.

> [!NOTE]
> If you are building with WebEngine, this library is usually already in place for you. The framework uses it to provide typed objects to page logic such as `go()` and `do()` functions.

## What this library does

- Stores object instances by class name.
- Resolves interfaces and parent classes to registered concrete objects.
- Supports lazy service construction through callbacks.
- Can discover loader methods from a plain PHP object by reading return types.
- Invokes functions and methods by matching parameter types to registered services.
- Implements `Psr\Container\ContainerInterface`.

## Recommended reading order

1. [[Getting started]]
2. [[Container class]]
3. [[Lazy loaders]]
4. [[Injector class]]
5. [[Exception handling]]

## A tiny example

```php
use GT\ServiceContainer\Container;
use GT\ServiceContainer\Injector;

// The example class we'll pass to the container:
class HelloWorld {
	public function greet():string {
		return "Hello, world!";
	}
}

// This function will be called with the HelloWorld object already instantiated:
function example(HelloWorld $helloWorld):string {
	return "<p>" . $helloWorld->greet() . "</p>";
}

// Start a Container and insert an instance of HelloWorld. 
$container = new Container();
$container->set(new HelloWorld());

// Give an Injector a reference to the container:
$injector = new Injector($container);

// Finally, call the example function above - the function's parameters are
// handled automatically.
$html = $injector->invoke(null, example(...));
```

In a nutshell: your application code asks for typed objects in function parameters, and the service container supplies them from one central place.

---

To get set up from scratch, read [[Getting started]].
