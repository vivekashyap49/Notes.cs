# 17 — Java to C# Conversion Cheat Sheet

This chapter is especially useful when you understand Java logic but need to write the same solution in C#.

## 1. Basic syntax mapping

| Java | C# |
|---|---|
| System.out.println(x); | Console.WriteLine(x); |
| System.out.print(x); | Console.Write(x); |
| String | string |
| boolean | bool |
| Integer.parseInt(s) | int.Parse(s) |
| Double.parseDouble(s) | double.Parse(s) |
| arr.length | arr.Length |
| list.size() | list.Count |
| str.length() | str.Length |
| str.charAt(i) | str[i] |
| str.substring(a, b) | str.Substring(a, b - a) for equivalent Java end-index usage |
| Arrays.sort(arr) | Array.Sort(arr) |
| Collections.sort(list) | list.Sort() |
| Math.max(a, b) | Math.Max(a, b) |
| Math.min(a, b) | Math.Min(a, b) |
| null | null |
| this.field | this.Field or this._field |
| super(...) | base(...) |
| extends Base | : Base |
| implements I | : I |
| @Override | override keyword |
| final class | sealed class |
| abstract class | abstract class |
| interface I | interface I |

## 2. Main method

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

C# method names are case-sensitive. Main and main are different identifiers.

## 3. String comparison

Java:

~~~java
first.equalsIgnoreCase(second)
~~~

C#:

~~~csharp
string.Equals(first, second, StringComparison.OrdinalIgnoreCase)
~~~

Java:

~~~java
first.compareTo(second)
~~~

C#:

~~~csharp
string.Compare(first, second, StringComparison.Ordinal)
~~~

or:

~~~csharp
first.CompareTo(second)
~~~

Do not use culture-sensitive string comparison unless the problem requires it.

## 4. Collections mapping

| Java | C# | Notes |
|---|---|---|
| ArrayList<Integer> | List<int> | Dynamic list |
| HashMap<String,Integer> | Dictionary<string,int> | Unique keys |
| HashSet<Integer> | HashSet<int> | Unique values |
| Stack<Integer> | Stack<int> | LIFO |
| Queue<Integer> | Queue<int> | FIFO |
| LinkedList<Integer> | LinkedList<int> | Doubly linked list |
| HashMap.Entry<K,V> | KeyValuePair<K,V> | Key/value pair |

C# uses generic type arguments in angle brackets, just like Java.

~~~csharp
List<int> values = new List<int>();
Dictionary<string, int> counts = new Dictionary<string, int>();
HashSet<int> unique = new HashSet<int>();
~~~

## 5. Arrays and dynamic resizing

Java:

~~~java
int[] values = new int[0];
values = Arrays.copyOf(values, values.length + 1);
values[values.length - 1] = 10;
~~~

C# equivalent:

~~~csharp
int[] values = Array.Empty<int>();
Array.Resize(ref values, values.Length + 1);
values[values.Length - 1] = 10;
~~~

But in modern C#, a List<int> is usually simpler:

~~~csharp
List<int> values = new List<int>();
values.Add(10);
~~~

**Important:** Array.Resize takes the array by ref. The ref keyword is required.

## 6. Getters and setters vs properties

Java:

~~~java
private String name;

public String getName() {
    return name;
}

public void setName(String name) {
    this.name = name;
}
~~~

C# property:

~~~csharp
public string Name { get; set; }
~~~

C# property with validation:

~~~csharp
private int _age;

public int Age
{
    get { return _age; }
    set
    {
        if (value >= 0)
            _age = value;
    }
}
~~~

When converting a supplied Java model class, properties are idiomatic C#, but preserve explicit getter/setter methods if the assessment's template or external tests call those exact methods.

## 7. Constructors and inheritance

Java:

~~~java
class Child extends Parent {
    Child(int id) {
        super(id);
    }
}
~~~

C#:

~~~csharp
class Child : Parent
{
    public Child(int id) : base(id)
    {
    }
}
~~~

- Java uses extends; C# uses colon syntax.
- Java uses super; C# uses base.
- Java uses @Override; C# uses override.

## 8. Sorting objects

Java:

~~~java
Arrays.sort(players, (a, b) -> a.getRuns() - b.getRuns());
~~~

C#:

~~~csharp
Array.Sort(players, (a, b) => a.Runs.CompareTo(b.Runs));
~~~

Avoid subtracting values in comparators because subtraction can overflow. Use CompareTo.

LINQ alternative:

~~~csharp
Player[] sorted = players.OrderBy(p => p.Runs).ToArray();
~~~

## 9. Java Streams vs LINQ

| Java Streams | C# LINQ |
|---|---|
| filter(predicate) | Where(predicate) |
| map(function) | Select(function) |
| sorted() | OrderBy(...) |
| distinct() | Distinct() |
| count() | Count() |
| reduce(...) | Aggregate(...) |
| collect(toList()) | ToList() |
| collect(toList()) for array | ToArray() |

Example:

Java:

~~~java
List<Player> result = players.stream()
    .filter(p -> p.getRuns() > 1000)
    .sorted(Comparator.comparing(Player::getName))
    .collect(Collectors.toList());
~~~

C#:

~~~csharp
List<Player> result = players
    .Where(p => p.Runs > 1000)
    .OrderBy(p => p.Name)
    .ToList();
~~~

## 10. Input reading

Java Scanner:

~~~java
Scanner sc = new Scanner(System.in);
int age = sc.nextInt();
String name = sc.nextLine();
~~~

C# simple console input:

~~~csharp
int age = int.Parse(Console.ReadLine() ?? "0");
string name = Console.ReadLine() ?? "";
~~~

Mixing nextInt() and nextLine() in Java can leave a newline to consume. In C#, Console.ReadLine() reads a whole line; if you build a custom token scanner, understand exactly how it advances through whitespace and newlines.

## 11. Important C# differences

1. C# identifiers are case-sensitive.
2. Array length is Length; List count is Count.
3. String length is Length, not Length().
4. C# properties use get and set accessors.
5. C# has no Java-style checked exceptions.
6. C# classes support one base class but can implement multiple interfaces.
7. Use string.Equals with StringComparison for explicit string comparison.
8. Use int.TryParse for safe input parsing.
9. Use Array.Empty<T>() for an empty array.
10. Use List<T> instead of repeatedly resizing arrays when dynamic growth is needed.

## 12. Common conversion mistakes seen in IPA-style code

- Translating Java .length() to C# .Length() instead of .Length.
- Translating List.size() to Count() instead of Count.
- Using == for case-insensitive string comparison.
- Returning a List<T> when the required return type is T[].
- Forgetting ref in Array.Resize.
- Using a comparator based on a - b instead of CompareTo.
- Forgetting that C# method names are case-sensitive.
- Changing a method signature that the assessment expects.
- Replacing a required null return with an empty array without checking the question.
