`Mock<T>` is the fundamental type of Moq. It represents an object of type `T` whose observable state and behavior can be set up through the `Mock<T>`. It also records all property reads, writes, and method invocations made to that object so you can later perform verification.

Working with "mocks" (that is, instances of `Mock<T>`) usually encompasses the following steps:

1. Creating an instance of `Mock<T>`;
2. Optionally setting up the `T` object's state and behavior using the various `Setup` methods provided by `Mock<T>`;
3. Retrieving the `T` object through `Mock<T>`.Object`;
4. Using the `T` object;
5. Optionally verifying the property reads, writes, and/or method invocations that happened on the `T` object.

Creating a "mock" (that is, an instance of `Mock<T>`) is very straightforward:

```csharp
var mailServiceMock = new Mock<IMailService>();
```

Note that you can only create mocks for types `T` that are either:

* interfaces;
* classes that are not static or sealed; or
* delegate types.

