# 24 — Java to C# Translation Guide for IPA Problems

Your existing IPA solutions were converted from Java to C#. This chapter explains the language differences that matter most when you understand a Java solution and rewrite it in C#.

## 1. Basic type mapping

| Java | C# | Notes |
|---|---|---|
| int | int | Same common 32-bit integer type |
| long | long | Use L suffix for a long literal when needed |
| double | double | Same common floating-point type |
| float | float | C# float literals usually need F suffix |
| boolean | bool | C# keyword is bool |
| char | char | Single UTF-16 code unit |
| String | string | C# keyword alias for System.String |
| void | void | Same meaning |
| Object | object | C# keyword alias for System.Object |
| ArrayList<T> | List<T> | Generic resizable list |
| HashMap<K,V> | Dictionary<K,V> | Key/value collection |
| HashSet<T> | HashSet<T> | Stores unique values |

~~~csharp
int age = 22;
long population = 1400000000L;
double score = 87.5;
float rate = 2.5F;
bool isActive = true;
char grade = 'A';
string name = "Vivek";
~~~

## 2. Program entry point

Java:

~~~java
public static void main(String[] args) {
    System.out.println("Hello");
}
~~~

C#:

~~~csharp
public static void Main(string[] args)
{
    Console.WriteLine("Hello");
}
~~~

C# commonly uses a Program class and Main method in traditional console assessment solutions. Modern C# also supports top-level statements.

## 3. Input and output

| Java | C# |
|---|---|
| System.out.print(x) | Console.Write(x) |
| System.out.println(x) | Console.WriteLine(x) |
| Scanner.nextInt() | int.Parse(Console.ReadLine()) or TryParse |
| Scanner.nextDouble() | double.Parse(Console.ReadLine()) |
| Scanner.nextLine() | Console.ReadLine() |
| System.out.printf(...) | Console.WriteLine(string.Format(...)) or interpolation |

Robust C# input:

~~~csharp
Console.Write("Enter age: ");

if (int.TryParse(Console.ReadLine(), out int age))
{
    Console.WriteLine($"Age = {age}");
}
else
{
    Console.WriteLine("Invalid input");
}
~~~

### Important Scanner vs ReadLine difference

Java Scanner has token-reading methods such as nextInt() and line-reading methods such as nextLine(). C# Console.ReadLine() always reads a complete line.

If an assessment input contains a mixture of tokens and lines, plan the input-reading logic carefully. Reading a token and then immediately reading a line can produce an empty line if the remaining newline is not consumed.

Your companion IPA repository contains a small Scanner compatibility helper in many converted files. It supports Java-like nextInt(), nextDouble(), next() and nextLine() behaviour. Understand what it does, but do not assume every new C# program needs that helper.

## 4. String comparison

Java:

~~~java
name.equalsIgnoreCase(searchName)
~~~

C#:

~~~csharp
string.Equals(
    name,
    searchName,
    StringComparison.OrdinalIgnoreCase)
~~~

Java:

~~~java
name.equals(searchName)
~~~

C#:

~~~csharp
string.Equals(name, searchName)
~~~

**IMPORTANT — ASKED IN IPA:** Several IPA questions search by brand, type, address, genre, disease, OS, artist or name without considering case. Use StringComparison.OrdinalIgnoreCase when that is the requirement.

## 5. Arrays

Java:

~~~java
int[] numbers = new int[5];
int size = numbers.length;
~~~

C#:

~~~csharp
int[] numbers = new int[5];
int size = numbers.Length;
~~~

Differences:
- Java array length is a field: length.
- C# array length is a property: Length.
- C# arrays also start at index zero.
- C# Array.Resize(ref array, newLength) can create a resized array and copy the existing values.

~~~csharp
int[] numbers = { 10, 20 };
Array.Resize(ref numbers, 4);
~~~

## 6. ArrayList and List<T>

Java:

~~~java
ArrayList<String> names = new ArrayList<>();
names.add("Amit");
names.add("Riya");
System.out.println(names.size());
~~~

C#:

~~~csharp
List<string> names = new List<string>();
names.Add("Amit");
names.Add("Riya");
Console.WriteLine(names.Count);
~~~

Differences:
- Java ArrayList uses size().
- C# List<T> uses Count.
- Java add() becomes C# Add().
- Java remove() becomes C# Remove() or RemoveAt().
- C# arrays use Length; List<T> uses Count.

## 7. HashMap and Dictionary

Java:

~~~java
Map<String, Integer> marks = new HashMap<>();
marks.put("Amit", 90);
int score = marks.get("Amit");
~~~

C#:

~~~csharp
Dictionary<string, int> marks = new Dictionary<string, int>();
marks["Amit"] = 90;
int score = marks["Amit"];
~~~

Safer lookup:

~~~csharp
if (marks.TryGetValue("Amit", out int score))
{
    Console.WriteLine(score);
}
~~~

Use Dictionary when you need key/value lookup. Use HashSet when you only need uniqueness and membership checks.

## 8. Java streams and LINQ

Java:

~~~java
List<Footwear> result = footwear.stream()
    .filter(x -> x.getName().equalsIgnoreCase(brand))
    .sorted(Comparator.comparingInt(Footwear::getPrice).reversed())
    .collect(Collectors.toList());
