# Metaphrase

[![Publish Action](https://github.com/newbitlabs/Metaphrase/actions/workflows/publish.yaml/badge.svg)](https://github.com/newbitlabs/Metaphrase/actions/workflows/publish.yaml)
[![License](https://img.shields.io/github/license/newbitlabs/Metaphrase?style=flat)](https://github.com/newbitlabs/Metaphrase/blob/main/LICENSE)
[![.NET 8](https://img.shields.io/badge/.NET%208-%23512bd4?style=flat)](https://dotnet.microsoft.com/)
[![.NET 9](https://img.shields.io/badge/.NET%209-%23512bd4?style=flat)](https://dotnet.microsoft.com/)
[![.NET 10](https://img.shields.io/badge/.NET%2010-%23512bd4?style=flat)](https://dotnet.microsoft.com/)
[![.NET 11](https://img.shields.io/badge/.NET%2011-%23512bd4?style=flat)](https://dotnet.microsoft.com/)
[![Downloads](https://img.shields.io/nuget/dt/Metaphrase?style=flat)](https://www.nuget.org/packages/Metaphrase/)

A C# port of the [ngx-translate](https://github.com/ngx-translate/core). The port is not one to one and also aims to be more C# friendly where possible.

The library provides you with a `TranslateService` which combined with a `TranslateLoader` (HttpLoader built in) enables you to load, compile and display your translations. You format the strings keys. For a much stronger formatting a package that uses the awesome [SmartFormat](https://github.com/axuno/SmartFormat/) project is provided.

## Packages

| Package | Stable | Pre |
|:--|:--|:--|
| **Metaphrase** | [![Metaphrase](https://img.shields.io/nuget/v/Metaphrase)](https://www.nuget.org/packages/Metaphrase) | [![Metaphrase](https://img.shields.io/nuget/vpre/Metaphrase)](https://www.nuget.org/packages/Metaphrase) |
| **Metaphrase.SmartFormat** | [![Metaphrase.SmartFormat](https://img.shields.io/nuget/v/Metaphrase.SmartFormat)](https://www.nuget.org/packages/Metaphrase.SmartFormat) | [![Metaphrase.SmartFormat](https://img.shields.io/nuget/vpre/Metaphrase.SmartFormat)](https://www.nuget.org/packages/Metaphrase.SmartFormat) |

# Usage

Description
- Metaphrase
    - Contains the `abstractions`, `defaults`, `primitives`, `http loader` and the `service`.
- Metaphrase.SmartFormat
    - Contains the `SmartFormatParser`.

Installation:
- `Metaphrase` in projects that you want to use the service or any of the primitives.
- `Metaphrase.SmartFormat` in projects that use the service and you want to replace the default parser.

# Getting Started

The section will describe how to get started with Translate in a `Blazor Wasm` using the `HttpLoader` storing the language files at `wwwroot/i18n`.

1. Add the `Metaphrase` package.
```console
dotnet add package Metaphrase
```
2. Add the appropriate services to the service provider.
```csharp
services.AddScoped(sp => new HttpClient() { BaseAddress = new Uri(builder.HostEnvironment.BaseAddress) });
services.AddScoped<TranslateLoader, TranslateHttpLoader>(); // This will use the default options
services.AddScoped<TranslateService>(); // This will use the default parser
```
3. Use the service

`TranslateService` also supports a "pipe" syntax to get your translation values.

For the translation `key: hello` and `value: Hello` you can do:
```csharp
translate.Instant("hello") // prints "Hello"
translate | "hello" // prints "Hello"
```

For the translation `key: welcome`, `value: Welcome {user}!` and `param: user`.
```csharp
translate.Instant("welcome", new { user = "panos" }) // prints "Welcome panos!"
translate | "welcome" | new { user = "panos" } // prints "Welcome panos!"
```

# Contributing

For general contribution information you can read the [New Bit Labs Contributing document](https://github.com/newbitlabs/.github/blob/main/CONTRIBUTING.md).

## Local Development

To develop you need:
1. .NET 11 SDK (version in `global.json`).
2. .NET 8, 9 and 10 runtimes, to run the tests on every target framework.
3. Visual Studio or VS Code with the C# extension.
4. Configured your IDE for the [TUnit](https://tunit.dev/) library.

Build, test and pack with the Cake file `cake.cs`:
```console
dotnet cake.cs --target=build
dotnet cake.cs --target=test
dotnet cake.cs --target=pack
dotnet cake.cs --target=pull-request
```
- `pack` writes the packages to `packages/`.
- `pull-request` builds and tests, as the Pull Request workflow does.
