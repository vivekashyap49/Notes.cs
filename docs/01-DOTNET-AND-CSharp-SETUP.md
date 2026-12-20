# 01 — .NET, C# and Program Setup

## 1. C# vs .NET vs CLR

These names are related, but they are not the same thing.

- **C#:** The programming language in which you write source code.
- **.NET:** The development platform: runtime, base libraries, SDK, tools and application frameworks.
- **CLR (Common Language Runtime):** The runtime environment that executes managed .NET code. It handles services such as memory management, garbage collection, exception handling and JIT compilation.
- **SDK:** Tools used to create, build, test and publish .NET applications.
- **BCL (Base Class Library):** Reusable types such as String, List<T>, Dictionary<TKey,TValue>, DateTime, File and Console.

### Simplified execution flow

~~~text
Program.cs
   |
   v
C# compiler (Roslyn)
   |
   v
Intermediate Language (IL) + metadata
   |
   v
.NET runtime / CLR
   |
   v
JIT compilation to machine code
   |
   v
Program executes
~~~

C# is compiled. It is not interpreted line-by-line in the same way as a typical scripting language.

## 2. Create and run a console application

Install the .NET SDK, then verify it:

~~~bash
dotnet --version
dotnet --info
~~~

Create a project:

~~~bash
dotnet new console -n CSharpBasics
cd CSharpBasics
dotnet run
~~~

Useful commands:

| Command | Purpose |
|---|---|
| dotnet new console | Create a console project |
| dotnet build | Compile the project |
| dotnet run | Build if needed and execute |
| dotnet clean | Remove build outputs |
| dotnet test | Run tests in a test project |
| dotnet publish -c Release | Prepare deployable output |
| dotnet --list-sdks | List installed SDKs |
| dotnet --list-runtimes | List installed runtimes |

## 3. Basic project structure

~~~text
CSharpBasics/
├── CSharpBasics.csproj
├── Program.cs
├── bin/
└── obj/
~~~

- **Program.cs:** Source code.
- **.csproj:** Project configuration, target framework and build settings.
- **bin/:** Build output.
- **obj/:** Intermediate build files.

Do not manually edit files under bin or obj.

## 4. Traditional program structure

This structure is useful in assessments because the entry point and methods are explicit.

~~~csharp
using System;

namespace MyFirstApp
{
    internal class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Hello, C#!");
        }
    }
}
~~~

- **using System;** imports the System namespace.
- **namespace** groups related types.
- **class Program** defines a class.
- **static void Main(string[] args)** is a traditional application entry point.
- **Console.WriteLine** prints text followed by a new line.

The compiler also supports top-level statements:

~~~csharp
Console.WriteLine("Hello, C#!");
~~~

Both styles are valid. Use the style required by the assessment template.

## 5. Console input and output

~~~csharp
using System;

class Program
{
    static void Main()
    {
        Console.Write("Enter your name: ");
        string name = Console.ReadLine() ?? "";

        Console.Write("Enter your age: ");
        int age = int.Parse(Console.ReadLine() ?? "0");

        Console.WriteLine("Name: " + name);
        Console.WriteLine($"Age: {age}");
    }
}
~~~

- **Write():** Prints without automatically moving to the next line.
- **WriteLine():** Prints and moves to the next line.
- **ReadLine():** Reads one line and returns a string or null.
- **ReadKey():** Reads a key press; usually unnecessary in online assessments.

### Parse vs TryParse

**Parse** throws an exception if the input is invalid. **TryParse** reports failure without throwing a format exception.

~~~csharp
string input = "125";

int value = int.Parse(input);
Console.WriteLine(value);

if (int.TryParse(input, out int safeValue))
{
    Console.WriteLine(safeValue);
}
else
{
    Console.WriteLine("Invalid integer");
}
~~~

**IMPORTANT — IPA CORE:** Know how to read integer, decimal and string input. Pay attention to whether the question uses token-based input or complete lines. A line containing spaces must be read with ReadLine(), not a token reader.

## 6. Namespaces and using directives

A namespace prevents naming conflicts and organises types.

~~~csharp
using System;
using System.Collections.Generic;

namespace CollegeApp
{
    class Student
    {
        public string Name { get; set; } = "";
    }
}
~~~

Common namespaces:

| Namespace | Common types |
|---|---|
| System | Console, String, Math, DateTime, Exception |
| System.Collections.Generic | List, Dictionary, HashSet, Stack, Queue |
| System.Linq | Where, Select, OrderBy, GroupBy, Sum, Average |
| System.IO | File, Directory, StreamReader, StreamWriter |
| System.Text | StringBuilder, Encoding |

## 7. Comments and naming conventions

~~~csharp
// Single-line comment

/*
   Multi-line comment
*/

/// <summary>
/// Calculates the sum of two integers.
/// </summary>
static int Add(int first, int second)
{
    return first + second;
}
~~~

Common C# naming conventions:

- Types and public methods: PascalCase — Student, CalculateAverage().
- Local variables and parameters: camelCase — totalMarks, studentId.
- Private fields: often _camelCase — _balance.
- Constants: often PascalCase — MaxAttempts.

## 8. Build errors vs runtime errors

- **Compile-time error:** Code violates language/compiler rules; the program does not build.
- **Runtime error:** Program builds but fails while executing, for example division by zero or an invalid array index.
- **Logical error:** Program runs but produces the wrong answer.

For IPA practice, a logical error is often the hardest to find. Test edge cases, not only the sample input.
