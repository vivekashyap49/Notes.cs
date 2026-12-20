# 08 — Abstraction, Interfaces, Structs, Enums and Records

## 1. Abstraction

Abstraction exposes what an object can do while hiding implementation details.

For example, a user calls Pay() without needing to know the internal payment gateway steps.

## 2. Abstract classes

An abstract class cannot be instantiated directly. It can contain:
- Abstract methods without a body.
- Concrete methods with an implementation.
- Fields, properties and constructors.

~~~csharp
abstract class Shape
{
    public abstract double CalculateArea();

    public void PrintType()
    {
        Console.WriteLine("I am a shape");
    }
}

class Circle : Shape
{
    public double Radius { get; set; }

    public Circle(double radius)
    {
        Radius = radius;
    }

    public override double CalculateArea()
    {
        return Math.PI * Radius * Radius;
    }
}
~~~

~~~csharp
Shape shape = new Circle(5);
Console.WriteLine(shape.CalculateArea());
~~~

## 3. Interfaces

An interface defines a contract that implementing types must satisfy.

~~~csharp
interface IPayable
{
    decimal CalculatePay();
}

class Employee : IPayable
{
    public decimal MonthlySalary { get; set; }

    public decimal CalculatePay()
    {
        return MonthlySalary;
    }
}

class Freelancer : IPayable
{
    public decimal HourlyRate { get; set; }
    public int Hours { get; set; }

    public decimal CalculatePay()
    {
        return HourlyRate * Hours;
    }
}
~~~

~~~csharp
IPayable[] people =
{
    new Employee { MonthlySalary = 50000 },
    new Freelancer { HourlyRate = 500, Hours = 40 }
};

foreach (IPayable person in people)
{
    Console.WriteLine(person.CalculatePay());
}
~~~

A class can implement multiple interfaces:

~~~csharp
interface IPrintable { void Print(); }
interface ISavable { void Save(); }

class Report : IPrintable, ISavable
{
    public void Print() { Console.WriteLine("Printing"); }
    public void Save() { Console.WriteLine("Saving"); }
}
~~~

## 4. Abstract class vs interface

| Abstract class | Interface |
|---|---|
| Can have instance state/fields | Primarily defines a contract |
| Can have constructors | No instance constructors |
| A class can inherit one base class | A class can implement multiple interfaces |
| Can contain abstract and concrete members | Can declare required members and, in modern C#, default implementations |
| Useful for closely related types sharing state/implementation | Useful for capabilities/contracts across unrelated types |

Choose based on the design. Do not say “interface is always better” or “abstract class is always better.”

## 5. Static classes

A static class cannot be instantiated or inherited. It contains static members.

~~~csharp
static class MathHelper
{
    public static int Square(int number)
    {
        return number * number;
    }
}

Console.WriteLine(MathHelper.Square(5));
~~~

A static method is suitable for a calculation that does not depend on an object's instance state. Many IPA helper methods are static for this reason.

## 6. Structs

A struct is a value type. It is useful for small values that represent a single piece of data, such as coordinates or a measurement.

~~~csharp
struct Point
{
    public int X { get; set; }
    public int Y { get; set; }

    public Point(int x, int y)
    {
        X = x;
        Y = y;
    }
}

Point first = new Point(2, 3);
Point second = first;
second.X = 99;

Console.WriteLine(first.X); // 2
~~~

Structs have value-copy semantics. A class has reference semantics. Do not use a struct merely because it seems shorter than a class.

## 7. Records

A record is useful for data-centric types and provides value-based equality by default.

~~~csharp
public record Person(string Name, int Age);

Person first = new Person("Asha", 22);
Person second = new Person("Asha", 22);

Console.WriteLine(first == second); // true
~~~

Records can be class records or record structs. They are useful in modern .NET code, but a traditional class is perfectly fine for IPA model classes.

## 8. Enum

An enum represents a fixed set of named constants.

~~~csharp
enum OrderStatus
{
    Pending,
    Paid,
    Shipped,
    Delivered,
    Cancelled
}

OrderStatus status = OrderStatus.Paid;
Console.WriteLine(status);
~~~

By default, the first enum member has value 0 and subsequent members increase by one. Explicit numeric values can be assigned.

## 9. Nested classes

A class can be declared inside another class. Nested classes are useful when the inner type is closely related to the outer type.

~~~csharp
class University
{
    public class Department
    {
        public string Name { get; set; } = "";
    }
}

University.Department department = new University.Department
{
    Name = "Computer Science"
};
~~~

## 10. When to use which type

| Need | Choose |
|---|---|
| General object with identity and behaviour | class |
| Small value-like type | struct |
| Data model with value-based equality | record |
| Fixed named options | enum |
| Shared implementation and common state | abstract class |
| Common capability/contract | interface |
| Utility methods with no instance state | static class |

## 11. IPA relevance

- **IMPORTANT — IPA CORE:** Know what a class is, what an object is, how constructors work, and how model classes are used.
- **IMPORTANT — IPA THEORY:** Know the four OOP pillars, abstract class vs interface, inheritance and polymorphism.
- **ADVANCED / EXTRA:** Records, record structs, default interface implementations and nested types are useful language features, but learn the core OOP model first.
