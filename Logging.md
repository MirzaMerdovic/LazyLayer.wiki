# How logging works?

You can you any logging provider you like, if you don't provide Lazy Layer will still work, but no logging will occur.

# How to implement logging?

To implement logging you need to have a concrete implementation of [ILogProvider](https://github.com/MirzaMerdovic/LazyLayer/blob/master/LazyLayer/LazyLayer.Core/Providers/ILogProvider.cs) interface.

As you can see interface is pretty straight forward and you can easily implement you favorite logging into Lazy Layer. [Here](https://github.com/MirzaMerdovic/LazyLayer/tree/master/LazyLayer/LazyLayer.Serilog) you can find SeriLog implementation primer.

Once you implement your logging provider you must provide logging instance to LazyController.  

`public ValuesController() : base(null, new SerilogProvider())`  
        `{`  
        `}`

of course you can do this through DI and thus avoid repeating this step for each of your controllers.