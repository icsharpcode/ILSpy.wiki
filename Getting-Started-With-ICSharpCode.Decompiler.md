**Note: Please refer to the [Xamarin workbook](https://github.com/icsharpcode/ILSpy/blob/master/DecompilerNuGetDemos.workbook) for always up-to-date samples.**

1) Create a new project and add the `ICSharpCode.Decompiler` nuget to your project.
2) Add the following usings to your code:

```cs
using ICSharpCode.Decompiler;
using ICSharpCode.Decompiler.CSharp;
using ICSharpCode.Decompiler.TypeSystem;
```

3) Now you can open an assembly file for decompilation with default settings:

```cs
var decompiler = new CSharpDecompiler(fileName, new DecompilerSettings());
```

4) You can either decompile a type or member to a `SyntaxTree` (for further processing) by using the `Decompile*`overloads or to a string using the `Decompile*AsString` overloads.

* If you want to decompile a specific type by name, you can use `DecompileType*(FullTypeName)`:

The `FullTypeName(string)` supports reflection syntax.

```cs
var decompiler = new CSharpDecompiler("Demo.ConsoleApp.exe", new DecompilerSettings());
var name = new FullTypeName("Demo.ConsoleApp.Test+NestedClassTest");
Console.WriteLine(decompiler.DecompileTypeAsString(name));
```

* If you want to decompile one single member:

```cs
var decompiler = new CSharpDecompiler("Demo.ConsoleApp.exe", new DecompilerSettings());
var name = new FullTypeName("Demo.ConsoleApp.Test+NestedClassTest");
ITypeDefinition typeInfo = decompiler.TypeSystem.MainModule.Compilation.FindType(name).GetDefinition();
var tokenOfFirstMethod = typeInfo.Methods.First().MetadataToken;
Console.WriteLine(decompiler.DecompileAsString(tokenOfFirstMethod));
```

* If you need access to low-level metadata tables:

```cs
ITypeDefinition type = decompiler.TypeSystem.FindType(nameOfUniResolver).GetDefinition();
var module = type.ParentModule.PEFile;
```

* Get the child namespaces:

```cs
var icsdns = decompiler.TypeSystem.RootNamespace;
foreach (var ns in icsdns.ChildNamespaces) Console.WriteLine(ns.FullName);
```

* Get types in a single namespace:

```cs
// ICSharpCode.Decompiler.TypeSystem is the first namespace
var typesInNamespace = icsdns.ChildNamespaces.First().Types;
```
