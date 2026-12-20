# 09 — Generics and Collections: List<T> and Collection Interfaces

## 1. What is a collection?

A collection stores and manages multiple values or objects. Choose a collection based on how data is accessed and modified.

In C#:
- Array: fixed length.
- List<T>: dynamically sized ordered collection.
- Dictionary<TKey,TValue>: key/value lookup.
- HashSet<T>: unique values.
- Stack<T>: last-in, first-out.
- Queue<T>: first-in, first-out.

**IMPORTANT — IPA CORE:** Object arrays and collections are used to store multiple Course, Player, Employee, Hotel, Laptop and other model objects.

## 2. Generics

Generics allow a type or method to work with different data types while preserving compile-time type safety.

~~~csharp
List<int> numbers = new List<int>();
numbers.Add(10);
numbers.Add(20);

List<string> names = new List<string>();
names.Add("Asha");
names.Add("Ravi");
~~~

The type parameter T is replaced by the actual type when the generic type is used.

Without generics, older non-generic collections could store mixed object types and require casting. Generics reduce invalid type conversions and improve clarity.

## 3. Generic class

~~~csharp
class Box<T>
{
    public T Value { get; set; }

    public Box(T value)
    {
        Value = value;
    }
}

Box<int> numberBox = new Box<int>(100);
Box<string> textBox = new Box<string>("Hello");
~~~

## 4. Generic method

~~~csharp
static void PrintItems<T>(T[] items)
{
    foreach (T item in items)
    {
        Console.WriteLine(item);
    }
}

PrintItems<int>(new int[] { 1, 2, 3 });
PrintItems<string>(new string[] { "A", "B" });
~~~

The compiler can often infer T, so PrintItems(items) is enough.

## 5. List<T>

List<T> is a dynamic, ordered collection. It can grow or shrink.

~~~csharp
using System.Collections.Generic;

List<int> numbers = new List<int>();

numbers.Add(10);
numbers.Add(20);
numbers.Add(30);

numbers.Insert(1, 15);
numbers.Remove(20);
numbers.RemoveAt(0);

Console.WriteLine(numbers.Count);
Console.WriteLine(numbers[0]);
~~~

### Common List methods and properties

| Member | Meaning |
|---|---|
| Add(item) | Add at end |
| AddRange(items) | Add multiple items |
| Insert(index, item) | Insert at index |
| Remove(item) | Remove first matching item |
| RemoveAt(index) | Remove by index |
| RemoveAll(predicate) | Remove all matching items |
| Contains(item) | Check whether item exists |
| IndexOf(item) | Find first matching index |
| Sort() | Sort using default comparer |
| Reverse() | Reverse current order |
| Clear() | Remove all items |
| Count | Number of elements |
| Capacity | Allocated internal capacity |

Array uses Length; List<T> uses Count.

## 6. Creating a list of objects

~~~csharp
class Employee
{
    public int Id { get; set; }
    public string Name { get; set; } = "";
    public double Salary { get; set; }
}

List<Employee> employees = new List<Employee>
{
    new Employee { Id = 1, Name = "Asha", Salary = 50000 },
    new Employee { Id = 2, Name = "Ravi", Salary = 65000 },
    new Employee { Id = 3, Name = "Neha", Salary = 60000 }
};

employees.Add(new Employee
{
    Id = 4,
    Name = "Karan",
    Salary = 70000
});
~~~

## 7. Filtering a List using a loop

**IMPORTANT — ASKED IN IPA:** Filter objects by one or more properties.

~~~csharp
List<Employee> result = new List<Employee>();

foreach (Employee employee in employees)
{
    if (employee.Salary >= 60000)
    {
        result.Add(employee);
    }
}
~~~

## 8. Convert between arrays and lists

~~~csharp
int[] array = { 1, 2, 3 };

List<int> list = new List<int>(array);
int[] anotherArray = list.ToArray();
~~~

If the required method return type is Employee[], return result.ToArray(). If it is List<Employee>, return the list.

## 9. Collection interfaces

| Interface | Meaning |
|---|---|
| IEnumerable<T> | Supports iteration |
| ICollection<T> | Adds Count and basic modification operations |
| IList<T> | Ordered/indexed collection operations |
| IReadOnlyCollection<T> | Read-only view with Count |
| IReadOnlyList<T> | Read-only indexed view |

Example:

~~~csharp
static void PrintNames(IEnumerable<string> names)
{
    foreach (string name in names)
        Console.WriteLine(name);
}
~~~

Accepting IEnumerable<T> is flexible when a method only needs to iterate. Return the exact type required by the question.

## 10. Sorting List<T>

~~~csharp
List<int> values = new List<int> { 40, 10, 30, 20 };
values.Sort();

values.Sort((first, second) => second.CompareTo(first)); // descending
~~~

Sort objects:

~~~csharp
employees.Sort((first, second) =>
    first.Salary.CompareTo(second.Salary));
~~~

A comparer can define more complex sorting rules.

## 11. Choosing Array or List in an IPA question

| Question clue | Likely type |
|---|---|
| “Create an array of 5 objects” | Model[] |
| “Return Employee[]” | Employee[] |
| “Add matching records dynamically” | List<Employee> internally, then ToArray() |
| “Return List<Employee>” | List<Employee> |
| “Number of records is fixed” | Array is simple |
| “Number of records changes” | List<T> is convenient |

Do not change the required method signature merely because another collection is easier.

## 12. Common mistakes

- Using Length for a List<T>; use Count.
- Assuming List<T> has a fixed length.
- Removing an item from a List while iterating forward by index without adjusting the index.
- Returning List<T> where the question expects T[].
- Using a non-generic ArrayList in modern C# when List<T> is more appropriate.
- Forgetting to import System.Collections.Generic when implicit usings are disabled.
