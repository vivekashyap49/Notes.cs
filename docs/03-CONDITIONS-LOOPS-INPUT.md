# 03 — Input, Conditions and Loops

## 1. Reading input

~~~csharp
Console.Write("Enter number: ");
int number = int.Parse(Console.ReadLine() ?? "0");

Console.Write("Enter full name: ");
string fullName = Console.ReadLine() ?? "";
~~~

A token reader and a line reader are different:
- A token reader stops at whitespace.
- Console.ReadLine() reads the complete line, including spaces.

**IMPORTANT — IPA CORE:** If an input field is a person's full name, course name or hotel name containing spaces, use line-based reading. Be careful when mixing ReadLine() with token-based parsing because the newline left in the input can cause an empty line to be read.

## 2. if, else-if and else

~~~csharp
int marks = 82;

if (marks >= 90)
{
    Console.WriteLine("A");
}
else if (marks >= 75)
{
    Console.WriteLine("B");
}
else if (marks >= 60)
{
    Console.WriteLine("C");
}
else
{
    Console.WriteLine("Needs improvement");
}
~~~

Conditions are checked from top to bottom. The first true branch executes.

## 3. Nested conditions

~~~csharp
int age = 22;
bool hasId = true;

if (age >= 18)
{
    if (hasId)
    {
        Console.WriteLine("Entry allowed");
    }
    else
    {
        Console.WriteLine("ID required");
    }
}
else
{
    Console.WriteLine("Not eligible");
}
~~~

Use nested conditions only when they make the logic clearer. For several independent conditions, combine them with && and ||.

## 4. switch

~~~csharp
int choice = 2;

switch (choice)
{
    case 1:
        Console.WriteLine("Add");
        break;
    case 2:
        Console.WriteLine("Update");
        break;
    case 3:
        Console.WriteLine("Delete");
        break;
    default:
        Console.WriteLine("Invalid choice");
        break;
}
~~~

A switch expression can return a value:

~~~csharp
int day = 1;
string dayName = day switch
{
    1 => "Monday",
    2 => "Tuesday",
    3 => "Wednesday",
    _ => "Unknown"
};
~~~

## 5. for loop

Use a for loop when the number of iterations is known or controlled by an index.

~~~csharp
for (int i = 0; i < 5; i++)
{
    Console.WriteLine(i);
}
~~~

Array traversal:

~~~csharp
int[] numbers = { 10, 20, 30 };

for (int i = 0; i < numbers.Length; i++)
{
    Console.WriteLine(numbers[i]);
}
~~~

## 6. while loop

Use while when the loop should continue as long as a condition is true.

~~~csharp
int number = 1234;
int sum = 0;

while (number > 0)
{
    sum += number % 10;
    number /= 10;
}

Console.WriteLine(sum); // 10
~~~

## 7. do-while loop

The body executes at least once.

~~~csharp
int choice;

do
{
    Console.WriteLine("1. Continue");
    Console.WriteLine("0. Exit");
    choice = int.Parse(Console.ReadLine() ?? "0");
}
while (choice != 0);
~~~

## 8. foreach loop

Use foreach when you need each element and do not need to modify the collection structure.

~~~csharp
string[] names = { "Asha", "Ravi", "Neha" };

foreach (string name in names)
{
    Console.WriteLine(name);
}
~~~

Do not attempt to assign a new value to the iteration variable. For updating array elements, use an indexed for loop.

## 9. break and continue

~~~csharp
for (int i = 1; i <= 5; i++)
{
    if (i == 3)
        continue; // Skip this iteration

    if (i == 5)
        break;    // Exit loop

    Console.WriteLine(i);
}
// Output: 1, 2, 4
~~~

## 10. Nested loops

~~~csharp
for (int row = 1; row <= 3; row++)
{
    for (int col = 1; col <= row; col++)
    {
        Console.Write("* ");
    }

    Console.WriteLine();
}
~~~

Nested loops are useful for matrices, pair comparisons and simple sorting. Their time complexity can be O(n²), so avoid them for large inputs when a more efficient method exists.

## 11. Common number logic

### Even or odd

~~~csharp
int n = 17;
Console.WriteLine(n % 2 == 0 ? "Even" : "Odd");
~~~

### Sum of digits

~~~csharp
int n = 5824;
int sum = 0;

while (n > 0)
{
    sum += n % 10;
    n /= 10;
}

Console.WriteLine(sum); // 19
~~~

### Reverse a positive integer

~~~csharp
int n = 1234;
int reverse = 0;

while (n > 0)
{
    reverse = reverse * 10 + n % 10;
    n /= 10;
}

Console.WriteLine(reverse); // 4321
~~~

### Prime check

~~~csharp
int n = 29;
bool isPrime = n >= 2;

for (int i = 2; i <= n / i; i++)
{
    if (n % i == 0)
    {
        isPrime = false;
        break;
    }
}

Console.WriteLine(isPrime);
~~~

Checking up to the square root is enough. The expression i <= n / i avoids a possible overflow from i * i.

## 12. IPA-style object filtering with a loop

**IMPORTANT — ASKED IN IPA: filtering records using multiple conditions.**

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
    List<Player> result = new List<Player>();

    foreach (Player player in players)
    {
        bool sameCountry = string.Equals(
            player.Country,
            country,
            StringComparison.OrdinalIgnoreCase);

        if (sameCountry && player.Runs > minimumRuns)
        {
            result.Add(player);
        }
    }

    return result.ToArray();
}
~~~

The method returns an array because its signature says Player[]. If the question specifies List<Player>, return the list instead.

## 13. Common loop mistakes

- Using i <= array.Length instead of i < array.Length.
- Forgetting to update the loop variable in a while loop.
- Using break when only the current iteration should be skipped.
- Accessing array[0] when the array is empty.
- Modifying a collection while enumerating it with foreach.
- Repeating a condition that can be calculated once outside the loop.

### Quick self-test

1. Which loop always executes at least once? do-while.
2. Which loop is convenient for traversing a List<T> without an index? foreach.
3. What does continue do? Skips the rest of the current iteration.
4. What does break do? Exits the nearest loop or switch.
