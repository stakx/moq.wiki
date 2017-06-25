Moq is intended to be simple to use, strongly typed (no magic strings!, and therefore full compiler-verified and refactoring-friendly) and minimalistic (while still fully functional!). 

## Assumptions: ##

```csharp
using Moq;

public partial class Bar  { }

public interface IFoo
{
    bool DoSomething(string value);
    string DoSomethingStringy(string value);
    bool TryParse(string value, out string outputValue);
    bool Submit(ref Bar bar);
    int GetCount();
}
```

## Methods ##

#### Returning a specific value when invoked with specific arguments: ####

```csharp
var mock = new Mock<IFoo>();
mock.Setup(foo => foo.DoSomething("ping")).Returns(true);
```

#### `out` parameters: ####

```csharp
var outString = "ack";
// TryParse will return true, and the out argument will return "ack", lazy evaluated
mock.Setup(foo => foo.TryParse("ping", out outString)).Returns(true);
```

#### `ref` parameters: ####

```csharp
var instance = new Bar();
// Only matches if the ref argument to the invocation is the same instance
mock.Setup(foo => foo.Submit(ref instance)).Returns(true);
```

#### Access arguments when returning a value: ####

```csharp
mock.Setup(x => x.DoSomethingStringy(It.IsAny<string>()))
    .Returns((string s) => s.ToLower());
// Multiple parameters overloads available
```

#### Throwing an exception when invoked with specific arguments: ####

```csharp
mock.Setup(foo => foo.DoSomething("reset")).Throws<InvalidOperationException>();
mock.Setup(foo => foo.DoSomething("")).Throws(new ArgumentException("command"));
```

#### Lazy evaluation of the return value: ####

```csharp
var count = 1;
mock.Setup(foo => foo.GetCount()).Returns(() => count);
```

#### Returning different values on each invocation: ####

```csharp
var mock = new Mock<IFoo>();
var calls = 0;
mock.Setup(foo => foo.GetCount())
    .Returns(() => calls)
    .Callback(() => calls++);
// returns 0 on first invocation, 1 on the next, and so on
Console.WriteLine(mock.Object.GetCount());
```

#### Setting up a member to return different values / throw exceptions on sequential calls: ####

```csharp
var mock = new Mock<IFoo>();
mock.SetupSequence(f => f.GetCount())
    .Returns(3)  // will be returned on 1st invocation
    .Returns(2)  // will be returned on 2nd invocation
    .Returns(1)  // will be returned on 3rd invocation
    .Returns(0)  // will be returned on 4th invocation
    .Throws(new InvalidOperationException());  // will be thrown on 5th invocation
```

## Matching Arguments

#### Any value: ####

```csharp
mock.Setup(foo => foo.DoSomething(It.IsAny<string>())).Returns(true);
```

#### Matching `Func<int>`, lazy evaluated: ####

```csharp
mock.Setup(foo => foo.Add(It.Is<int>(i => i % 2 == 0))).Returns(true); 
```

#### Matching ranges: ####

```csharp
mock.Setup(foo => foo.Add(It.IsInRange<int>(0, 10, Range.Inclusive))).Returns(true); 
```

#### Matching regex: ####

```csharp
mock.Setup(x => x.DoSomething(It.IsRegex("[a-d]+", RegexOptions.IgnoreCase))).Returns("foo");
```

## Properties ##

```csharp
mock.Setup(foo => foo.Name).Returns("bar");
```

#### Auto-mocking hierarchies (a.k.a. recursive mocks): ####

```csharp
mock.Setup(foo => foo.Bar.Baz.Name).Returns("baz");
```

#### Expects an invocation to set the value to "foo": ####

```csharp
mock.SetupSet(foo => foo.Name = "foo");

// or verify the setter directly
mock.VerifySet(foo => foo.Name = "foo");
```

#### Setup a property so that it will automatically start tracking its value (also known as stub): ####

```csharp
// start "tracking" sets/gets to this property
mock.SetupProperty(f => f.Name);

// alternatively, provide a default value for the stubbed property
mock.SetupProperty(f => f.Name, "foo");

// Now you can do:
IFoo foo = mock.Object;
Assert.Equal("foo", foo.Name);

// New value set which changes the initial value
foo.Name = "bar";
Assert.Equal("bar", foo.Name);
```

#### Stub all properties on a mock (not available on Silverlight): ####

```csharp
mock.SetupAllProperties();
```

## Events ##

#### Raising an event on the mock: ####

```csharp
mock.Raise(m => m.FooEvent += null, new FooEventArgs(fooValue));
```

#### Raising an event on a descendant down the hierarchy: ####

```csharp
mock.Raise(m => m.Child.First.FooEvent += null, new FooEventArgs(fooValue));
```

