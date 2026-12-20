# 07 — OOP Part 2: Four Pillars, Inheritance and Polymorphism

## 1. The four pillars of OOP

| Pillar | Meaning | Main C# tools |
|---|---|---|
| Encapsulation | Protect data and control access | private fields, properties, methods |
| Inheritance | Reuse/extend an existing type | : BaseClass |
| Polymorphism | One contract, different behaviours | virtual, override, interface |
| Abstraction | Expose essentials, hide implementation | abstract class, interface |

## 2. Encapsulation

Encapsulation combines data and behaviour while controlling direct access to internal state.

~~~csharp
class BankAccount
{
    private decimal _balance;

    public decimal Balance
    {
        get { return _balance; }
    }

    public void Deposit(decimal amount)
    {
        if (amount <= 0)
            throw new ArgumentException("Amount must be positive.");

        _balance += amount;
    }

    public bool Withdraw(decimal amount)
    {
        if (amount <= 0 || amount > _balance)
            return false;

        _balance -= amount;
        return true;
    }
}
~~~

The caller cannot directly set Balance to an invalid value.

**IPA connection:** Private fields with public getters/setters are common in model classes. If a question expects simple setters, implement those; use validation when required by the problem.

## 3. Inheritance

Inheritance allows a derived class to reuse and extend a base class.

~~~csharp
class Vehicle
{
    public string Brand { get; set; }

    public Vehicle(string brand)
    {
        Brand = brand;
    }

    public void Start()
    {
        Console.WriteLine($"{Brand} started");
    }
}

class Car : Vehicle
{
    public int Doors { get; set; }

    public Car(string brand, int doors) : base(brand)
    {
        Doors = doors;
    }
}
~~~

- Vehicle is the base/parent class.
- Car is the derived/child class.
- : Vehicle means Car inherits from Vehicle.
- base(brand) calls the parent constructor.

## 4. Inheritance types

Common conceptual structures:

1. Single: A derives from B.
2. Multilevel: C derives from B, and B derives from A.
3. Hierarchical: B and C both derive from A.
4. Multiple: one class derives from more than one base class.

C# classes support single class inheritance. A class cannot inherit from two classes. Multiple contracts can be implemented through interfaces.

~~~csharp
class Animal { }
class Mammal : Animal { }
class Dog : Mammal { } // multilevel

class Cat : Animal { } // hierarchical
~~~

## 5. base keyword

Use base to call a base-class constructor or access a base-class member.

~~~csharp
class Employee
{
    public string Name { get; }

    public Employee(string name)
    {
        Name = name;
    }

    public virtual void Display()
    {
        Console.WriteLine($"Employee: {Name}");
    }
}

class Manager : Employee
{
    public string Department { get; }

    public Manager(string name, string department) : base(name)
    {
        Department = department;
    }

    public override void Display()
    {
        base.Display();
        Console.WriteLine($"Department: {Department}");
    }
}
~~~

## 6. Method overloading vs overriding

| Overloading | Overriding |
|---|---|
| Same method name, different parameter list | Derived class replaces virtual base behaviour |
| Usually in same class | Requires inheritance |
| Compile-time overload resolution | Runtime dispatch for virtual calls |
| Does not require virtual | Base method must be virtual/abstract/override |

### Overloading

~~~csharp
class Calculator
{
    public int Add(int a, int b) => a + b;
    public int Add(int a, int b, int c) => a + b + c;
    public double Add(double a, double b) => a + b;
}
~~~

### Overriding

~~~csharp
class Animal
{
    public virtual void Sound()
    {
        Console.WriteLine("Some sound");
    }
}

class Dog : Animal
{
    public override void Sound()
    {
        Console.WriteLine("Bark");
    }
}
~~~

## 7. Runtime polymorphism

A base-class reference can refer to a derived-class object. When a virtual method is called, the derived override executes.

~~~csharp
Animal animal = new Dog();
animal.Sound(); // Bark
~~~

This is runtime polymorphism.

**IMPORTANT — IPA CORE:** Understand class inheritance and polymorphism for theory questions. Do not force inheritance into an IPA problem if the question only needs separate model classes and static processing methods.

## 8. Upcasting and downcasting

~~~csharp
Dog dog = new Dog();
Animal animal = dog; // upcasting; implicit

if (animal is Dog actualDog)
{
    actualDog.Sound();
}
~~~

- Upcasting: derived type to base type.
- Downcasting: base reference to derived type; can fail if the runtime object is not that derived type.
- Prefer pattern matching with is when checking a runtime type.

## 9. The new keyword and method hiding

~~~csharp
class Parent
{
    public void Show() => Console.WriteLine("Parent");
}

class Child : Parent
{
    public new void Show() => Console.WriteLine("Child");
}
~~~

new hides a base member; it does not override virtual behaviour. Use override when you intend runtime polymorphism.

## 10. Sealed classes and methods

A sealed class cannot be inherited.

~~~csharp
sealed class SecurityToken
{
}
~~~

A sealed override prevents further derived classes from overriding that method.

~~~csharp
class Base
{
    public virtual void Print() { }
}

class Middle : Base
{
    public sealed override void Print() { }
}
~~~

## 11. Constructor execution order

When a derived object is created, base-class construction happens before the derived constructor body. The base constructor is called through base(...), explicitly or implicitly.

~~~csharp
class Parent
{
    public Parent()
    {
        Console.WriteLine("Parent constructor");
    }
}

class Child : Parent
{
    public Child()
    {
        Console.WriteLine("Child constructor");
    }
}
~~~

Creating new Child() prints Parent constructor first, then Child constructor.

## 12. Common interview checks

- Can C# inherit from multiple classes? No.
- Can a class implement multiple interfaces? Yes.
- Can a constructor be virtual? No.
- Can a static method be overridden? No; static methods are not virtual instance methods.
- Does overloading require a different return type? No; the parameter list must differ.
- Does overriding require the same method signature? The override must match the inherited virtual/abstract member's signature and compatible return rules.
- Does private data automatically become accessible to a derived class? No.
