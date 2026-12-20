# C# Notes — Basic to Advanced

A structured C# and .NET learning repository for beginners, placement preparation, TCS ILP and IPA-style coding assessments.

The goal is to help you move from **zero C# knowledge** to confidently writing object-oriented programs, using collections, solving data-processing problems and understanding modern .NET concepts.

## Start here

**[Open the learning roadmap](docs/00-START-HERE-ROADMAP.md)**

Read the chapters in order. Each chapter contains explanations, C# examples, common mistakes and practice guidance. The notes use beginner-friendly explanations first, then move towards advanced concepts.

## Table of contents

| # | Chapter | What it covers |
|---:|---|---|
| 00 | [Start Here & Roadmap](docs/00-START-HERE-ROADMAP.md) | Learning order, priority labels and IPA strategy |
| 01 | [.NET, C# & Setup](docs/01-DOTNET-AND-CSharp-SETUP.md) | C# vs .NET vs CLR, SDK, project structure, console I/O |
| 02 | [Variables, Data Types & Operators](docs/02-VARIABLES-DATATYPES-OPERATORS.md) | Types, casting, value/reference types, operators |
| 03 | [Conditions, Loops & Input](docs/03-CONDITIONS-LOOPS-INPUT.md) | if/else, switch, for, while, foreach, input handling |
| 04 | [Methods & Arrays](docs/04-METHODS-ARRAYS.md) | Return types, parameters, arrays, searching and sorting |
| 05 | [Strings & StringBuilder](docs/05-STRINGS-AND-STRINGBUILDER.md) | String operations, comparison, frequency, palindrome, compression |
| 06 | [OOP: Classes, Objects & Constructors](docs/06-OOP-CLASSES-OBJECTS-CONSTRUCTORS-PROPERTIES.md) | Fields, properties, constructors, access modifiers, static |
| 07 | [OOP: Four Pillars, Inheritance & Polymorphism](docs/07-OOP-PILLARS-INHERITANCE-POLYMORPHISM.md) | Encapsulation, inheritance, overloading, overriding |
| 08 | [Abstraction, Interfaces & Types](docs/08-ABSTRACTION-INTERFACES-STRUCTS-ENUMS.md) | Abstract classes, interfaces, structs, records, enums |
| 09 | [Generics & Collections: List](docs/09-GENERICS-AND-COLLECTIONS-LIST.md) | Generics, List<T>, arrays vs lists, collection interfaces |
| 10 | [Dictionary, HashSet, Stack & Queue](docs/10-DICTIONARY-HASHSET-STACK-QUEUE.md) | Key/value lookup, uniqueness, LIFO, FIFO and complexity |
| 11 | [LINQ: Filter, Sort, Group & Aggregate](docs/11-LINQ-FILTER-SORT-GROUP-AGGREGATE.md) | Where, Select, OrderBy, GroupBy, Sum, Average, Min, Max |
| 12 | [Exception Handling](docs/12-EXCEPTION-HANDLING.md) | try/catch/finally, throw, custom exceptions |
| 13 | [Delegates, Lambdas & Events](docs/13-DELEGATES-LAMBDAS-EVENTS.md) | Action, Func, Predicate, delegates and events |
| 14 | [File I/O & JSON](docs/14-FILE-IO-AND-JSON.md) | Files, streams, disposal and JSON serialization |
| 15 | [Advanced C# Concepts](docs/15-ADVANCED-CSharp-CONCEPTS.md) | Nullable types, pattern matching, async/await, GC, reflection |
| 16 | [IPA Algorithms & Patterns](docs/16-IPA-ALGORITHMS-AND-PATTERNS.md) | Filter, min/max, average, count, second distinct, edge cases |
| 17 | [IPA-by-IPA Concept Map](docs/17-IPA-BY-IPA-CONCEPT-MAP.md) | Maps all 54 available IPA folders to their models, methods and concepts |
| 17A | [Java-to-C# Quick Cheat Sheet](docs/17-JAVA-TO-CSharp-CHEATSHEET.md) | Fast syntax conversion and common Java-to-C# mistakes |
| 18 | [IPA Question Pattern Map](docs/18-IPA-QUESTION-MAP.md) | Maps the discussed question families to reusable approaches |
| 18A | [Detailed Java-to-C# Translation Guide](docs/18-JAVA-TO-CSHARP-TRANSLATION-GUIDE.md) | Detailed input, collections, LINQ, inheritance and exception conversions |
| 19 | [Revision, Interview Questions & MCQs](docs/19-REVISION-INTERVIEW-MCQS.md) | Theory revision and self-test |
| 20 | [Practice Set with Solutions](docs/20-PRACTICE-SET-WITH-SOLUTIONS.md) | 15 coding exercises with solutions |
| 21 | [OOP Relationships & SOLID](docs/21-OOP-RELATIONSHIPS-SOLID.md) | Association, aggregation, composition, coupling and SOLID |
| 22 | [Equality, Comparison & Comparers](docs/22-EQUALITY-COMPARISON-COMPARERS.md) | Equals, GetHashCode, IComparable, IComparer and custom equality |
| 23 | [IPA-by-IPA Concept Map](docs/23-IPA-BY-IPA-CONCEPT-MAP.md) | Exact method names and concepts for all 54 available IPA folders |
| 24 | [Detailed Java-to-C# Translation Guide](docs/24-JAVA-TO-CSHARP-TRANSLATION-GUIDE.md) | Input, types, arrays, collections, LINQ, OOP, exceptions and formatting conversion |

## Additional IPA-specific references

- [Exact IPA-by-IPA concept map](docs/23-IPA-BY-IPA-CONCEPT-MAP.md) maps the method names and patterns in all 54 available IPA folders. It also distinguishes concepts present in the code from broader .NET topics.
- [Detailed Java-to-C# translation guide](docs/24-JAVA-TO-CSHARP-TRANSLATION-GUIDE.md) is useful when you understand a Java solution but need to write the equivalent C# code.

## How to read the priority labels

- **IMPORTANT — ASKED IN IPA:** Marks question patterns directly represented in the IPA preparation set and the existing IPA practice material.
- **IMPORTANT — IPA CORE:** Marks foundational concepts repeatedly needed to solve those questions.
- **ADVANCED / EXTRA:** Useful for professional .NET work and interviews, but not the first assessment priority.

These labels are preparation guidance, not a guarantee that every TCS assessment asks every topic.

## Highest-priority topics for OOP + Collections assessments

1. Class, object, constructor, fields and properties.
2. Arrays of objects.
3. Methods, parameters and exact return types.
4. for and foreach loops; if/else and multiple conditions.
5. String comparison, especially case-insensitive comparison.
6. List<T>, Dictionary<TKey,TValue> and HashSet<T>.
7. Filtering, sorting, min/max, sum, average and count.
8. Second distinct highest/lowest values.
9. LINQ: Where, Select, OrderBy, Distinct, GroupBy and aggregates.
10. Empty-result handling, duplicate values and output formatting.

**Important:** Your existing TCS IPA solutions use arrays and loops in many places. Do not assume every problem requires LINQ or Dictionary. Learn the underlying logic first, then choose the simplest data structure that matches the question.

## Run C# code

Install the .NET SDK and check it:

~~~bash
dotnet --version
~~~

Create and run a console application:

~~~bash
dotnet new console -n CSharpPractice
cd CSharpPractice
dotnet run
~~~

Build without running:

~~~bash
dotnet build
~~~

Many code blocks in the notes are focused snippets (a method, class or concept), not standalone applications. Put them inside a console project and add the required using directives when practising.

## Related practice repository

- [TCS IPA C# Solutions](https://github.com/vivekashyap49/TCS-IPA-.cs) — 54 available IPA folders plus 71 standalone practice programs. IPA47 is not present in the source repository.
- [OOP in Java](https://github.com/vivekashyap49/oops_in_java) — a reference for the phase-wise, detailed teaching style used while organising these notes.
- [Cognizant Technical Assessment](https://github.com/vivekashyap49/Cognizant-Technical-Assessment) — a reference for theory + code + practice-oriented preparation.

## Official documentation

- [Microsoft C# guide](https://learn.microsoft.com/dotnet/csharp/)
- [C# programming concepts](https://learn.microsoft.com/dotnet/csharp/programming-guide/)
- [C# collections](https://learn.microsoft.com/dotnet/csharp/programming-guide/concepts/collections)
- [LINQ in C#](https://learn.microsoft.com/dotnet/csharp/fundamentals/statements/linq)
- [.NET documentation](https://learn.microsoft.com/dotnet/)

## Compatibility

Examples target **.NET 8 / C# 12** unless a chapter explicitly identifies a newer feature. This keeps the core examples compatible with a widely used modern .NET environment. Check your training machine's SDK/compiler version before using newer language features.
