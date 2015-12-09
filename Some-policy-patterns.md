## Re-using retry instances

A retry policy instance can be used for multiple calls.  Each call to `.Execute(...)` establishes a new underlying policy state tracking the number of tries made and other state data.  

``` csharp
var retryPolicy = Policy.Handle<Exception>().Retry(3);
retryPolicy.Execute(() => Foo()); // Imagine this encounters exceptions twice but succeeds on third try ...
retryPolicy.Execute(() => Bar()); // ... Bar still gets a full three tries.
```

A fuller example:

``` csharp
public class SubsystemGateway()
{
    var retryPolicy = Policy.Handle<Exception>().Retry(3);

    public SomeResult PlaceCallA()
    {
        return retryPolicy.Execute(() => PlaceCallAInternal());
    }

    public SomeResult PlaceCallB()
    {
        return retryPolicy.Execute(() => PlaceCallBInternal());
    }

    // ...
}
```

## Re-using circuit-breaker instances

A circuit-breaker policy instance can be shared across multiple calls.  This can be used to make all calls break in common if they depend on the same underlying subsystem.  

In the below example, the shared circuitBreaker means if multiple CallA failures cause the circuit to break, CallB calls can use that knowledge and also fail fast while the circuit is broken.

``` csharp
public class SubsystemGateway()
{
    var circuitBreaker = Policy.Handle<Exception>().CircuitBreaker(5, TimeSpan.FromSeconds(10));

    public SomeResult PlaceCallA()
    {
        return circuitBreaker.Execute(() => PlaceCallAInternal());
    }

    public SomeResult PlaceCallB()
    {
        return circuitBreaker.Execute(() => PlaceCallBInternal());
    }

    // ...
}
```

Choose when to share circuit-breaker instances and when to have separate ones according to the pattern of failure you expect.

## Nesting policies

Calls through policies may be nested:

``` csharp
public class SubsystemGateway()
{
    var retryPolicy = Policy.Handle<Exception>().Retry(3);
    var circuitBreaker = Policy.Handle<Exception>().CircuitBreaker(5, TimeSpan.FromSeconds(10));

    public SomeResult PlaceCallA()
    {
        return retryPolicy.Execute(() => circuitBreaker.Execute(() => PlaceCallAInternal()));
    }

    public SomeResult PlaceCallB()
    {
        return retryPolicy.Execute(() => circuitBreaker.Execute(() => PlaceCallBInternal()));
    }

    // ...
}
```

## Thread-safety

Calls to `.Execute()` are thread-safe for both retry policy instances and circuit-breaker instances.  In the above SubsystemGateway examples, multiple threads may safely make calls at the same time.

## Async variants

The above information applies equally to `.ExecuteAsync(...)` variants as `.Execute(...)`