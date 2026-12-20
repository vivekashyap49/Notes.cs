# 22 — Equality, Comparison and Comparers in C#

These concepts become important when sorting objects, using custom objects as Dictionary keys, or removing duplicates from collections.

## 1. == vs Equals

For value types, == usually compares values. For reference types, behaviour depends on the type's implementation.

~~~csharp
string first = "hello";
string second = "hello";

Console.WriteLine(first == second);      // true
Console.WriteLine(first.Equals(second)); // true
~~~

String overloads equality to compare text content.

For a normal class that does not override equality, two separate objects are generally compared by reference identity.

## 2. Reference equality

~~~csharp
class Person
{
    public string Name { get; set; } = "";
}

Person first = new Person { Name = "Asha" };
Person second = new Person { Name = "Asha" };

Console.WriteLine(first == second); // false for this ordinary class
Console.WriteLine(ReferenceEquals(first, second)); // false
~~~

The objects contain the same data but are different object instances.

## 3. Value equality for a custom class

If two Employee objects should be considered equal when their IDs match, implement equality deliberately.

~~~csharp
class Employee : IEquatable<Employee>
{
    public int Id { get; set; }
    public string Name { get; set; } = "";

    public bool Equals(Employee? other)
    {
        return other != null && Id == other.Id;
    }

    public override bool Equals(object? obj)
    {
        return obj is Employee other && Equals(other);
    }

    public override int GetHashCode()
    {
        return Id.GetHashCode();
    }
}
~~~

When overriding Equals, also override GetHashCode consistently. Equal objects must have equal hash codes.

## 4. Dictionary and HashSet depend on equality

Dictionary keys and HashSet elements use equality and hash codes to identify duplicates.

~~~csharp
HashSet<Employee> employees = new HashSet<Employee>();

employees.Add(new Employee { Id = 1, Name = "Asha" });
employees.Add(new Employee { Id = 1, Name = "Asha Updated" });

Console.WriteLine(employees.Count); // 1 with the equality implementation above
~~~

Do not modify fields used by equality/hash-code calculations while an object is stored as a Dictionary key or HashSet element. Doing so can make lookup behaviour surprising.

## 5. IComparable<T> — natural ordering

Implement IComparable<T> when a type has a natural default order.

~~~csharp
class Product : IComparable<Product>
{
    public string Name { get; set; } = "";
    public double Price { get; set; }

    public int CompareTo(Product? other)
    {
        if (other == null)
            return 1;

        return Price.CompareTo(other.Price);
    }
}
~~~

Now a List<Product> can use Sort() based on price.

## 6. IComparer<T> — external/custom ordering

Use IComparer<T> when you need a separate sorting rule.

~~~csharp
class ProductNameComparer : IComparer<Product>
{
    public int Compare(Product? first, Product? second)
    {
        if (ReferenceEquals(first, second)) return 0;
        if (first == null) return -1;
        if (second == null) return 1;

        return string.Compare(
            first.Name,
            second.Name,
            StringComparison.OrdinalIgnoreCase);
    }
}
~~~

~~~csharp
products.Sort(new ProductNameComparer());
~~~

## 7. Comparison<T> delegate

For a one-off comparison, use a lambda:

~~~csharp
products.Sort((first, second) =>
    first.Price.CompareTo(second.Price));
~~~

For descending order:

~~~csharp
products.Sort((first, second) =>
    second.Price.CompareTo(first.Price));
~~~

Prefer CompareTo over subtraction. Subtraction can overflow for integer values.

## 8. IEqualityComparer<T>

Use IEqualityComparer<T> when a collection should apply a custom equality rule without changing the model class.

~~~csharp
class EmployeeIdComparer : IEqualityComparer<Employee>
{
    public bool Equals(Employee? first, Employee? second)
    {
        if (ReferenceEquals(first, second)) return true;
        if (first == null || second == null) return false;

        return first.Id == second.Id;
    }

    public int GetHashCode(Employee employee)
    {
        return employee.Id.GetHashCode();
    }
}
~~~

~~~csharp
HashSet<Employee> uniqueEmployees =
    new HashSet<Employee>(new EmployeeIdComparer());
~~~

## 9. IPA relevance

**IMPORTANT — IPA CORE:** You must understand how to compare strings, sort numbers and sort model objects by a property.

**ADVANCED / EXTRA:** Implementing IComparable<T>, IComparer<T>, IEqualityComparer<T>, Equals and GetHashCode is useful for custom object sorting and collection behaviour. For most basic IPA tasks, a simple OrderBy or comparison lambda is sufficient.