#### Causing an event to raise automatically when `Submit` is invoked: ####

```csharp
mock.Setup(foo => foo.Submit()).Raises(f => f.Sent += null, EventArgs.Empty);
// The raised event would trigger behavior on the object under test, which 
// you would make assertions about later (how its state changed as a consequence, typically)
```

#### Raising a custom event which does not adhere to the `EventHandler` pattern: ####

```csharp
public delegate void MyEventHandler(int i, bool b);
public interface IFoo
{
    event MyEventHandler MyEvent; 
}

var mock = new Mock<IFoo>();
...
// Raise passing the custom arguments expected by the event delegate
mock.Raise(foo => foo.MyEvent += null, 25, true);
```

## Callbacks ##

```csharp
var mock = new Mock<IFoo>();
mock.Setup(foo => foo.Execute("ping"))
    .Returns(true)
    .Callback(() => calls++);
```

#### Access invocation arguments: ####

```csharp
mock.Setup(foo => foo.Execute(It.IsAny<string>()))
    .Returns(true)
    .Callback((string s) => calls.Add(s));

// alternate equivalent generic method syntax
mock.Setup(foo => foo.Execute(It.IsAny<string>()))
    .Returns(true)
    .Callback<string>(s => calls.Add(s));

// access arguments for methods with multiple parameters
mock.Setup(foo => foo.Execute(It.IsAny<int>(), It.IsAny<string>()))
    .Returns(true)
    .Callback<int, string>((i, s) => calls.Add(s));
```

#### Callbacks can be specified before and after invocation: ####

```csharp
mock.Setup(foo => foo.Execute("ping"))
    .Callback(() => Console.WriteLine("Before returns"))
    .Returns(true)
    .Callback(() => Console.WriteLine("After returns"));
```

## Verification ##

```csharp
mock.Verify(foo => foo.Execute("ping"));
```

#### Verify with custom error message for failure: ####

```csharp
mock.Verify(foo => foo.Execute("ping"), "When doing operation X, the service should be pinged always");
```

#### Method should never be called:

```csharp
mock.Verify(foo => foo.Execute("ping"), Times.Never());
```

#### Called a certain number of times:

```csharp
// Method should never be called:
mock.Verify(foo => foo.Execute("ping"), Times.Never());

// Called at least...
mock.Verify(foo => foo.Execute("ping"), Times.AtLeastOnce());
mock.Verify(foo => foo.Execute("ping"), Times.AtLeast(3));

// Called exactly...
mock.Verify(foo => foo.Execute("ping"), Times.Once());
mock.Verify(foo => foo.Execute("ping"), Times.Exactly(3));

// Called at least...
mock.Verify(foo => foo.Execute("ping"), Times.AtLeastOnce());
mock.Verify(foo => foo.Execute("ping"), Times.AtLeast(3));
```

#### Verify getter invocation, regardless of value: ####

```csharp
mock.VerifyGet(foo => foo.Name);
```

#### Verify setter invocation, regardless of value: ####

```csharp
mock.VerifySet(foo => foo.Name);
```

#### Verify setter called with specific value: ####

```csharp
mock.VerifySet(foo => foo.Name ="foo");
```

#### Verify setter with an argument matcher: ####

```csharp
mock.VerifySet(foo => foo.Value = It.IsInRange(1, 5, Range.Inclusive));
```

## Customizing Mock Behavior ##

#### Make mock raise exceptions for anything that doesn't have a setup: ####

In Moq slang a "strict" mock. (Whereas the default behavior is "loose", which never throws, and returns default values or empty arrays, enumerables, etc. if no expectation is set for a member).

```csharp
var mock = new Mock<IFoo>(MockBehavior.Strict);
```

#### Invoke base class implementation if no expectation overrides the member: ####

Rhino Mocks calls this "partial mocks". This feature is not enabled by default. (If you are mocking Web / HTML controls in System.Web, this is required!)

```csharp
var mock = new Mock<IFoo> { CallBase = true };
```

#### Make an automatic recursive mock: ####

A mock that will return a new mock for every member that doesn't have a setup, and whose return value can be mocked (i.e. it is not a value type). By default, this feature is not enabled.

```csharp
var mock = new Mock<IFoo> { DefaultValue = DefaultValue.Mock };
// default is DefaultValue.Empty
  
// this property access would return a new mock of IBar as it's "mock-able"
IBar value = mock.Object.Bar;
  
// the returned mock is reused, so further accesses to the property return 
// the same mock instance. this allows us to also use this instance to 
// set further expectations on it if we want
var barMock = Mock.Get(value);
barMock.Setup(b => b.Submit()).Returns(true);
```

#### Centralizing mock instance creation and management: ####

