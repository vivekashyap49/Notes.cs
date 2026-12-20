# 04 — Methods, Parameters, Arrays and Sorting

## 1. What is a method?

A method is a named block of code that performs a task. It can accept parameters and return a value.

~~~csharp
static int Add(int a, int b)
{
    return a + b;
}

static void Main()
{
    int result = Add(10, 20);
    Console.WriteLine(result); // 30
}
~~~

General structure:

~~~csharp
accessModifier static returnType MethodName(parameterList)
{
    // statements
    return value; // required when returnType is not void
}
~~~

- **static:** The method belongs to the type, not a particular object.
- **return type:** Type of the result, or void when nothing is returned.
- **parameters:** Inputs accepted by the method.
- **return:** Sends a value back to the caller.

## 2. void vs value-returning methods

~~~csharp
static void PrintMessage()
{
    Console.WriteLine("Hello");
}

static double CalculateAverage(int sum, int count)
{
    if (count == 0)
        return 0;

    return (double)sum / count;
}
~~~

A method declared int cannot return a string. An IPA method signature must match the question exactly.

**IMPORTANT — IPA CORE:** Read the required method name, parameter order, parameter types and return type before writing the method body.

## 3. Method overloading

Same method name, different parameter list:

~~~csharp
static int Add(int a, int b) => a + b;

static int Add(int a, int b, int c) => a + b + c;

static double Add(double a, double b) => a + b;
~~~

Changing only the return type does not create a valid overload.

## 4. Parameters: value, ref, out and in

### Normal parameters

C# passes arguments by value by default. For a value type, the value is copied. For a reference type, the reference is copied, so the called method can still mutate the referenced object.

~~~csharp
static void ChangeNumber(int value)
{
    value = 100;
}

int number = 10;
ChangeNumber(number);
Console.WriteLine(number); // 10
~~~

### ref

Passes a variable by reference; the caller must initialize it first.

~~~csharp
static void Increase(ref int value)
{
    value++;
}

int count = 5;
Increase(ref count);
Console.WriteLine(count); // 6
~~~

### out

The method must assign the out parameter before returning.

~~~csharp
static bool TryGetAge(string input, out int age)
{
    return int.TryParse(input, out age);
}
~~~

### in

Passes a variable by reference for read-only use inside the method.

Use ref/out/in only when the problem requires them. Ordinary return values are simpler for most IPA tasks.

## 5. Optional and named arguments

~~~csharp
static void Greet(string name, string greeting = "Hello")
{
    Console.WriteLine($"{greeting}, {name}");
}

Greet("Vivek");
Greet(name: "Vivek", greeting: "Welcome");
~~~

## 6. Arrays

An array stores a fixed number of elements of the same type. Indexing starts at zero.

~~~csharp
int[] marks = new int[5];
marks[0] = 80;
marks[1] = 90;

int[] values = { 10, 20, 30, 40 };

Console.WriteLine(values.Length); // 4
Console.WriteLine(values[0]);     // 10
Console.WriteLine(values[^1]);    // 40; last element (C# 8+)
~~~

### Traverse an array

~~~csharp
int[] values = { 4, 8, 2 };

for (int i = 0; i < values.Length; i++)
{
    Console.WriteLine(values[i]);
}

foreach (int value in values)
{
    Console.WriteLine(value);
}
~~~

### Common Array methods

~~~csharp
int[] numbers = { 5, 1, 4, 2, 3 };

Array.Sort(numbers);       // ascending
Array.Reverse(numbers);    // reverse current order
int index = Array.IndexOf(numbers, 3);
bool exists = Array.Exists(numbers, x => x > 4);
int[] copy = new int[numbers.Length];
Array.Copy(numbers, copy, numbers.Length);
~~~

Other useful members:
- Array.Clear(array, startIndex, length)
- Array.Resize(ref array, newSize)
- Array.BinarySearch(sortedArray, value)

BinarySearch requires a sorted array for predictable correct results.

## 7. Two-dimensional and jagged arrays

### Rectangular 2D array

