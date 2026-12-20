# 15 — Advanced C# Concepts and .NET Runtime Basics

This chapter is a second-pass reference. Learn the fundamentals, OOP and Collections before spending significant time here.

## 1. var, object and dynamic

### var

var tells the compiler to infer the variable's type from its initial value. The type is still fixed at compile time.

~~~csharp
var count = 10;       // int
var name = "Asha";    // string
// count = "ten";     // compile-time error
~~~

### object

object is the common base type of all C# types. Value types assigned to object are boxed.

~~~csharp
object value = 10;
int number = (int)value;
~~~

### dynamic

dynamic defers member/type checking until runtime.

~~~csharp
dynamic value = 10;
value = "Hello";
Console.WriteLine(value);
~~~

Use dynamic only when runtime flexibility is required. Prefer static typing for normal application code.

## 2. Nullable value types and nullable reference types

~~~csharp
int? age = null;

if (age.HasValue)
    Console.WriteLine(age.Value);

int actualAge = age ?? 0;
~~~

Nullable value types use Nullable<T> syntax, shortened to T?.

Nullable reference types help the compiler warn about possible null references:

~~~csharp
string? optionalName = null;
string requiredName = "Asha";

Console.WriteLine(optionalName?.Length ?? 0);
~~~

The null-forgiving operator ! suppresses a compiler warning; it does not check or fix null at runtime.

## 3. Boxing and unboxing

Boxing converts a value type to object or an implemented interface type. Unboxing converts it back.

~~~csharp
int number = 25;
object boxed = number;    // boxing
int restored = (int)boxed; // unboxing
~~~

Unboxing requires the correct underlying value type. Incorrect casts can throw InvalidCastException.

Generics avoid much unnecessary boxing when working with value types.

## 4. Tuples

Tuples let a method return multiple values without defining a separate model class.

~~~csharp
static (int Min, int Max) FindMinMax(int[] values)
{
    return (values.Min(), values.Max());
}

var result = FindMinMax(new int[] { 3, 1, 9, 4 });

Console.WriteLine(result.Min);
Console.WriteLine(result.Max);
~~~

Use a named model class when the data has meaningful identity or needs to be reused throughout the application.

## 5. Pattern matching

~~~csharp
object value = "CSharp";

if (value is string text)
{
    Console.WriteLine(text.Length);
}
~~~

Switch pattern:

~~~csharp
static string Describe(object value)
{
    return value switch
    {
        int number when number > 0 => "Positive integer",
        int => "Zero or negative integer",
        string text => $"Text with {text.Length} characters",
        null => "Null",
        _ => "Other type"
    };
}
~~~

Pattern matching can make type checks and conditional logic clearer.

## 6. Expression-bodied members

~~~csharp
static int Square(int number) => number * number;

class Person
{
    public string Name { get; set; } = "";
    public string DisplayName => $"Person: {Name}";
}
~~~

Use this syntax for short expressions. Use a normal block when the logic needs several steps.

## 7. Extension methods

An extension method adds a method-like call to an existing type without modifying that type.

~~~csharp
static class StringExtensions
{
    public static bool IsBlank(this string? value)
    {
        return string.IsNullOrWhiteSpace(value);
    }
}

string? text = " ";
Console.WriteLine(text.IsBlank());
~~~

The first parameter uses this. Extension methods are static methods called with instance-style syntax.

## 8. Iterators and yield return

An iterator produces values one at a time.

~~~csharp
static IEnumerable<int> GetEvenNumbers(int start, int end)
{
    for (int number = start; number <= end; number++)
    {
        if (number % 2 == 0)
            yield return number;
    }
}

foreach (int number in GetEvenNumbers(1, 10))
    Console.WriteLine(number);
~~~

yield return returns one value and pauses the iterator until the next item is requested. yield break ends iteration.

## 9. async and await

Asynchronous programming allows an operation to be awaited without blocking the current thread while it is waiting for I/O.

~~~csharp
using System;
using System.IO;
using System.Threading.Tasks;

class Program
{
    static async Task<string> ReadFileAsync(string path)
    {
        return await File.ReadAllTextAsync(path);
    }

    static async Task Main()
    {
        string content = await ReadFileAsync("notes.txt");
        Console.WriteLine(content);
    }
}
~~~

Important:
- async marks a method that can use await.
- await waits asynchronously for a Task or Task<T>.
- Task represents an asynchronous operation.
- Task<T> represents an operation that eventually produces a T.
- async does not automatically mean a new thread is created.
- Avoid async void except for event handlers.

## 10. Task.WhenAll

~~~csharp
Task<string> first = File.ReadAllTextAsync("a.txt");
Task<string> second = File.ReadAllTextAsync("b.txt");

string[] contents = await Task.WhenAll(first, second);
~~~

When operations are independent, awaiting them together can reduce total waiting time.

## 11. IDisposable and using

Some objects hold external resources such as file handles or database connections. IDisposable provides a Dispose method for cleanup.

~~~csharp
using (StreamReader reader = new StreamReader("notes.txt"))
{
    Console.WriteLine(reader.ReadLine());
}
~~~

Modern using declaration:

~~~csharp
using StreamReader reader = new StreamReader("notes.txt");
Console.WriteLine(reader.ReadLine());
~~~

The compiler ensures Dispose is called when execution leaves the scope, including exceptional exit.

## 12. Garbage collection

The .NET garbage collector automatically reclaims memory used by managed objects that are no longer reachable.

Key ideas:
- You normally do not manually free managed object memory.
- GC manages managed heap memory.
- IDisposable is still important for timely release of external resources.
- Finalizers are not a replacement for deterministic disposal.

## 13. Generics constraints

A constraint limits the types that can be used for a generic parameter.

~~~csharp
static T CreateDefault<T>() where T : new()
{
    return new T();
}
~~~

Common constraints:
- where T : class — reference type.
- where T : struct — non-nullable value type.
- where T : notnull — non-nullable type.
- where T : new() — public parameterless constructor.
- where T : SomeBase — derives from a base type.
- where T : ISomeInterface — implements an interface.

## 14. Reflection

Reflection inspects type metadata at runtime.

~~~csharp
Type type = typeof(string);

Console.WriteLine(type.Name);
Console.WriteLine(type.FullName);
~~~

Reflection is used by serializers, dependency injection containers, test frameworks and tooling. It is not a first-priority IPA topic.

## 15. Memory and performance: a brief view

- Avoid unnecessary repeated allocations in performance-sensitive loops.
- Use StringBuilder for repeated large string construction.
- Choose the correct collection for the operation.
- Prefer efficient algorithms over premature micro-optimisation.
- Span<T> and Memory<T> are advanced tools for working with memory without unnecessary copying; learn them after normal arrays and collections.

## 16. Priority guide

| Concept | Priority |
|---|---|
| var, nullable values, tuples | Useful |
| lambda and extension methods | Useful |
| async/await and Task | Important for .NET work |
| IDisposable and using | Important for real applications |
| GC and boxing | Theory/interview |
| reflection, Span<T>, advanced constraints | Advanced / extra |
