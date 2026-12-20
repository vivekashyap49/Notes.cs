# 13 — Delegates, Lambda Expressions and Events

## 1. What is a delegate?

A delegate is a type-safe reference to a method. It defines the method signature that can be called through the delegate.

~~~csharp
delegate int Operation(int a, int b);

static int Add(int a, int b) => a + b;

Operation operation = Add;
Console.WriteLine(operation(10, 20)); // 30
~~~

The method assigned to a delegate must have a compatible signature.

## 2. Multicast delegates

A delegate can refer to more than one compatible method.

~~~csharp
delegate void Notify();

static void SendEmail() => Console.WriteLine("Email sent");
static void SendSms() => Console.WriteLine("SMS sent");

Notify notification = SendEmail;
notification += SendSms;

notification();
~~~

Both methods execute in invocation-list order. For a delegate with a return value, the final invoked method's return value is returned.

## 3. Built-in delegates: Action, Func and Predicate

| Type | Purpose |
|---|---|
| Action | Represents a method that returns void |
| Func | Represents a method that returns a value |
| Predicate<T> | Represents a method that returns bool for a T |

~~~csharp
Action<string> print = message => Console.WriteLine(message);
print("Hello");

Func<int, int, int> add = (a, b) => a + b;
Console.WriteLine(add(2, 3));

Predicate<int> isEven = number => number % 2 == 0;
Console.WriteLine(isEven(10));
~~~

Func's final generic type parameter is the return type. For Func<int, int, int>, the first two int values are inputs and the last int is the return type.

## 4. Lambda expressions

~~~csharp
Func<int, int> square = number => number * number;
Console.WriteLine(square(5)); // 25
~~~

A lambda can be:
- Expression-bodied: x => x * 2
- Statement-bodied: x => { int y = x * 2; return y; }

Lambdas are used heavily with LINQ:

~~~csharp
using System.Linq;

int[] numbers = { 1, 2, 3, 4, 5 };
var even = numbers.Where(number => number % 2 == 0);
~~~

**IMPORTANT — IPA CORE:** Understand the lambda syntax used by Where, Select, OrderBy and other LINQ methods.

## 5. Events

An event provides a publish/subscribe mechanism. One object publishes that something happened; other objects subscribe to be notified.

~~~csharp
class Alarm
{
    public event Action? Ring;

    public void Trigger()
    {
        Ring?.Invoke();
    }
}

Alarm alarm = new Alarm();
alarm.Ring += () => Console.WriteLine("Alarm received");
alarm.Trigger();
~~~

The ?.Invoke() call safely invokes the event only when there are subscribers.

## 6. EventHandler pattern

~~~csharp
class TemperatureChangedEventArgs : EventArgs
{
    public double Temperature { get; }

    public TemperatureChangedEventArgs(double temperature)
    {
        Temperature = temperature;
    }
}

class Thermometer
{
    public event EventHandler<TemperatureChangedEventArgs>? TemperatureChanged;

    public void SetTemperature(double value)
    {
        TemperatureChanged?.Invoke(
            this,
            new TemperatureChangedEventArgs(value));
    }
}
~~~

Events are useful in UI systems, messaging, notifications and decoupled application components.

## 7. Delegate vs event

- A delegate is a type that represents callable method references.
- An event controls how outside code subscribes/unsubscribes to notifications.
- External code can usually use += and -= on an event but cannot invoke it directly.

## 8. IPA relevance

**ADVANCED / EXTRA:** Delegates and events are important C# concepts and may appear in theory or framework-oriented assessments. For object-based IPA coding, prioritise classes, arrays, collections and LINQ first.