~~~csharp
int[,] matrix =
{
    { 1, 2, 3 },
    { 4, 5, 6 }
};

Console.WriteLine(matrix[1, 2]); // 6
Console.WriteLine(matrix.GetLength(0)); // rows
Console.WriteLine(matrix.GetLength(1)); // columns
~~~

### Jagged array

~~~csharp
int[][] jagged = new int[2][];

jagged[0] = new int[] { 1, 2 };
jagged[1] = new int[] { 3, 4, 5 };
~~~

A rectangular array has a fixed number of rows and columns. A jagged array is an array whose elements are themselves arrays and can have different lengths.

## 8. Array of objects

**IMPORTANT — ASKED IN IPA:** Many IPA questions create several objects and store them in a model array.

~~~csharp
class Course
{
    public int Id { get; set; }
    public string Name { get; set; } = "";
    public string Admin { get; set; } = "";
    public int Quiz { get; set; }
    public int HandsOn { get; set; }

    public Course(int id, string name, string admin, int quiz, int handsOn)
    {
        Id = id;
        Name = name;
        Admin = admin;
        Quiz = quiz;
        HandsOn = handsOn;
    }
}

Course[] courses =
{
    new Course(1, "CSharp", "AdminA", 80, 40),
    new Course(2, "Java", "AdminB", 75, 30),
    new Course(3, "SQL", "AdminA", 90, 50)
};
~~~

Each array element is a reference to a Course object.

## 9. Searching, minimum and maximum

~~~csharp
static int FindMinimum(int[] numbers)
{
    if (numbers.Length == 0)
        throw new ArgumentException("Array cannot be empty.");

    int minimum = numbers[0];

    for (int i = 1; i < numbers.Length; i++)
    {
        if (numbers[i] < minimum)
            minimum = numbers[i];
    }

    return minimum;
}
~~~

For an object array, compare the required property:

~~~csharp
static Player? FindLowestRuns(Player[] players)
{
    if (players.Length == 0)
        return null;

    Player lowest = players[0];

    foreach (Player player in players)
    {
        if (player.Runs < lowest.Runs)
            lowest = player;
    }

    return lowest;
}
~~~

## 10. Sorting

### Sort primitive values

~~~csharp
int[] numbers = { 40, 10, 30, 20 };
Array.Sort(numbers);

foreach (int number in numbers)
    Console.WriteLine(number);
~~~

### Sort objects using a comparison

~~~csharp
Array.Sort(courses, (first, second) =>
    first.HandsOn.CompareTo(second.HandsOn));
~~~

### Sort using LINQ

~~~csharp
Course[] sorted = courses
    .OrderBy(course => course.HandsOn)
    .ToArray();
~~~

The LINQ form creates a new result sequence. Array.Sort changes the original array.

## 11. Complexity basics

| Operation | Typical complexity |
|---|---:|
| Access array by index | O(1) |
| Linear search | O(n) |
| Scan for min/max | O(n) |
| Comparison sort (Array.Sort) | O(n log n) typical |
| Bubble/selection-style nested-loop sort | O(n²) |

Do not write a nested-loop sort automatically. Use Array.Sort or LINQ unless the question asks you to implement sorting manually.

## 12. IPA method example: average by admin

**IMPORTANT — ASKED IN IPA: object-array filtering and average calculation.**

~~~csharp
static int FindAverageQuizByAdmin(Course[] courses, string admin)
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
        return 0; // Use the exact no-result convention from the question.

    return sum / count; // Integer average because return type is int.
}
~~~

If the required return type is double, cast before division:

~~~csharp
return (double)sum / count;
~~~

## 13. Common mistakes

- Using Length() instead of Length for arrays.
- Using Count for arrays; arrays use Length.
- Accessing index Length, which is out of range.
- Forgetting to check empty arrays before reading index zero.
- Sorting the input array when the question expects original order to be preserved.
- Returning null from a non-nullable value type such as int.
- Returning 0 for “not found” when zero is a valid answer and the question requires a different sentinel.
