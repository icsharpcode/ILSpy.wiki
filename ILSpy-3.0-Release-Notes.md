Release date: tbd

This release's dominating theme was rearchitecting the underlying decompiler engine. Daniel provided a great write-up of what that all entailed in the [[newdecompiler architecture notes|newdecompiler]] in this Wiki.

The goal for language support was to at least match version 2.4. This was achieved and a lot of "guessing" (which could result in incorrect code) from the old engine was turned into working decompiled C# code. The current state of [language support](https://github.com/icsharpcode/ILSpy/issues/829) is a "living" document that will change over time, and it will give you a good idea where we are at this very moment in time.

Aside from the architectural changes to the decompiler engine, we also went cross-platform with support for .NET Standard in ICSharpCode.Decompiler. This allowed us to move automation tasks from parameters on the WPF UI to a x-plat Linux / Mac / Windows command line application (.NET Core). If a command line application does not allow you enough programmability, there are also PowerShell cmdlets - again, x-plat and for PowerShell on Windows as well as PowerShell Core x-plat.