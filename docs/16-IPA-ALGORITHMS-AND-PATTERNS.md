# 16 — IPA Algorithms and Reusable Problem-Solving Patterns

This chapter connects C# concepts to the object-based IPA questions in your preparation material and the existing TCS IPA C# repository.

## 1. The standard object-based IPA structure

Most questions can be separated into four parts:

1. **Model class:** Holds the fields/properties for one record.
2. **Input:** Reads values and creates objects.
3. **Processing methods:** Filter, calculate or sort.
4. **Output:** Prints the result in the exact required format.

~~~csharp
class Employee
{
    public int Id { get; set; }
    public string Name { get; set; } = "";
    public double Salary { get; set; }

    public Employee(int id, string name, double salary)
    {
        Id = id;
        Name = name;
        Salary = salary;
    }
}
~~~

## 2. Filter objects by a property

**IMPORTANT — ASKED IN IPA:** Filter Player, Course, Hotel, Laptop, Employee or other records by a field.

~~~csharp
static Employee[] FindEmployees(Employee[] employees, double minimumSalary)
{
    List<Employee> result = new List<Employee>();

    foreach (Employee employee in employees)
    {
        if (employee.Salary >= minimumSalary)
            result.Add(employee);
    }

    return result.ToArray();
}
~~~

If the question requires List<Employee>, return result instead of result.ToArray().

## 3. Filter by two conditions

**IMPORTANT — ASKED IN IPA:** For example, country matches AND runs exceed a threshold.

~~~csharp
static Player[] FindPlayers(
    Player[] players,
    string country,
    int minimumRuns)
{
    List<Player> result = new List<Player>();

    foreach (Player player in players)
    {
        bool countryMatches = string.Equals(
            player.Country,
            country,
            StringComparison.OrdinalIgnoreCase);

        if (countryMatches && player.Runs > minimumRuns)
            result.Add(player);
    }

    return result.ToArray();
}
~~~

Remember:
- && means both conditions must be true.
- || means at least one condition must be true.
- Use the comparison rule stated in the question.

## 4. Find minimum or maximum

**IMPORTANT — ASKED IN IPA:** Lowest player runs, highest salary, highest GPA, highest rating and similar tasks.

~~~csharp
static int FindLowestRuns(Player[] players, string playerType)
{
    int minimum = int.MaxValue;
    bool found = false;

    foreach (Player player in players)
    {
        if (string.Equals(
            player.PlayerType,
            playerType,
            StringComparison.OrdinalIgnoreCase))
        {
            minimum = Math.Min(minimum, player.Runs);
            found = true;
        }
    }

    return found ? minimum : -1; // Replace sentinel with the question's rule.
}
~~~

A bool flag is useful when a valid minimum could be zero. Do not assume zero always means “not found.”

## 5. Calculate average

**IMPORTANT — ASKED IN IPA:** Average quiz score, average price, average rating or average runs.

~~~csharp
static double CalculateAverageQuiz(Course[] courses, string admin)
{
    int sum = 0;
    int count = 0;

    foreach (Course course in courses)
    {
        if (string.Equals(
            course.Admin,
            admin,
            StringComparison.OrdinalIgnoreCase))
        {
            sum += course.Quiz;
            count++;
        }
    }

    if (count == 0)
        return 0; // Follow the exact question's no-match rule.

    return (double)sum / count;
}
~~~

Check the required return type. If it is int, the question may expect integer division or a cast after calculating; do not change the signature.

## 6. Count matching objects

**IMPORTANT — ASKED IN IPA:** Count employees by age, hotels by month, or records matching a condition.

~~~csharp
static int CountEmployeesByAge(Employee[] employees, int targetAge)
{
    int count = 0;

    foreach (Employee employee in employees)
    {
        if (employee.Age == targetAge)
            count++;
    }

    return count;
}
~~~

## 7. Sort primitive values

~~~csharp
int[] values = { 40, 10, 30, 20 };
Array.Sort(values);
~~~

Descending:

~~~csharp
Array.Sort(values);
Array.Reverse(values);
~~~

Or with LINQ:

~~~csharp
int[] descending = values.OrderByDescending(x => x).ToArray();
~~~

## 8. Sort objects by a property

**IMPORTANT — ASKED IN IPA:** Sort matching players by name, courses by hands-on score, SIMs by balance, etc.

~~~csharp
Player[] sorted = players
    .OrderBy(player => player.Name, StringComparer.OrdinalIgnoreCase)
    .ToArray();
~~~

Manual comparator:

~~~csharp
Array.Sort(players, (first, second) =>
    string.Compare(
        first.Name,
        second.Name,
        StringComparison.OrdinalIgnoreCase));
~~~

