# Re-using Policy instances

## Re-using retry policy instances

Retry policy instances can be re-used for multiple calls.  Each call to `.Execute(...)` establishes an independent underlying policy state tracking the number of tries made and other state data.

``` csharp
var retryPolicy = Policy.Handle<Exception>().Retry(3);
retryPolicy.Execute(() => Foo()); // Imagine this encounters exceptions twice but succeeds on third try ...
retryPolicy.Execute(() => Bar()); // ... Bar still gets a full three tries.
```

## Re-using circuit-breaker policy instances

A circuit-breaker policy instance can be shared across multiple calls.  Using a single circuit-breaker instance across multiple-calls can be used to make all calls break in common if they depend on the same underlying subsystem.  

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

In the above example, CallA and CallB depend on the same underlying subsystem.  Using a shared circuitBreaker means if multiple CallA failures cause the circuit to break, CallBs can share that knowledge and also fail fast while the circuit is broken.

Choose whether to share circuit-breaker instances or have separate circuit-breaker instances per call, according to the patterns of failure you expect.