~~~

C#:

~~~csharp
Footwear[] result = footwear
    .Where(x => string.Equals(
        x.getName(), brand, StringComparison.OrdinalIgnoreCase))
    .OrderByDescending(x => x.getPrice())
    .ToArray();
~~~

Common mapping:

| Java Stream | C# LINQ |
|---|---|
| filter(predicate) | Where(predicate) |
| map(transform) | Select(transform) |
| sorted() | OrderBy(...) |
| sorted(comparator) | OrderBy(...) / OrderByDescending(...) |
| distinct() | Distinct() |
| count() | Count() |
| collect(toList()) | ToList() |
| collect(toList()) for array result | ToArray() |
| anyMatch(predicate) | Any(predicate) |
| allMatch(predicate) | All(predicate) |

C# LINQ extension methods usually require System.Linq when implicit usings are disabled.

## 9. Sorting objects

Java comparator:

~~~java
Arrays.sort(books, Comparator.comparingDouble(Book::getPrice));
~~~

C# comparison:

~~~csharp
Array.Sort(books, (a, b) =>
    a.getPrice().CompareTo(b.getPrice()));
~~~

C# LINQ:

~~~csharp
Book[] sorted = books
    .OrderBy(book => book.getPrice())
    .ToArray();
~~~

Difference:
- Array.Sort changes the original array.
- OrderBy creates an ordered sequence and does not change the source array.

## 10. Inheritance

Java:

~~~java
class Student extends Person {
    Student(String name) {
        super(name);
    }
}
~~~

C#:

~~~csharp
class Student : Person
{
    public Student(string name) : base(name)
    {
    }
}
~~~

- Java extends becomes C# colon syntax.
- Java super(...) becomes C# base(...).
- Java implements becomes a C# interface name after the colon.
- C# uses virtual in the base member and override in the derived class for runtime polymorphism.

## 11. Getters and setters

Java style:

~~~java
private int id;

public int getId() {
    return id;
}

public void setId(int id) {
    this.id = id;
}
~~~

C# can preserve the same method names:

~~~csharp
private int id;

public int getId()
{
    return id;
}

public void setId(int id)
{
    this.id = id;
}
~~~

Idiomatic C# property:

~~~csharp
public int Id { get; set; }
~~~

For an IPA question, follow the required class structure and method signatures. If the provided starter code expects getId(), do not rename it to Id.

## 12. Exceptions

Java:

~~~java
try {
    transfer();
} catch (InsufficientBalanceException ex) {
    System.out.println(ex.getMessage());
}
~~~

C#:

~~~csharp
try
{
    Transfer();
}
catch (InsufficientBalanceException ex)
{
    Console.WriteLine(ex.Message);
}
~~~

Custom exception:

~~~csharp
class InsufficientBalanceException : Exception
{
    public InsufficientBalanceException(string message)
        : base(message)
    {
    }
}
~~~

C# does not have Java-style checked exceptions. Methods do not declare a throws clause.

**IMPORTANT — ASKED IN IPA:** IPA50 defines InsufficientBalanceException, throws it when the source account does not have enough balance, and catches it in Main.

## 13. Date and time

Java:

~~~java
LocalDateTime.now()
~~~

C#:

~~~csharp
DateTime.Now
~~~

For a stable output format:

~~~csharp
using System.Globalization;

string timestamp = DateTime.Now.ToString(
    "yyyy-MM-dd HH:mm:ss",
    CultureInfo.InvariantCulture);
~~~

IPA50 uses DateTime to create a transaction timestamp.

## 14. Number formatting

Java:

~~~java
System.out.printf("%.2f", amount);
~~~

C#:

~~~csharp
Console.WriteLine(amount.ToString("F2", CultureInfo.InvariantCulture));
~~~

Or:

~~~csharp
Console.WriteLine($"{amount:F2}");
~~~

The format specifier controls decimal places. CultureInfo.InvariantCulture prevents locale-specific decimal separators.

## 15. Common Java-to-C# mistakes

| Mistake | Correct C# approach |
|---|---|
| Using length() for a string | Use Length |
| Using length for an array | Use Length property |
| Using size() for List<T> | Use Count |
| Using equalsIgnoreCase | Use string.Equals with OrdinalIgnoreCase |
| Using extends | Use colon syntax |
| Using super(...) | Use base(...) |
| Using System.out.println | Use Console.WriteLine |
| Using ArrayList without generic type | Prefer List<T> |
| Comparing strings with case-sensitive == | Use the required StringComparison |
| Returning a List when method requires an array | Use ToArray() |
| Forgetting numeric culture | Use invariant parsing/formatting where output must be stable |

## 16. What to copy and what not to copy

When translating a Java algorithm:
- Preserve the problem logic, method contract and expected result.
- Replace Java-specific APIs with C# equivalents.
- Use C# properties and collections where appropriate.
- Do not mechanically translate every line if a clearer C# solution exists.
- Do not change the required method signature or output format.

The existing IPA solutions include JavaCompat helper code because they preserve some Java formatting and input behaviour. That is useful for conversion compatibility, but idiomatic C# is preferable when writing a new solution from scratch.