If the question says sort only the filtered records, filter first and then sort.

## 9. Second distinct highest/lowest value

**IMPORTANT — ASKED IN IPA:** Second-highest bill/rating/salary and second-lowest vegetable value or salary.

First clarify whether duplicates count. In most “second highest value” tasks, use the second distinct value.

~~~csharp
static double? FindSecondHighestSalary(Employee[] employees)
{
    List<double> salaries = employees
        .Select(e => e.Salary)
        .Distinct()
        .OrderByDescending(salary => salary)
        .ToList();

    if (salaries.Count < 2)
        return null;

    return salaries[1];
}
~~~

Loop approach without LINQ:

~~~csharp
static int? SecondHighest(int[] values)
{
    int? highest = null;
    int? second = null;

    foreach (int value in values)
    {
        if (highest == null || value > highest)
        {
            second = highest;
            highest = value;
        }
        else if (value < highest && (second == null || value > second))
        {
            second = value;
        }
    }

    return second;
}
~~~

This handles duplicates correctly. Example: [10, 10, 8] gives 8, not 10.

## 10. Remove an object by ID

**IMPORTANT — ASKED IN IPA:** Remove a car or other record by its ID and return the remaining records.

~~~csharp
static Car[] RemoveCarById(Car[] cars, int id)
{
    List<Car> result = new List<Car>();

    foreach (Car car in cars)
    {
        if (car.Id != id)
            result.Add(car);
    }

    if (result.Count == cars.Length)
        return Array.Empty<Car>(); // No ID matched; adapt to required null/sentinel.

    return result.ToArray();
}
~~~

Do not mutate the original array unless the problem requires it. Some questions expect null if no item is found; others expect an empty array. Follow the specification.

## 11. Case-insensitive category lookup

~~~csharp
bool matches = string.Equals(
    hotel.Wifi,
    requestedWifi,
    StringComparison.OrdinalIgnoreCase);
~~~

Do not call ToLower() repeatedly inside a large loop. Use string.Equals with a comparison mode.

## 12. Character frequency

**IMPORTANT — IPA PRACTICE:** Count occurrences of each character.

~~~csharp
static Dictionary<char, int> CountCharacters(string text)
{
    Dictionary<char, int> result = new Dictionary<char, int>();

    foreach (char ch in text)
    {
        result.TryGetValue(ch, out int count);
        result[ch] = count + 1;
    }

    return result;
}
~~~

## 13. Group records and calculate a summary

~~~csharp
var summary = employees
    .GroupBy(e => e.Department)
    .Select(group => new
    {
        Department = group.Key,
        Count = group.Count(),
        AverageSalary = group.Average(e => e.Salary)
    })
    .ToList();
~~~

This is useful when a question asks for department/category-wise statistics.

## 14. Exact return type and no-result behaviour

| Required return type | Typical no-result representation |
|---|---|
| int | Question-defined sentinel, often -1 or 0 |
| double | Question-defined sentinel |
| string | null or specified message |
| Player | null, if nullable reference return is allowed |
| Player[] | null or empty array, as specified |
| List<Player> | empty list is often convenient |
| bool | false |

Do not invent a no-result convention. Read the statement and sample output.

## 15. Common IPA edge cases

Test at least:
1. No object matches the filter.
2. Exactly one object matches.
3. All values are equal.
4. Duplicate highest/lowest values exist.
5. A valid value is zero.
6. Input array is empty, if allowed.
7. String case differs.
8. Sorting has equal keys.
9. Average has no matching records.
10. The returned type must be an array, not a List.

## 16. Complexity cheat sheet

| Pattern | Typical time |
|---|---:|
| Filter all records | O(n) |
| Count / sum / average | O(n) |
| Find min/max | O(n) |
| Frequency with Dictionary | O(n) average |
| Sort | O(n log n) |
| Filter then sort | O(n + k log k) |
| Second distinct via sort | O(n log n) |
| Second distinct in one pass | O(n) |

Here n is the number of records and k is the number of matching records.

## 17. What your existing IPA solutions teach

Representative patterns visible in your TCS IPA C# repository:
- Course: average by admin and sorting courses by hands-on score.
- Player: filter by country and runs, then sort by player name.
- Car: remove a matching ID and rearrange the remaining records.
- Account: calculate a decimal/double result through a helper method.
- Resort: filter by category/rating and calculate average price.
- Employee practice: second distinct salary and count by age.
- Character practice: run-length encoding and frequency-style logic.

The repository also shows why you must understand arrays, loops and exact return types even after learning LINQ. A converted solution may use Java-style getters and array resizing; modern C# can often express the same logic more simply with properties and List<T>, but the assessment's required signature still takes priority.
