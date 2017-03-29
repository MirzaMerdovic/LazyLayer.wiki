**What is LazyLayer?**

LazyLayer is an idea of generic and reusable wrapper around Web API that will provide easier and faster implementation of
service and data access layers.

Philosophy behind it is that consumer of the layer should provide only pure business logic, basically 2 things:

1. Method that does a conversion of LazyLayer responses into some other specific response like IHttpActionResult of WebAPI.
2. Method that needs to be invoked, e.g.GetUser.

**What LazyLayer offers:**

1. Means to inject your favorite logging provider. (LazyLayer.Serilog is an example of Serilog implementation)
2. Exception handling - LazyLayer will catch any failure and return an error response with data.
3. Basic performance measuring - it collects execution times of every request it processes. You can find an example for WebAPI under LazyLayer.Example.WebApi.
4. LazyLayer.Http - provides setup for WebAPI all that is required is to inherit LazyController.

## How to start using LazyLayer?

Make your controller inherit [LazyController](https://github.com/MirzaMerdovic/LazyLayer/blob/master/LazyLayer/LazyLayer.Http/LazyController.cs).

By inheriting [LazyController](https://github.com/MirzaMerdovic/LazyLayer/blob/master/LazyLayer/LazyLayer.Http/LazyController.cs) you will get under your disposal several overloads of ExecuteAsync method.
* `Task<IHttpActionResult> ExecuteAsync(Func<Task> method)`
* `Task<IHttpActionResult> ExecuteAsync<TContent>(TContent content, Func<TContent, Task> method)`
* `Task<IHttpActionResult> ExecuteAsync<TResult>(Func<Task<TResult>> method)`
* `Task<IHttpActionResult> ExecuteAsync<TContent, TResult>(TContent content, Func<TContent, Task<TResult>> method)`

With these overloads you can specify which method from your BLL should be executed.

`ExecuteAsync(_service.GetProductTypes);`         
`ExecuteAsync(product, _service.Create);`

# What's happening behind the scenes?

ExecutineAsync method will create an instance of ServiceRequest or ServiceRequest{T} depending whether method invocation requires input or not.
[ServiceDispatcher](https://github.com/MirzaMerdovic/LazyLayer/blob/master/LazyLayer/LazyLayer.Core/Services/ServiceDispatcher.cs) handles method invokes, beside that it also handles:
* Correlation: every service request/response have correlation identifier assigned, so it can be easily tracked.
* Exceptions - if method throws the exception it will be catched and [FailedResponse](https://github.com/MirzaMerdovic/LazyLayer/blob/master/LazyLayer/LazyLayer.Core/Responses/FailedResponse.cs) will be returned.
* Execution duration: every method invoke is measured and logged (if logging provider is implemented)
* Conversion to IHttpActionResult: method execution returns [ServiceResponse](https://github.com/MirzaMerdovic/LazyLayer/blob/master/LazyLayer/LazyLayer.Core/Responses/ServiceResponse.cs) which is by default converted to IHttpActionResult.

## Response Conversion

When LazyLayer executes a method the return can have these statuses:
* Success - means that execution finished successfully. (when you want to invoke void method)
* Found - means that one or many results found. (when you want to invoke method with return value)
* NotFound - means that nothing was returned. (when you expect a result, like search query and getting null is not acceptable)
* Failure - means that execution has failed.
* Unknown - means that call hasn't finished executing and erroneous behavior hasn't been handled properly, because of some unpredicted scenario.

# What about Web API responses?

[Here](https://github.com/MirzaMerdovic/LazyLayer/blob/master/LazyLayer/LazyLayer.Http/ResponseConversionProvider.cs) you can see the details fo conversion from [ServiceResponse](https://github.com/MirzaMerdovic/LazyLayer/blob/master/LazyLayer/LazyLayer.Core/Responses/ServiceResponse.cs) to IHttpActionResult.

Below you can find conversion results for each [ResponseStatus](https://github.com/MirzaMerdovic/LazyLayer/blob/master/LazyLayer/LazyLayer.Core/Responses/ResponseStatus.cs):
* Success => 200
* Found => 200 with returned result(s)
* NotFound => 404
* Failure => 500 with error message and correlation ID that can be used for troubleshooting.
* Unknown => 500, internal server error.

# Logging

You can use any logging provider you like, if you don't implement one LazyLayer will still work, but no logging will occur.

## How to implement logging?

To implement logging you need to have a concrete implementation of [ILogProvider](https://github.com/MirzaMerdovic/LazyLayer/blob/master/LazyLayer/LazyLayer.Core/Providers/ILogProvider.cs) interface.

As you can see interface is pretty straight forward and you can easily implement you favorite logging into Lazy Layer. [Here](https://github.com/MirzaMerdovic/LazyLayer/tree/master/LazyLayer/LazyLayer.Serilog) you can find SeriLog implementation primer.

Once you implement your logging provider you must provide logging instance to LazyController.  

`public ValuesController() : base(null, new SerilogProvider())`  
        `{`  
        `}`

of course you can do this through DI and thus avoid repeating this step for each of your controllers.
