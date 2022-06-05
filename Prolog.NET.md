# Overview
The Prolog.NET language is an implementation of Prolog on the .NET Framework. The motivation behind this project is to porvide a logic programming language for the .NET framework. By combining the logic/declarative nature of Prolog with .NET’s language interoperability, we make use of Prolog an efficient declarative meta-language to reason about the structure and behavior of .NET programs and assemblies.

# Language Design / Compiler Architecture
The Prolog.NET system consists of a Prolog compiler and a runtime environment. The compiler (prologc.exe) is responsible for compiling Prolog programs into either abstract machine code to be executed by the runtime environment or .NET intermediate language executed directly by the .NET Common Language Runtime. The runtime environment is a .NET implementation of a Warren Abstract Machine with an extended instruction set that facilitates interoperability between Prolog and .NET. 

# Code Examples

## Fibonacci Series & Factorial implementation in first-order logic (Prolog)
<script src="https://gist.github.com/ahodroj/1177359.js"></script>


