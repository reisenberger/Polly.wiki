# Re-using Policy instances

## Re-using retry instances

A retry policy instance can be used for multiple calls.  Each call to `.Execute(...)` establishes a new underlying policy state tracking the number of tries made and other state data.

``` csharp
var retryPolicy = Policy.Handle<Exception>().Retry(3);
retryPolicy.Execute(() => Foo()); // Imagine this encounters exceptions twice but succeeds on third try ...
retryPolicy.Execute(() => Bar()); // ... Bar still gets a full three tries.
```

Another example:

``` csharp
public class SomeSubsystemGateway()
{
    var retryPolicy = Policy.Handle<Exception>().Retry(3);
    var subsystem = ... 

    public SomeResult PlaceCallA()
    {
        return retryPolicy.Execute(() => subsystem.PlaceCallAInternal());
    }

    public SomeResult PlaceCallB()
    {
        return retryPolicy.Execute(() => subsystem.PlaceCallBInternal());
    }

    // ...
}
```

## Re-using circuit-breaker instances

A circuit-breaker policy instance can be shared across multiple calls.  This can be used to make all calls break in common if they depend on the same underlying subsystem.  

``` csharp
public class SomeSubsystemGateway()
{
    var circuitBreaker = Policy.Handle<Exception>().CircuitBreaker(5, TimeSpan.FromSeconds(10));
    var subsystem = ... 

    public SomeResult PlaceCallA()
    {
        return circuitBreaker.Execute(() => subsystem.PlaceCallAInternal());
    }

    public SomeResult PlaceCallB()
    {
        return circuitBreaker.Execute(() => subsystem.PlaceCallBInternal());
    }

    // ...
}
```

In the below example, the shared circuitBreaker means if multiple CallA failures cause the circuit to break, CallBs can use that knowledge and also fail fast while the circuit is broken.

Choose whether to share circuit-breaker instances or have separate circuit-breaker instances per call, according to the patterns of failure you expect.
