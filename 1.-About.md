# Lazy Layer

Idea behind Lazy Layer is to have a reusable wrapper that will enable faster implementation fo Web API projects.

## How to start using Lazy Layer?

Make your controller inherit [LazyController](https://github.com/MirzaMerdovic/LazyLayer/blob/master/LazyLayer/LazyLayer.Http/LazyController.cs).

By inheriting [LazyController](https://github.com/MirzaMerdovic/LazyLayer/blob/master/LazyLayer/LazyLayer.Http/LazyController.cs) you will get under your disposal several overloads of ExecuteAsync method.
* Task<IHttpActionResult> ExecuteAsync(Func<Task> method)
* Task<IHttpActionResult> ExecuteAsync<TContent>(TContent content, Func<TContent, Task> method)
* Task<IHttpActionResult> ExecuteAsync<TResult>(Func<Task<TResult>> method)
* Task<IHttpActionResult> ExecuteAsync<TContent, TResult>(TContent content, Func<TContent, Task<TResult>> method)

With these overloads you can specify which method from your BLL should be executed.

`ExecuteAsync(_service.GetProductTypes);`         
`ExecuteAsync(product, _service.Create);`

# What's happening behind the scenes?

ExecutineAsync method will create an instance of ServiceRequest or ServiceRequest<T> depending whether method invocation requires input or not.
[ServiceDispatcher](https://github.com/MirzaMerdovic/LazyLayer/blob/master/LazyLayer/LazyLayer.Core/Services/ServiceDispatcher.cs) handles method invokes, beside that it also handles:
* Correlation: every service request/response have correlation identifier assigned, so it can be easily tracked.
* Exceptions - if method throws the exception it will be catched and [FailedResponse](https://github.com/MirzaMerdovic/LazyLayer/blob/master/LazyLayer/LazyLayer.Core/Responses/FailedResponse.cs) will be returned.
* Execution duration: every method invoke is measured and logged (if logging provider is implemented)
* Conversion to IHttpActionResult: method execution returns [ServiceResponse](https://github.com/MirzaMerdovic/LazyLayer/blob/master/LazyLayer/LazyLayer.Core/Responses/ServiceResponse.cs) which is by default converted to IHttpActionResult.