You can create and verify all mocks in a single place by using a `MockRepository`, which allows setting the `MockBehavior`, its `CallBase` and `DefaultValue` consistently:

```csharp
var repository = new MockRepository(MockBehavior.Strict) { DefaultValue = DefaultValue.Mock };
  
// Create a mock using the repository settings
var fooMock = repository.Create<IFoo>();
  
// Create a mock overriding the repository settings
var barMock = repository.Create<IBar>(MockBehavior.Loose);
  
// Verify all verifiable expectations on all mocks created through the repository
repository.Verify();
```

## Miscellaneous

#### Setting expectations for protected members: ####

(You can't get IntelliSense for these, so you access them using the member name as a string:

```csharp
using Moq.Protected;
  
// In the test:
var mock = new Mock<CommandBase>();
mock.Protected().Setup<int>("Execute")
                .Returns(5);
  
// if you need argument matching, you MUST use `ItExpr` rather than `It`.
// planning on improving this for vNext:
mock.Protected().Setup<string>("Execute", ItExpr.IsAny<string>())
                .Returns(true);
```

## Advanced Features ##

#### Get mock from a mocked instance: ####

```csharp
IFoo foo = … // get mock instance somehow
var fooMock = Mock.Get(foo);
fooMock.Setup(f => f.Submit()).Returns(true);
```

#### Implementing multiple interfaces in mock: ####

```csharp
var foo = new Mock<IFoo>();
var disposableFoo = foo.As<IDisposable>();
// now the IFoo mock also implements IDisposable :)
disposableFoo.Setup(df => df.Dispose());

// implementing multiple interfaces in single mock:
var foo = new Mock<IFoo>();
foo.Setup(f => f.Bar()).Returns("Hello World");
foo.As<IDisposable>().Setup(df => df.Dispose());
```

#### Custom matchers: ####

```csharp
mock.Setup(foo => foo.Submit(IsLarge())).Throws<ArgumentException>();

public string IsLarge() 
{ 
    return Match.Create<string>(s => !String.IsNullOrEmpty(s) && s.Length > 100);
}
```

#### Mocking internal types of another project: ####

Add the following assembly attribute (typically in `AssemblyInfo.cs`) to the project containing the internal types:

```csharp
// This assembly is the default dynamic assembly generated BY Castle DynamicProxy, used by Moq.
// Paste in a single line:
[assembly:InternalsVisibleTo("DynamicProxyGenAssembly2,PublicKey=0024000004800000940000000602000000240000525341310004000001000100c547cac37abd99c8db225ef2f6c8a3602f3b3606cc9891605d02baa56104f4cfc0734aa39b93bf7852f7d9266654753cc297e7d2edfe0bac1cdcf9f717241550e0a7b191195b7667bb4f64bcb8e2121380fd1d9d46ad2d92d2d15605093924cceaf74c4861eff62abf69b9291ed0a340e113be11e6a7d3113e92484cf7045cc7")]
```

----
**Note**: When you pass the mock for consumption, you must pass `mock.Object`, not `mock` itself.

## LINQ to Mocks ##

Moq is the one and only mocking framework that allows specifying mock behavior via declarative specification queries. You can think of LINQ to Mocks as:

> "From the universe of mocks, get me those that behave like this..." (by Fernando Simonazzi)

Keep that query form in mind when reading the specifications:

```csharp
var services = Mock.Of<IServiceProvider>(sp =>
    sp.GetService(typeof(IRepository)) == Mock.Of<IRepository>(r => r.IsAuthenticated == true) &&
    sp.GetService(typeof(IAuthentication)) == Mock.Of<IAuthentication>(a => a.AuthenticationType == "OAuth"));
```

#### Multiple setups on a single mock and its recursive mocks: ####

```csharp
var context = Mock.Of<ControllerContext>(ctx =>
     ctx.HttpContext.User.Identity.Name == "kzu" &&
     ctx.HttpContext.Request.IsAuthenticated == true &&
     ctx.HttpContext.Request.Url == new Uri("http://moqthis.com") &&
     ctx.HttpContext.Response.ContentType == "application/xml");
```

#### Setting up multiple chained mocks: ####

```csharp
var context = Mock.Of<ControllerContext>(ctx =>
     ctx.HttpContext.Request.Url == new Uri("http://moqthis.me") &&
     ctx.HttpContext.Response.ContentType == "application/xml" &&
     // Chained mock specification:
     ctx.HttpContext.GetSection("server") == Mock.Of<ServerSection>(config =>
         config.Server.ServerUrl == new Uri("http://moqthis.com/api"));
```

Linq to Mocks is great for quickly stubbing out dependencies that typically don't need further verification. If you do need to verify later some invocation on those mocks, you can easily retrieve them with `Mock.Get(instance)`.