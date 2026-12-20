# 11 — LINQ: Filtering, Sorting, Grouping and Aggregation

## 1. What is LINQ?

LINQ means Language Integrated Query. It provides a consistent way to query and transform collections and other data sources using C#.

Common LINQ tasks:
- Filter records.
- Select required fields.
- Sort data.
- Group records.
- Calculate count, sum, average, minimum and maximum.

LINQ works with arrays, List<T>, Dictionary<TKey,TValue> and other enumerable sources.

~~~csharp
using System.Linq;
~~~

## 2. Method syntax and query syntax

### Method syntax

~~~csharp
int[] numbers = { 1, 2, 3, 4, 5, 6 };

var evenNumbers = numbers
    .Where(number => number % 2 == 0)
    .ToList();
~~~

### Query syntax

~~~csharp
var evenNumbers =
    from number in numbers
    where number % 2 == 0
    select number;
~~~

Both express a query. Method syntax is common in modern C# code.

## 3. Lambda expressions

A lambda is a compact function expression.

~~~csharp
x => x * 2
~~~

Read it as: “take x and return x multiplied by 2.”

~~~csharp
List<int> values = new List<int> { 1, 2, 3, 4 };

List<int> doubled = values
    .Select(x => x * 2)
    .ToList();
~~~

For a two-parameter lambda:

~~~csharp
values.Sort((a, b) => a.CompareTo(b));
~~~

## 4. Where — filtering

~~~csharp
List<int> numbers = new List<int> { 10, 15, 20, 25, 30 };

var result = numbers.Where(n => n > 20).ToList();
~~~

Filter objects:

~~~csharp
class Player
{
    public string Name { get; set; } = "";
    public string Country { get; set; } = "";
    public int Runs { get; set; }
}

List<Player> selected = players
    .Where(p =>
        string.Equals(p.Country, "India", StringComparison.OrdinalIgnoreCase)
        && p.Runs > 1000)
    .ToList();
~~~

**IMPORTANT — ASKED IN IPA:** Filtering objects by category, country, brand, type, rating, month, runs or salary.

## 5. Select — projection

Select transforms each item into another value.

~~~csharp
List<string> names = players
    .Select(p => p.Name)
    .ToList();
~~~

Select can create anonymous objects:

~~~csharp
var summary = players.Select(p => new
{
    p.Name,
    p.Runs
}).ToList();
~~~

Where filters which records remain. Select chooses what each remaining record becomes.

## 6. OrderBy and OrderByDescending

~~~csharp
var ascending = players.OrderBy(p => p.Runs).ToList();
var descending = players.OrderByDescending(p => p.Runs).ToList();
~~~

Sort by more than one property:

~~~csharp
var sorted = employees
    .OrderBy(e => e.Department)
    .ThenByDescending(e => e.Salary)
    .ToList();
~~~

Use ThenBy for a secondary sort key. Calling OrderBy twice usually replaces the earlier primary ordering.

## 7. Distinct

~~~csharp
List<string> countries = players
    .Select(p => p.Country)
    .Distinct()
    .ToList();
~~~

For custom classes, Distinct uses the type's equality implementation. If you need uniqueness by a particular property, project that property first or use a suitable comparer.

## 8. First, FirstOrDefault, Single and Any

| Method | Behaviour |
|---|---|
| First() | First element; throws if empty |
| FirstOrDefault() | First element or default value |
| Single() | Requires exactly one element |
| SingleOrDefault() | Zero or one; throws if more than one |
| Any() | Checks whether at least one item matches |
| Count() | Counts matching items |

~~~csharp
bool hasHighSalary = employees.Any(e => e.Salary > 100000);

Employee? firstHighSalary = employees
    .FirstOrDefault(e => e.Salary > 100000);
~~~

Do not use First() without checking whether a matching item exists when the result can be empty.

## 9. Aggregation: Sum, Average, Min, Max and Count

