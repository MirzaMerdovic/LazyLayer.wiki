# Response Conversion

When Lazy Layer executes a method the return can have these statuses:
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

