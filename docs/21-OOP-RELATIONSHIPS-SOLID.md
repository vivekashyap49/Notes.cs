# 21 — OOP Relationships and SOLID Principles

## 1. IS-A relationship

Inheritance models an IS-A relationship.

~~~csharp
class Vehicle { }
class Car : Vehicle { } // A Car IS-A Vehicle
~~~

Use inheritance when the derived type can safely be treated as the base type.

## 2. HAS-A relationship

Composition models a HAS-A relationship: one object contains or uses another object.

~~~csharp
class Engine
{
    public void Start()
    {
        Console.WriteLine("Engine started");
    }
}

class Car
{
    private readonly Engine _engine = new Engine();

    public void Start()
    {
        _engine.Start();
    }
}
~~~

A Car HAS-A Engine.

## 3. Association

Association is a general relationship where objects know about or use each other. The objects can exist independently.

Example: A Teacher teaches Students. A teacher object and student objects can exist independently.

## 4. Aggregation

Aggregation is a weaker whole-part relationship. The containing object refers to parts that can exist independently.

~~~csharp
class Department
{
    public List<Teacher> Teachers { get; }

    public Department(List<Teacher> teachers)
    {
        Teachers = teachers;
    }
}

class Teacher
{
    public string Name { get; set; } = "";
}
~~~

Teachers can exist even if a Department object is removed.

## 5. Composition

Composition is a stronger whole-part relationship. The owner controls the lifetime/creation of its internal parts as part of its design.

~~~csharp
class House
{
    private readonly List<Room> _rooms = new List<Room>();

    public House()
    {
        _rooms.Add(new Room("Kitchen"));
        _rooms.Add(new Room("Bedroom"));
    }
}

class Room
{
    public string Name { get; }

    public Room(string name)
    {
        Name = name;
    }
}
~~~

In real software, object lifetime can be more nuanced, but this illustrates the ownership idea.

## 6. Dependency

A class depends on another class when it uses that class to perform its work.

~~~csharp
class ReportService
{
    public void Generate()
    {
        // Uses a reporting component
    }
}
~~~

Good design aims to keep dependencies clear and avoid unnecessary tight coupling.

## 7. Coupling and cohesion

- **Coupling:** How strongly one component depends on another. Lower coupling is usually easier to maintain.
- **Cohesion:** How closely the responsibilities inside one component belong together. Higher cohesion is usually desirable.

## 8. SOLID principles

SOLID is a set of five design principles that help make object-oriented code easier to maintain and extend.

### S — Single Responsibility Principle (SRP)

A class should have one primary responsibility or one reason to change.

Avoid putting employee data, salary calculation, database saving and report generation into one class.

~~~csharp
class Employee
{
    public string Name { get; set; } = "";
    public decimal Salary { get; set; }
}

class SalaryCalculator
{
    public decimal AnnualSalary(Employee employee)
    {
        return employee.Salary * 12;
    }
}
~~~

### O — Open/Closed Principle (OCP)

Software entities should be open for extension but closed for modification.

~~~csharp
interface IDiscount
{
    decimal Apply(decimal price);
}

class NoDiscount : IDiscount
{
    public decimal Apply(decimal price) => price;
}

class TenPercentDiscount : IDiscount
{
    public decimal Apply(decimal price) => price * 0.90m;
}

class Checkout
{
    public decimal Calculate(decimal price, IDiscount discount)
    {
        return discount.Apply(price);
    }
}
~~~

A new discount strategy can be added without rewriting Checkout.

### L — Liskov Substitution Principle (LSP)

A derived type should be usable wherever its base type is expected without breaking the program's correctness.

If a base type promises that every object can Fly(), a Penguin subtype that throws NotSupportedException for Fly() violates that expectation. Model flying as a separate capability/interface instead.

~~~csharp
class Bird
{
    public void Eat() { }
}

interface IFlyable
{
    void Fly();
}

class Sparrow : Bird, IFlyable
{
    public void Fly() { }
}

class Penguin : Bird
{
    // Penguin does not claim to implement IFlyable.
}
~~~

### I — Interface Segregation Principle (ISP)

Prefer small, focused interfaces instead of forcing classes to implement methods they do not need.

~~~csharp
interface IWorkable
{
    void Work();
}

interface IEatable
{
    void Eat();
}

class Human : IWorkable, IEatable
{
    public void Work() { }
    public void Eat() { }
}

class Robot : IWorkable
{
    public void Work() { }
}
~~~

### D — Dependency Inversion Principle (DIP)

High-level policy should depend on abstractions rather than concrete low-level implementations.

~~~csharp
interface IMessageSender
{
    void Send(string message);
}

class EmailSender : IMessageSender
{
    public void Send(string message)
    {
        Console.WriteLine("Email: " + message);
    }
}

class AlertService
{
    private readonly IMessageSender _sender;

    public AlertService(IMessageSender sender)
    {
        _sender = sender;
    }

    public void SendAlert()
    {
        _sender.Send("System alert");
    }
}
~~~

AlertService can work with any IMessageSender implementation.

## 9. Inheritance vs composition

| Inheritance | Composition |
|---|---|
| IS-A relationship | HAS-A relationship |
| Reuses and extends base behaviour | Combines objects with focused responsibilities |
| Creates a stronger type hierarchy | Often gives more flexibility |
| Can create tight coupling | Can reduce coupling when abstractions are used |

Do not use inheritance only to avoid writing a few lines of code. Prefer composition when the relationship is “has a” rather than “is a.”

## 10. Interview quick checks

- Association is a general object relationship.
- Aggregation is a weaker whole-part relationship.
- Composition is a stronger ownership relationship.
- Inheritance models IS-A.
- Composition models HAS-A.
- Low coupling and high cohesion are desirable design goals.
- SOLID expands to SRP, OCP, LSP, ISP and DIP.

## 11. IPA priority

**IMPORTANT — OOP THEORY:** Learn the four pillars, IS-A vs HAS-A, abstract class vs interface and method overriding first.

**ADVANCED / EXTRA:** Aggregation, composition and SOLID are valuable for interviews and project design. They are not a replacement for the core coding skills needed in object-based IPA problems.
