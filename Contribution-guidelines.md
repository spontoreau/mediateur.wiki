# Contributing

Welcome to the **mediateur** repository 🖖

First of all, thank you for spending some time to improve the project 🙏! 
In this documentation, you will find all the useful information to help you contribute to the project.

[Introduction](#introduction)

[TypeScript](#typescript)

- [Programming style](#programming-style)
- [Naming conventions](#naming-conventions)
- [Code conventions](#typescript-code-conventions)

## <a id="introduction"></a>🏁 Introduction

The following guidelines ensure your contributions respect the project
philosophy, design, conventions and rules.

## <a id="typescript"></a>🏷️ TypeScript

### <a id="programming-style"></a> Programming style

- Don't use classes, except to define errors
- Use type inference as much as possible.
- Don't use **.d.ts** file even for defining type aliases.
- Don't use anonymous types.
- Don't use **generator**.
- Don't resolve **Promise** manually, use **async**/**await** instead.
- Don't use default export.
- All instructions need to be ended with semicolon (**;**).
- Use trailing comma.