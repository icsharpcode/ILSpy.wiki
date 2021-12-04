Current language feature status of the master branch is detailed in [#829](https://github.com/icsharpcode/ILSpy/issues/829). The following list shows all completed language versions.

# C# 1
- XmlDoc (see also [#163](https://github.com/icsharpcode/ILSpy/issues/163))
- switch(string) (see [`Switch`](https://github.com/icsharpcode/ILSpy/issues?q=is%3Aissue+label%3ASwitch) tag as well)
- goto case -> [#316](https://github.com/icsharpcode/ILSpy/issues/316)
- params
- unsafe -> [#924](https://github.com/icsharpcode/ILSpy/issues/924)

# [C# 2](https://msdn.microsoft.com/en-us/library/7cz8t42e(v=vs.80).aspx) (VS 2005)
- Generics
- ~~Partial types~~: These are not applicable in decompiled code, as the code is decompiled into exactly one part.
- Anonymous methods
- Iterators
- Nullable types -> [`Nullable<T>`](https://github.com/icsharpcode/ILSpy/issues?q=is%3Aissue+label%3ANullable%3CT%3E)
- Getter/setter separate accessibility
- Method group conversions (delegates)
- Co- and Contra-variance for delegates and interfaces
- Static classes
- Delegate inference

# [C# 3](https://msdn.microsoft.com/en-us/library/bb308966.aspx) (VS 2008)
- Implicitly typed local variables
- Object and collection initializers
- Auto-Implemented properties
- Anonymous types
- Extension methods
- Query expressions
- Lambda expression
- Expression trees
- ~~Partial methods~~:  These are not applicable in decompiled code, as the code is decompiled into exactly one part. 

# [C# 4](https://msdn.microsoft.com/en-us/magazine/ff796223.aspx) (VS 2010)
- Dynamic binding -> #154
- Named arguments -> #950
- Optional arguments -> #1083
- Generic co- and contravariance
- ~~Embedded interop types ("NoPIA")~~: TODO

# [C# 5](https://blogs.msdn.microsoft.com/mvpawardprogram/2012/03/26/an-introduction-to-new-features-in-c-5-0/) (VS 2012)
- Asynchronous methods
- ~~Caller info attributes~~: In general it's not possible to remove the compiler-generated values, because that would require us to produce the exact original source code, which is impossible.

# [C# 6](https://github.com/dotnet/roslyn/wiki/New-Language-Features-in-C%23-6) (VS 2015)
- Compiler-as-a-service (Roslyn)
- ~~Import of static type members into namespace~~: Currently, there are no plans to emit `using static` declarations.
- [x] Exception filters (see #761)
- [x] Await in catch/finally blocks
- [X] Auto property initializers
- [X] Default values for getter-only properties
- [x] Expression-bodied members
- [x] Null propagator (null-conditional operator, succinct null checking)
- [x] String interpolation (see #1012)
- [ ] ~~nameof operator~~
- [x] Dictionary initializer
- [x] Allow 'Add' extension methods in collection initializers

# [C# 7.0](https://blogs.msdn.microsoft.com/dotnet/2017/03/09/new-features-in-c-7-0/) (Visual Studio 2017)
- [x] [Out variables](https://github.com/dotnet/csharplang/blob/master/proposals/csharp-7.0/out-var.md)
- [x] [Pattern matching](https://github.com/dotnet/csharplang/blob/master/proposals/patterns.md) --> #2048
- [x] [Tuples](https://github.com/dotnet/roslyn/blob/master/docs/features/tuples.md) --> #1134
- [x] [Deconstruction](https://github.com/dotnet/roslyn/blob/master/docs/features/deconstruction.md) --> #1832
- [x] [Discards](https://github.com/dotnet/roslyn/blob/master/docs/features/discards.md)
- [x] [Local Functions](https://github.com/dotnet/csharplang/blob/master/proposals/csharp-7.0/local-functions.md)
- [ ] ~~[Binary Literals](https://github.com/dotnet/csharplang/blob/master/proposals/csharp-7.0/binary-literals.md)~~
- [ ] ~~[Digit Separators](https://github.com/dotnet/csharplang/blob/master/proposals/csharp-7.0/digit-separators.md)~~
- [x] Ref returns and locals
- [x] [Generalized async return types](https://github.com/dotnet/roslyn/blob/master/docs/features/task-types.md)
- [ ] ~~More expression-bodied members~~
- [x] [Throw expressions](https://github.com/dotnet/csharplang/blob/master/proposals/csharp-7.0/throw-expression.md)

# [C# 7.1](https://github.com/dotnet/roslyn/blob/master/docs/Language%20Feature%20Status.md#c-71) (Visual Studio 2017 version 15.3)
- [x] [Async main](https://github.com/dotnet/csharplang/blob/master/proposals/csharp-7.1/async-main.md) --> #1023 
- [ ] [Default expressions](https://github.com/dotnet/csharplang/blob/master/proposals/csharp-7.1/target-typed-default.md)
- [x] [Reference assemblies](https://github.com/dotnet/roslyn/blob/master/docs/features/refout.md)
- [ ] ~~[Inferred tuple element names](https://github.com/dotnet/csharplang/blob/master/proposals/csharp-7.1/infer-tuple-names.md)~~
- [ ] [Pattern-matching with generics](https://github.com/dotnet/csharplang/blob/master/proposals/csharp-7.1/generics-pattern-match.md)

# [C# 7.2](https://github.com/dotnet/roslyn/blob/master/docs/Language%20Feature%20Status.md#c-72) (Visual Studio 2017 version 15.4)
- [x] [ref readonly](https://github.com/dotnet/csharplang/blob/master/proposals/csharp-7.2/readonly-ref.md)
- [x] [interior pointer/Span<T>/ref struct](https://github.com/dotnet/csharplang/pull/264)
- [x] [non-trailing named arguments](https://github.com/dotnet/csharplang/blob/master/proposals/csharp-7.2/non-trailing-named-arguments.md)
- [x] [private protected](https://github.com/dotnet/csharplang/blob/master/proposals/csharp-7.2/private-protected.md) (see #1010)
- [x] [conditional ref operator](https://github.com/dotnet/csharplang/blob/master/proposals/csharp-7.2/conditional-ref.md)
- [ ] ~~[Digit separator after base specifier](https://github.com/dotnet/roslyn/pull/20449)~~

# [C# 7.3](https://github.com/dotnet/roslyn/blob/master/docs/Language%20Feature%20Status.md#c-73) (Visual Studio 2017 version 15.7)
- [x] `System.Enum`, `System.Delegate` and [`unmanaged`](https://github.com/dotnet/csharplang/blob/master/proposals/csharp-7.3/blittable.md) constraints.
- [x] [Ref local re-assignment](https://github.com/dotnet/csharplang/blob/master/proposals/csharp-7.3/ref-local-reassignment.md): Ref locals and ref parameters can now be reassigned with the ref assignment operator (`= ref`).
- [x] [Stackalloc initializers](https://github.com/dotnet/csharplang/blob/master/proposals/csharp-7.3/stackalloc-array-initializers.md): Stack-allocated arrays can now be initialized, for example `Span<int> x = stackalloc[] { 1, 2, 3 };`.
- [x] [Indexing movable fixed buffers](https://github.com/dotnet/csharplang/blob/master/proposals/csharp-7.3/indexing-movable-fixed-fields.md): Fixed buffers can be indexed into without first being pinned.
- [x] [Custom `fixed` statement](https://github.com/dotnet/csharplang/blob/master/proposals/csharp-7.3/pattern-based-fixed.md): Types that implement a suitable `GetPinnableReference` can be used in a `fixed` statement.
- [ ] [Improved overload candidates](https://github.com/dotnet/csharplang/blob/master/proposals/csharp-7.3/improved-overload-candidates.md): Some overload resolution candidates can be ruled out early, thus reducing ambiguities.
- [ ] [Expression variables in initializers and queries](https://github.com/dotnet/csharplang/blob/master/proposals/csharp-7.3/expression-variables-in-initializers.md): Expression variables like `out var` and pattern variables are allowed in field initializers, constructor initializers, and LINQ queries.
- [ ] [Tuple comparison](https://github.com/dotnet/csharplang/blob/master/proposals/csharp-7.3/tuple-equality.md): Tuples can now be compared with `==` and `!=`. -> #1822
- [x] [Attributes on backing fields](https://github.com/dotnet/csharplang/blob/master/proposals/csharp-7.3/auto-prop-field-attrs.md): Allows `[field: …]` attributes on an auto-implemented property to target its backing field.

# [C# 8.0](https://github.com/dotnet/roslyn/blob/master/docs/Language%20Feature%20Status.md#c-80) (Visual Studio 2019)
 - [x] [Default Interface Methods](https://github.com/dotnet/csharplang/blob/master/proposals/csharp-8.0/default-interface-methods.md)
 - [x] [Async streams](https://github.com/dotnet/csharplang/blob/master/proposals/csharp-8.0/async-streams.md)
 - [x] `await foreach`
 - [x] [Nullable reference type](https://github.com/dotnet/csharplang/blob/master/proposals/csharp-8.0/nullable-reference-types-specification.md)
 - [x] [Readonly members](https://github.com/dotnet/csharplang/issues/1710)
 - [ ] [Recursive patterns](https://github.com/dotnet/csharplang/blob/master/proposals/csharp-8.0/patterns.md)
 - [x] Switch expressions
 - [x] [Enhanced using](https://github.com/dotnet/csharplang/blob/master/proposals/csharp-8.0/using.md) (`using var ... = ...;`)
 - [x] `await using`
 - [x] Disposable ref struct
 - [x] [Ranges](https://github.com/dotnet/csharplang/blob/master/proposals/csharp-8.0/ranges.md)
 - [ ] [Null-coalescing Assignment](https://github.com/dotnet/csharplang/issues/34)
 - [ ] ~~[Alternative interpolated verbatim strings](https://github.com/dotnet/csharplang/issues/1630)~~
 - [ ] [stackalloc in nested contexts](https://github.com/dotnet/csharplang/issues/1412)
 - [ ] [Unmanaged generic structs](https://github.com/dotnet/csharplang/issues/1744)
 - [x] [Static local functions](https://github.com/dotnet/csharplang/issues/1565)

# [C# 9](https://github.com/dotnet/roslyn/blob/master/docs/Language%20Feature%20Status.md#c-9) (VS 2019 16.8)
- [ ] ~~[Target-typed new](https://github.com/dotnet/csharplang/issues/100)~~
- [x] [Skip locals init](https://github.com/dotnet/csharplang/issues/1738)
- [x] [Lambda discard parameters](https://github.com/dotnet/csharplang/issues/111)
- [x] [Native ints](https://github.com/dotnet/csharplang/issues/435)
- [x] [Attributes on local functions](https://github.com/dotnet/csharplang/issues/1888)
- [x] [Function pointers](https://github.com/dotnet/csharplang/issues/191)
- [ ] [Pattern matching improvements](https://github.com/dotnet/csharplang/issues/2850)
- [ ] ~~[Static lambdas](https://github.com/dotnet/csharplang/issues/275)~~
- [x] [Records](https://github.com/dotnet/csharplang/issues/39) -> #2217
- [ ] [Target-typed conditional](https://github.com/dotnet/csharplang/issues/2460)
- [x] [Covariant Returns](https://github.com/dotnet/csharplang/issues/49) --> #2470
- [x] [Extension GetEnumerator](https://github.com/dotnet/csharplang/issues/3194)
- [x] [Module initializers](https://github.com/dotnet/csharplang/blob/master/proposals/module-initializers.md)
- [ ] ~~[Extending Partial](https://github.com/jaredpar/csharplang/blob/partial/proposals/extending-partial-methods.md)~~
- [ ] ~~[Top-level statements](https://github.com/dotnet/csharplang/blob/master/proposals/top-level-statements.md)~~

# [C# 10](https://github.com/dotnet/roslyn/blob/master/docs/Language%20Feature%20Status.md#c-100) (VS 2022 17.0)
- [ ] [Record structs](https://github.com/dotnet/csharplang/issues/4334)
- [ ] ~~[Global Using Directive](https://github.com/dotnet/csharplang/issues/3428)~~
- [ ] [Improved Definite Assignment](https://github.com/dotnet/csharplang/issues/4465)
- [ ] ~~[Constant Interpolated Strings](https://github.com/dotnet/csharplang/issues/2951)~~
- [ ] [Extended property patterns](https://github.com/dotnet/csharplang/issues/4394)
- [ ] [Sealed record ToString](https://github.com/dotnet/csharplang/issues/4174)
- [ ] ~~[Source Generator V2 APIs](https://github.com/dotnet/roslyn/issues/51257)~~
- [ ] [Mix declarations and variables in deconstruction](https://github.com/dotnet/csharplang/issues/125)
- [ ] [Async method builder override](https://github.com/dotnet/csharplang/issues/1407)
- [ ] ~~[Enhanced `#line` directive](https://github.com/dotnet/csharplang/issues/4747)~~
- [ ] [Lambda improvements](https://github.com/dotnet/csharplang/blob/main/proposals/csharp-10.0/lambda-improvements.md)
- [ ] [Static Abstract Members In Interfaces C# 10 Preview](https://github.com/dotnet/csharplang/issues/4436)
- [ ] [Interpolated string improvements](https://github.com/dotnet/csharplang/issues/4487) 
- [x] [File-scoped namespace](https://github.com/dotnet/csharplang/issues/137)
- [x] [Parameterless struct constructors](https://github.com/dotnet/csharplang/issues/99)
- [ ] ~~[Caller expression attribute](https://github.com/dotnet/csharplang/issues/287)~~