~~~csharp
int totalRuns = players.Sum(p => p.Runs);
double averageRuns = players.Average(p => p.Runs);
int highestRuns = players.Max(p => p.Runs);
int lowestRuns = players.Min(p => p.Runs);
int playerCount = players.Count();
~~~

Average on an empty sequence throws an InvalidOperationException. Check Any() or Count() first.

~~~csharp
double? average = players.Any()
    ? players.Average(p => p.Runs)
    : null;
~~~

**IMPORTANT — ASKED IN IPA:** Course quiz average, resort average price, lowest player runs, highest salary/GPA, counts and similar calculations.

## 10. GroupBy

~~~csharp
var groups = employees.GroupBy(e => e.Department);

foreach (var group in groups)
{
    Console.WriteLine(group.Key);

    foreach (Employee employee in group)
        Console.WriteLine(employee.Name);
}
~~~

Group and aggregate:

~~~csharp
var salaryByDepartment = employees
    .GroupBy(e => e.Department)
    .Select(group => new
    {
        Department = group.Key,
        AverageSalary = group.Average(e => e.Salary),
        EmployeeCount = group.Count()
    })
    .ToList();
~~~

## 11. Second distinct highest and lowest

**IMPORTANT — IPA PRACTICE:** “Second highest” and “second lowest” need a clear definition. In most assessment questions, the second distinct value is intended, but follow the exact question statement.

~~~csharp
int[] salaries = { 50000, 70000, 70000, 60000, 40000 };

int? secondHighest = salaries
    .Distinct()
    .OrderByDescending(x => x)
    .Skip(1)
    .Select(value => (int?)value)
    .FirstOrDefault();

int? secondLowest = salaries
    .Distinct()
    .OrderBy(x => x)
    .Skip(1)
    .Cast<int?>()
    .FirstOrDefault();
~~~

If fewer than two distinct values exist, the result is null.

For a collection of employees:

~~~csharp
double? secondLowestSalary = employees
    .Select(e => e.Salary)
    .Distinct()
    .OrderBy(salary => salary)
    .Skip(1)
    .Cast<double?>()
    .FirstOrDefault();
~~~

## 12. Combine operations

**IMPORTANT — ASKED IN IPA:** Filter records, sort them and return the required objects.

~~~csharp
Player[] result = players
    .Where(p =>
        string.Equals(p.Country, country, StringComparison.OrdinalIgnoreCase)
        && p.Runs > minimumRuns)
    .OrderBy(p => p.Name)
    .ToArray();
~~~

Read the chain from top to bottom:
1. Where selects matching players.
2. OrderBy sorts them by name.
3. ToArray materialises the result as an array.

## 13. Deferred execution

Many LINQ queries are deferred: the query is defined first and executes when enumerated.

~~~csharp
List<int> numbers = new List<int> { 1, 2, 3 };

var query = numbers.Where(n => n > 1);

numbers.Add(4);

foreach (int n in query)
    Console.WriteLine(n); // 2, 3, 4
~~~

Calling ToList() or ToArray() materialises a snapshot at that moment.

## 14. LINQ vs loops

| Use a loop when | Use LINQ when |
|---|---|
| You need step-by-step custom logic | You need a clear filter/sort/project pipeline |
| You need to break early | You need concise querying |
| You are learning the underlying algorithm | The operation is naturally declarative |
| You must control every mutation | You are transforming a sequence |

Do not use LINQ as magic. You must understand what Where, OrderBy, GroupBy and Average are doing.

## 15. Common LINQ mistakes

- Forgetting using System.Linq when implicit usings are off.
- Calling Average() on an empty sequence.
- Assuming FirstOrDefault always returns a non-null object.
- Forgetting ToList() or ToArray() when a concrete collection is required.
- Sorting after filtering when the question requires sorting the entire set first.
- Using OrderByDescending twice instead of ThenByDescending.
- Assuming Distinct on a custom class means distinct by one property.
- Forgetting that LINQ queries can be deferred.
