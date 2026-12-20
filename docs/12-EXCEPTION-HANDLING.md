# 12 — Exception Handling

## 1. What is an exception?

An exception is an object that represents an error or unexpected condition during program execution.

Examples:
- DivideByZeroException
- FormatException
- IndexOutOfRangeException
- NullReferenceException
- KeyNotFoundException
- FileNotFoundException

## 2. try, catch and finally

~~~csharp
try
{
    int number = int.Parse("abc");
    Console.WriteLine(number);
}
catch (FormatException ex)
{
    Console.WriteLine("Input must be a valid integer.");
}
finally
{
    Console.WriteLine("This block runs during normal or exceptional exit.");
}
~~~

- **try:** Code that may throw an exception.
- **catch:** Handles a matching exception.
- **finally:** Runs during normal or exceptional control flow, commonly for cleanup.

A finally block may not run if the process terminates abruptly, for example due to process termination or power failure.

## 3. Multiple catch blocks

~~~csharp
try
{
    int[] values = { 10, 20 };
    int index = int.Parse(Console.ReadLine() ?? "0");

    Console.WriteLine(values[index]);
}
catch (FormatException)
{
    Console.WriteLine("Enter a valid integer.");
}
catch (IndexOutOfRangeException)
{
    Console.WriteLine("Index is outside the array.");
}
catch (Exception ex)
{
    Console.WriteLine($"Unexpected error: {ex.Message}");
}
~~~

Catch specific exception types before general Exception.

## 4. throw keyword

~~~csharp
static void Withdraw(decimal balance, decimal amount)
{
    if (amount <= 0)
        throw new ArgumentException("Amount must be positive.");

    if (amount > balance)
        throw new InvalidOperationException("Insufficient balance.");
}
~~~

Use throw to report that a method cannot complete its intended operation.

## 5. Custom exception

~~~csharp
class InsufficientBalanceException : Exception
{
    public InsufficientBalanceException(string message)
        : base(message)
    {
    }
}
~~~

Use it:

~~~csharp
static void Withdraw(decimal balance, decimal amount)
{
    if (amount > balance)
    {
        throw new InsufficientBalanceException(
            "The account does not have enough balance.");
    }
}
~~~

A custom exception is useful when a domain-specific error needs to be distinguished from general runtime errors. Do not create custom exception classes for every simple validation failure.

## 6. Exception propagation

If a method does not handle an exception, it can propagate to its caller. A higher-level method may catch it.

~~~csharp
static int Divide(int a, int b)
{
    return a / b;
}

static void Main()
{
    try
    {
        Console.WriteLine(Divide(10, 0));
    }
    catch (DivideByZeroException)
    {
        Console.WriteLine("Cannot divide by zero.");
    }
}
~~~

## 7. throw vs throw ex

Inside a catch block:

~~~csharp
catch (Exception)
{
    throw; // preserves the original stack trace
}
~~~

Avoid:

~~~csharp
catch (Exception ex)
{
    throw ex; // resets stack trace information
}
~~~

If you cannot add useful handling, often the best choice is not to catch the exception at all.

## 8. Exception filters

~~~csharp
try
{
    // operation
}
catch (Exception ex) when (ex.Message.Contains("network"))
{
    Console.WriteLine("Network-related error.");
}
~~~

Exception filters add a condition to a catch clause.

## 9. C# vs Java exception handling

- C# does not have Java-style checked exceptions.
- A C# method does not need to declare throws for checked exceptions.
- Both languages support try/catch/finally and custom exception classes.
- C# commonly uses ArgumentException, ArgumentNullException and InvalidOperationException for contract violations.

## 10. Validation vs exceptions

For ordinary invalid user input, TryParse is often cleaner than using exceptions for normal control flow.

~~~csharp
if (!int.TryParse(Console.ReadLine(), out int age))
{
    Console.WriteLine("Invalid age");
    return;
}
~~~

Use exceptions for exceptional conditions or when a method contract cannot be fulfilled.

## 11. IPA relevance

**IMPORTANT — IPA CORE:** Understand null handling, empty results, invalid indexes and parsing failures. Some IPA methods use null or a sentinel value to indicate no result; follow the question's contract rather than throwing an exception automatically.

**ADVANCED / EXTRA:** Custom exceptions and exception filters are useful for interviews and real projects. The basic assessment priority is knowing try/catch, common exceptions and safe validation.
