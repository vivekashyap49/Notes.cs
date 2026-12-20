# 20 — C# Practice Set with Solutions

Try each question before reading its solution. All snippets use the model types shown in the relevant question.

## Problem 1 — Even or odd

Write a method that returns true when a number is even.

~~~csharp
static bool IsEven(int number)
{
    return number % 2 == 0;
}
~~~

## Problem 2 — Sum of an array

~~~csharp
static int Sum(int[] numbers)
{
    int total = 0;

    foreach (int number in numbers)
        total += number;

    return total;
}
~~~

Time: O(n). Space: O(1).

## Problem 3 — Find the minimum

~~~csharp
static int? FindMinimum(int[] numbers)
{
    if (numbers.Length == 0)
        return null;

    int minimum = numbers[0];

    foreach (int number in numbers)
    {
        if (number < minimum)
            minimum = number;
    }

    return minimum;
}
~~~

The nullable return type distinguishes an empty array from a valid minimum of zero.

## Problem 4 — Character frequency

~~~csharp
static Dictionary<char, int> CountFrequency(string text)
{
    Dictionary<char, int> frequency = new Dictionary<char, int>();

    foreach (char ch in text)
    {
        frequency.TryGetValue(ch, out int count);
        frequency[ch] = count + 1;
    }

    return frequency;
}
~~~

## Problem 5 — Remove duplicates

~~~csharp
static int[] RemoveDuplicates(int[] numbers)
{
    return numbers.Distinct().ToArray();
}
~~~

If original order must be preserved, LINQ Distinct preserves first-seen order for the sequence. State the ordering requirement explicitly in your solution.

## Problem 6 — Second distinct highest number

~~~csharp
static int? SecondHighest(int[] numbers)
{
    int? highest = null;
    int? second = null;

    foreach (int number in numbers)
    {
        if (highest == null || number > highest.Value)
        {
            second = highest;
            highest = number;
        }
        else if (number < highest.Value
            && (second == null || number > second.Value))
        {
            second = number;
        }
    }

    return second;
}
~~~

Example: [5, 9, 9, 7] returns 7.

## Problem 7 — Student model and top GPA

~~~csharp
class Student
{
    public int Id { get; set; }
    public string Name { get; set; } = "";
    public double Gpa { get; set; }

    public Student(int id, string name, double gpa)
    {
        Id = id;
        Name = name;
        Gpa = gpa;
    }
}

static Student[] FindTopStudents(Student[] students)
{
    if (students.Length == 0)
        return Array.Empty<Student>();

    double highestGpa = students.Max(s => s.Gpa);

    return students
        .Where(s => s.Gpa == highestGpa)
        .OrderBy(s => s.Name)
        .ToArray();
}
~~~

This includes all students tied at the highest GPA.

## Problem 8 — Filter and sort players

~~~csharp
class Player
{
    public int Id { get; set; }
    public string Name { get; set; } = "";
    public string Country { get; set; } = "";
    public int Runs { get; set; }
}

static Player[] FindPlayers(Player[] players, string country, int minimumRuns)
{
    return players
        .Where(p =>
            string.Equals(p.Country, country,
                StringComparison.OrdinalIgnoreCase)
            && p.Runs > minimumRuns)
        .OrderBy(p => p.Name, StringComparer.OrdinalIgnoreCase)
        .ToArray();
}
~~~

## Problem 9 — Average course quiz by admin

~~~csharp
class Course
{
    public string Name { get; set; } = "";
    public string Admin { get; set; } = "";
    public int Quiz { get; set; }
}

static double? AverageQuiz(Course[] courses, string admin)
{
    int sum = 0;
    int count = 0;

    foreach (Course course in courses)
    {
        if (string.Equals(course.Admin, admin,
            StringComparison.OrdinalIgnoreCase))
        {
            sum += course.Quiz;
            count++;
        }
    }

    return count == 0 ? null : (double)sum / count;
}
~~~

## Problem 10 — Second-lowest distinct salary

~~~csharp
class Employee
{
    public int Id { get; set; }
    public string Name { get; set; } = "";
    public double Salary { get; set; }
    public int Age { get; set; }
    public string Department { get; set; } = "";
}

static double? SecondLowestSalary(Employee[] employees)
{
    return employees
        .Select(e => e.Salary)
        .Distinct()
        .OrderBy(salary => salary)
        .Skip(1)
        .Select(salary => (double?)salary)
        .FirstOrDefault();
}
~~~

If the problem asks for all employees with that salary, filter employees after finding the value.

## Problem 11 — Count employees by age

~~~csharp
static int CountByAge(Employee[] employees, int age)
{
    return employees.Count(e => e.Age == age);
}
~~~

If the Employee model does not contain Age, add it to the model. Never access a property that the question's model does not define.

## Problem 12 — Group employees by department

~~~csharp
var result = employees
    .GroupBy(e => e.Department)
    .Select(group => new
    {
        Department = group.Key,
        Count = group.Count(),
        AverageSalary = group.Average(e => e.Salary)
    })
    .ToList();
~~~

## Problem 13 — Remove a car by ID

~~~csharp
class Car
{
    public int Id { get; set; }
    public string Name { get; set; } = "";
}

static Car[] RemoveCarsById(Car[] cars, int id)
{
    return cars.Where(car => car.Id != id).ToArray();
}
~~~

This removes all matching IDs. If only one should be removed, use a flag and skip only the first match.

## Problem 14 — Safe input

~~~csharp
Console.Write("Enter an integer: ");
string? input = Console.ReadLine();

if (int.TryParse(input, out int value))
{
    Console.WriteLine($"Square: {value * value}");
}
else
{
    Console.WriteLine("Invalid input");
}
~~~

## Problem 15 — Sort by two keys

~~~csharp
var sorted = employees
    .OrderBy(e => e.Department)
    .ThenByDescending(e => e.Salary)
    .ThenBy(e => e.Name)
    .ToList();
~~~

Primary sort: Department. Secondary sort: Salary descending. Third sort: Name ascending.

## Self-evaluation

For each problem, check:
- Did I use the required input and return types?
- Did I handle empty collections?
- Did I handle duplicates correctly?
- Did I use the correct case-sensitivity rule?
- Did I include all ties if required?
- Did I avoid modifying the input unnecessarily?
- Can I explain the time complexity?
