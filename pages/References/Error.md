# Rust

- [Rust Programming Language](https://rust-lang.org/)
   - [Rust Documentation](https://doc.rust-lang.org/stable/)
      - [std](https://doc.rust-lang.org/std/)
         - [std::error](https://doc.rust-lang.org/std/error/)
            - [Trait Error](https://doc.rust-lang.org/std/error/trait.Error.html)

# C++

- [cppreference.com](https://cppreference.com/)
   - [Diagnostics library](https://cppreference.com/cpp/error)
      - Exception categories
         - [`logic_error`](https://cppreference.com/cpp/error/logic_error)
            - It reports errors that are a consequence of faulty logic within the program such as violating logical preconditions or class invariants and may be preventable.
         - [`invalid_argument`](https://cppreference.com/cpp/error/invalid_argument)
            - It reports errors that arise because an argument value has not been accepted.
         - [`domain_error`](https://cppreference.com/cpp/error/domain_error)
            - It may be used by the implementation to report domain errors, that is, situations where the inputs are outside of the domain on which an operation is defined.
         - [`length_error`](https://cppreference.com/cpp/error/length_error)
            - It reports errors that result from attempts to exceed implementation defined length limits for some object.
         - [`out_of_range`](https://cppreference.com/cpp/error/out_of_range)
            - It reports errors that are consequence of attempt to access elements out of defined range.
         - [`runtime_error`](https://cppreference.com/cpp/error/runtime_error)
            - It reports errors that are due to events beyond the scope of the program and cannot be easily predicted.
         - [`range_error`](https://cppreference.com/cpp/error/range_error)
            - It can be used to report range errors (that is, situations where a result of a computation cannot be represented by the destination type).
         - [`overflow_error`](https://cppreference.com/cpp/error/overflow_error)
            - It can be used to report arithmetic overflow errors (that is, situations where a result of a computation is too large for the destination type).
         - [`underflow_error`](https://cppreference.com/cpp/error/underflow_error)
            - It may be used to report arithmetic underflow errors (that is, situations where the result of a computation is a subnormal floating-point value).

- [C++ Succinctly](https://www.syncfusion.com/succinctly-free-ebooks/cplusplus/)
   - [Resource Acquisition is Initialization](https://www.syncfusion.com/succinctly-free-ebooks/cplusplus/resource-acquisition-is-initialization)
      - Exceptions in C++
      - C++ Standard Library Exceptions

# Java

- [Java Platform, Standard Edition (Java SE) 8](https://docs.oracle.com/javase/8/)
   - [Exception](https://docs.oracle.com/javase/8/docs/api/java/lang/Exception.html)
      - [ReflectiveOperationException](https://docs.oracle.com/javase/8/docs/api/java/lang/ReflectiveOperationException.html)
         - [NoSuchFieldException](https://docs.oracle.com/javase/8/docs/api/java/lang/NoSuchFieldException.html)
         - [NoSuchMethodException](https://docs.oracle.com/javase/8/docs/api/java/lang/NoSuchMethodException.html)
      - [RuntimeException](https://docs.oracle.com/javase/8/docs/api/java/lang/RuntimeException.html)
         - [NoSuchElementException](https://docs.oracle.com/javase/8/docs/api/java/util/NoSuchElementException.html)
         - [NullPointerException](https://docs.oracle.com/javase/8/docs/api/java/lang/NullPointerException.html)

# Microsoft

- [.NET documentation](https://learn.microsoft.com/en-us/dotnet/)
   - [.NET API browser](https://learn.microsoft.com/en-us/dotnet/api/)
      - [InvalidOperationException Class](https://learn.microsoft.com/en-us/dotnet/api/system.invalidoperationexception)
      - [MissingMemberException Class](https://learn.microsoft.com/en-us/dotnet/api/system.missingmemberexception)
      - [MissingFieldException Class](https://learn.microsoft.com/en-us/dotnet/api/system.missingfieldexception)
      - [MissingMethodException Class](https://learn.microsoft.com/en-us/dotnet/api/system.missingmethodexception)
      - [KeyNotFoundException Class](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.keynotfoundexception)

- [Microsoft for Java Developers](https://learn.microsoft.com/en-us/java/)
   - [Java API Browser](https://learn.microsoft.com/en-us/java/api/)
      - [ApiError Class](https://learn.microsoft.com/en-us/java/api/com.azure.resourcemanager.compute.models.apierror)
      - [ErrorResponse Class](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.management.resourcegraph.v2019_04_01.errorresponse)

# Julia

- [The Julia Programming Language](https://julialang.org/)
   - [Julia 1.12 Documentation](https://docs.julialang.org/en/v1/)
      - [Control Flow](https://docs.julialang.org/en/v1/manual/control-flow/)
         - [Built-in Exceptions](https://docs.julialang.org/en/v1/manual/control-flow/#Built-in-Exceptions)
            - `ArgumentError`
               - The arguments passed to a function are invalid.
            - `BoundsError`
            - `CompositeException`
            - `DimensionMismatch`
            - `DivideError`
            - `DomainError`
            - `EOFError`
            - `ErrorException`
            - `FieldError`
            - `InexactError`
            - `InitError`
            - `InterruptException`
            - `InvalidStateException`
            - `KeyError`
            - `LoadError`
            - `OutOfMemoryError`
            - `ReadOnlyMemoryError`
            - `RemoteException`
            - `MethodError`
            - `OverflowError`
            - `Meta.ParseError`
            - `SystemError`
            - `TypeError`
            - `UndefRefError`
            - `UndefVarError`
            - `StringIndexError`

# Python

- [Python.org](https://python.org/)
   - [Python documentation](https://docs.python.org/)
      - [The Python Standard Library](https://docs.python.org/library/)
         - [Built-in Exceptions](https://docs.python.org/library/exceptions.html)
            - [Exception context](https://docs.python.org/3/library/exceptions.html#exception-context)
            - [Inheriting from built-in exceptions](https://docs.python.org/3/library/exceptions.html#inheriting-from-built-in-exceptions)
            - [Base classes](https://docs.python.org/3/library/exceptions.html#base-classes)
            - [Concrete exceptions](https://docs.python.org/3/library/exceptions.html#concrete-exceptions)
               - [OS exceptions](https://docs.python.org/3/library/exceptions.html#os-exceptions)
            - [Warnings](https://docs.python.org/3/library/exceptions.html#warnings)
            - [Exception groups](https://docs.python.org/3/library/exceptions.html#exception-groups)
            - [Exception hierarchy](https://docs.python.org/3/library/exceptions.html#exception-hierarchy)

[Exception hierarchy](https://docs.python.org/3/library/exceptions.html#exception-hierarchy)

The class hierarchy for built-in exceptions is:

```
BaseException
 ├── BaseExceptionGroup
 ├── GeneratorExit
 ├── KeyboardInterrupt
 ├── SystemExit
 └── Exception
      ├── ArithmeticError
      │    ├── FloatingPointError
      │    ├── OverflowError
      │    └── ZeroDivisionError
      ├── AssertionError
      ├── AttributeError
      ├── BufferError
      ├── EOFError
      ├── ExceptionGroup [BaseExceptionGroup]
      ├── ImportError
      │    └── ModuleNotFoundError
      ├── LookupError
      │    ├── IndexError
      │    └── KeyError
      ├── MemoryError
      ├── NameError
      │    └── UnboundLocalError
      ├── OSError
      │    ├── BlockingIOError
      │    ├── ChildProcessError
      │    ├── ConnectionError
      │    │    ├── BrokenPipeError
      │    │    ├── ConnectionAbortedError
      │    │    ├── ConnectionRefusedError
      │    │    └── ConnectionResetError
      │    ├── FileExistsError
      │    ├── FileNotFoundError
      │    ├── InterruptedError
      │    ├── IsADirectoryError
      │    ├── NotADirectoryError
      │    ├── PermissionError
      │    ├── ProcessLookupError
      │    └── TimeoutError
      ├── ReferenceError
      ├── RuntimeError
      │    ├── NotImplementedError
      │    ├── PythonFinalizationError
      │    └── RecursionError
      ├── StopAsyncIteration
      ├── StopIteration
      ├── SyntaxError
      │    └── IndentationError
      │         └── TabError
      ├── SystemError
      ├── TypeError
      ├── ValueError
      │    └── UnicodeError
      │         ├── UnicodeDecodeError
      │         ├── UnicodeEncodeError
      │         └── UnicodeTranslateError
      └── Warning
           ├── BytesWarning
           ├── DeprecationWarning
           ├── EncodingWarning
           ├── FutureWarning
           ├── ImportWarning
           ├── PendingDeprecationWarning
           ├── ResourceWarning
           ├── RuntimeWarning
           ├── SyntaxWarning
           ├── UnicodeWarning
           └── UserWarning
```

# Ruby

- [Ruby QuickRef](https://zenspider.com/ruby/quickref.html)
   - [Language](https://zenspider.com/ruby/quickref.html#language)
      - [Exceptions, Catch, and Throw](https://zenspider.com/ruby/quickref.html#exceptions-catch-and-throw)
