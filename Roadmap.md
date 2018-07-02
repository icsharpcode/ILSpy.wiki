Current language feature status of the master branch is detailled in [issue #829](https://github.com/icsharpcode/ILSpy/issues/829).

# History Overview

| Release Date | Version | Description |
|-------------:|---------|-------------|
| 24th June 2018 | 3.2.0 RC | Last release candidate of 3.2 ([changelog](https://github.com/icsharpcode/ILSpy/releases/tag/v3.2-rc)) |
1st July 2018 | 3.2.0 | Final release of 3.2 ([changelog](https://github.com/icsharpcode/ILSpy/releases/tag/v3.2.0)) |
| Fall/Winter 2018 | 4.0.0 | Next major release with architectural changes to leverage better performance and improved correctness. |

# Plans
## 4.0.0
### Architectural Changes

* Move metadata layer from Mono.Cecil to System.Reflection.Metadata (SRM): This will greatly reduce the memory footprint of both, ILSpy and the Decompiler engine.
* Implementation of a new "Type System" representation based on SRM.
* All public APIs use the new "Type System".

### New Features
* Generate PDB files from assemblies (in both ILSpy and the Visual Studio AddIn)

### Language Features
* tbd

### Ideas
...