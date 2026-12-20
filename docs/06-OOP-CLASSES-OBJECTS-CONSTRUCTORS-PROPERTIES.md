# 06 — OOP Part 1: Classes, Objects, Constructors and Properties

## 1. What is OOP?

Object-Oriented Programming organises code around objects that combine data and behaviour.

A class defines a type. An object is an instance of that class.

Real-world example:
- Class: Student.
- Data: Id, Name, Marks.
- Behaviour: CalculateGrade(), DisplayDetails().

## 2. Class and object

~~~csharp
using System;

class Student
{
    public int Id;
    public string Name = "";
    public double Marks;

    public void Display()
    {
        Console.WriteLine($"{Id} - {Name} - {Marks}");
    }
}

class Program
{
    static void Main()
    {
        Student first = new Student();
        first.Id = 101;
        first.Name = "Asha";
        first.Marks = 88.5;

        Student second = new Student
        {
            Id = 102,
            Name = "Ravi",
            Marks = 91.0
        };

        first.Display();
        second.Display();
    }
}
~~~

- **class Student:** Defines a class.
- **new Student():** Creates an object.
- **first / second:** Reference variables that refer to objects.
- **. operator:** Accesses accessible members.

## 3. Fields vs properties

A field is a variable declared inside a type. A property provides controlled access through get and/or set accessors.

~~~csharp
class Employee
{
    private double _salary; // field

    public double Salary   // property
    {
        get { return _salary; }
        set
        {
            if (value >= 0)
                _salary = value;
        }
    }
}
~~~

Auto-implemented property:

~~~csharp
class Course
{
    public int Id { get; set; }
    public string Name { get; set; } = "";
    public int Quiz { get; set; }
}
~~~

Read-only property:

~~~csharp
public int Id { get; }

public Student(int id)
{
    Id = id;
}
~~~

Init-only property:

~~~csharp
public string Code { get; init; } = "";
~~~

An init property can be set during object construction or an object initializer, but not later in ordinary code.

### Java comparison

| Java | C# |
|---|---|
| private String name; | private string _name = ""; |
| getName() | Name property getter |
| setName(value) | Name = value |
| get/set methods | get; set; property accessors |

C# properties are not simply public fields. They can contain validation and computed logic.

## 4. Constructors

A constructor initialises an object. It has the same name as the class and no return type.

### Parameterless constructor

~~~csharp
class Person
{
    public string Name { get; set; } = "Unknown";

    public Person()
    {
        Name = "Unknown";
    }
}
~~~

### Parameterised constructor

~~~csharp
class Person
{
    public string Name { get; set; }
    public int Age { get; set; }

    public Person(string name, int age)
    {
        Name = name;
        Age = age;
    }
}
~~~

### Constructor overloading

~~~csharp
class Student
{
    public string Name { get; set; }
    public int Roll { get; set; }
    public double Marks { get; set; }

    public Student() : this("Unknown", 0, 0)
    {
    }

    public Student(string name, int roll) : this(name, roll, 0)
    {
    }

    public Student(string name, int roll, double marks)
    {
        Name = name;
        Roll = roll;
        Marks = marks;
    }
}
~~~

The : this(...) syntax calls another constructor in the same class.

**Important rule:** If you declare any instance constructor, C# does not automatically provide the implicit parameterless constructor. Add one yourself if the code needs it.

## 5. The this keyword

this refers to the current object.

~~~csharp
class Employee
{
    private int id;

    public Employee(int id)
    {
        this.id = id;
    }
}
~~~

It is useful when a parameter and a field have the same name, and for constructor chaining.

## 6. Object initializers

~~~csharp
Student student = new Student
{
    Name = "Neha",
    Roll = 15,
    Marks = 92.5
};
~~~

Object initializers set accessible properties after the constructor runs.

## 7. Static members

A static member belongs to the type, not to each individual object.

~~~csharp
class Counter
{
    public static int TotalCreated { get; private set; }

    public Counter()
    {
        TotalCreated++;
    }
}

Counter first = new Counter();
Counter second = new Counter();

Console.WriteLine(Counter.TotalCreated); // 2
~~~

Access static members using the class name: Counter.TotalCreated.

An instance member belongs to a particular object and is accessed through an object reference.

## 8. Access modifiers

| Modifier | Meaning |
|---|---|
| public | Accessible wherever the containing type is accessible |
| private | Accessible only within the containing type |
| protected | Accessible within the type and derived types |
| internal | Accessible within the same assembly |
| protected internal | Same assembly OR derived types |
| private protected | Same assembly AND derived types |

For a beginner:
- Keep data fields private.
- Expose required data through public properties or methods.
- Make a member public only when other code needs it.

## 9. A complete IPA-style model class

**IMPORTANT — ASKED IN IPA:** Model classes with a parameterised constructor and getters/setters are central to object-based IPA questions.

~~~csharp
class Player
{
    public int Id { get; set; }
    public string Name { get; set; }
    public string Country { get; set; }
    public int Matches { get; set; }
    public int Runs { get; set; }

    public Player(int id, string name, string country, int matches, int runs)
    {
        Id = id;
        Name = name;
        Country = country;
        Matches = matches;
        Runs = runs;
    }
}
~~~

Create objects:

~~~csharp
Player[] players =
{
    new Player(1, "Rohit", "India", 50, 1800),
    new Player(2, "Smith", "Australia", 40, 1500),
    new Player(3, "Virat", "India", 60, 2200)
};
~~~

## 10. Null and nullable reference types

A reference variable can be null, meaning it does not currently refer to an object.

~~~csharp
Player? selectedPlayer = null;

if (selectedPlayer != null)
{
    Console.WriteLine(selectedPlayer.Name);
}
~~~

The question's required return type may use null to represent “no matching record.” For nullable reference types, write Player? to communicate that null is possible.

For value types, use nullable syntax:

~~~csharp
int? selectedId = null;
double? average = null;
~~~

A normal int cannot be null.

## 11. ToString and object identity

Every C# type ultimately derives from object. ToString() returns a string representation.

~~~csharp
class Student
{
    public string Name { get; set; } = "";

    public override string ToString()
    {
        return $"Student: {Name}";
    }
}
~~~

Overriding ToString() makes debugging and display easier.

## 12. Common IPA class mistakes

1. Wrong constructor parameter order.
2. Assigning a parameter to itself instead of the property: use this.Id = Id when both names are the same.
3. Forgetting that strings use string, not String in normal style (both refer to System.String).
4. Declaring a property with a type that does not match the required input.
5. Returning a class object when the method requires an array of objects.
6. Returning null for a value type.
7. Forgetting to initialise non-nullable string properties.
8. Making every member static even though each object has its own data.
