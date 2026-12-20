# 02 — Variables, Data Types, Type Conversion and Operators

## 1. Variables

A variable is a named storage location with a data type.

~~~csharp
int age = 23;
string name = "Vivek";
double percentage = 87.5;
bool isPassed = true;
~~~

Declaration and initialization:

~~~csharp
int count;       // declaration
count = 10;      // assignment
int total = 50;  // declaration + initialization
~~~

C# is statically and strongly typed: a variable has a known type and the compiler checks many invalid operations before execution.

## 2. Built-in data types

| Type | Typical size | Example | Use |
|---|---:|---|---|
| byte | 8-bit |  byte x = 200; | Small non-negative integer |
| short | 16-bit | short x = 1200; | Small integer |
| int | 32-bit | int age = 23; | Most whole-number problems |
| long | 64-bit | long population = 9000000000L; | Large whole numbers |
| float | 32-bit | float price = 2.5f; | Lower-precision decimal |
| double | 64-bit | double average = 87.25; | Common decimal calculations |
| decimal | 128-bit decimal representation | decimal amount = 99.95m; | Financial values |
| char | 16-bit UTF-16 code unit | char grade = 'A'; | One character/code unit |
| bool | logical | bool active = true; | true or false |
| string | reference type | string city = "Kolkata"; | Text |

Notes:
- Use **int** for most IPA counts, IDs and array indexes unless the question specifies otherwise.
- Use **double** when the question asks for an average or decimal calculation.
- Use **decimal** for money where decimal precision matters.
- A **char** uses single quotes; a **string** uses double quotes.
- A string can contain many characters and is immutable.

## 3. Value types and reference types

### Value types

A value-type variable stores its value directly. Examples: int, double, bool, char, enum and struct.

~~~csharp
int first = 10;
int second = first;
second = 50;

Console.WriteLine(first);  // 10
Console.WriteLine(second); // 50
~~~

### Reference types

A reference-type variable stores a reference to an object. Examples: class, string, array, object and delegate.

~~~csharp
int[] first = { 10, 20 };
int[] second = first;

second[0] = 99;

Console.WriteLine(first[0]); // 99
~~~

Both array variables refer to the same array object.

Do not oversimplify this as “value types always go on the stack and reference types always go on the heap.” Storage depends on context; the important beginner distinction is value copying versus reference sharing.

## 4. Default values

Fields of a class/struct receive default values automatically. Local variables must be definitely assigned before use.

| Type | Default field value |
|---|---|
| int / long / short | 0 |
| double / float / decimal | 0 |
| bool | false |
| char | '\0' |
| Reference type | null |

~~~csharp
class Employee
{
    public int Id;       // 0 by default
    public string? Name; // null by default
}
~~~

## 5. Constants and readonly

~~~csharp
const double Pi = 3.14159;

class Example
{
    public readonly int CreatedYear;

    public Example(int year)
    {
        CreatedYear = year;
    }
}
~~~

- **const:** Compile-time constant; must be assigned at declaration.
- **readonly:** Can be assigned at declaration or in an instance constructor.

## 6. Type conversion and casting

### Implicit conversion (safe widening)

~~~csharp
int number = 25;
double result = number; // int to double
~~~

### Explicit conversion (narrowing)

~~~csharp
double price = 99.75;
int whole = (int)price; // 99; fractional part is discarded
~~~

### Convert and Parse

~~~csharp
string text = "123";
int a = int.Parse(text);
int b = Convert.ToInt32(text);
~~~

For untrusted input, prefer TryParse:

~~~csharp
if (int.TryParse("123", out int parsed))
{
    Console.WriteLine(parsed);
}
~~~

## 7. Arithmetic operators

~~~csharp
int a = 10, b = 3;

Console.WriteLine(a + b); // 13
Console.WriteLine(a - b); // 7
Console.WriteLine(a * b); // 30
Console.WriteLine(a / b); // 3 (integer division)
Console.WriteLine(a % b); // 1 (remainder)
~~~

**IMPORTANT — IPA CORE:** Integer division can silently remove the fractional part.

~~~csharp
int sum = 5;
int count = 2;

double wrong = sum / count;          // 2.0
double correct = (double)sum / count; // 2.5
~~~

## 8. Increment and decrement

~~~csharp
int x = 5;
Console.WriteLine(x++); // prints 5, then x becomes 6
Console.WriteLine(++x); // x becomes 7, then prints 7
Console.WriteLine(x--); // prints 7, then x becomes 6
Console.WriteLine(--x); // x becomes 5, then prints 5
~~~

- **x++:** Use current value, then increment.
- **++x:** Increment first, then use new value.

## 9. Relational and logical operators

~~~csharp
int marks = 80;

Console.WriteLine(marks == 80); // true
Console.WriteLine(marks != 50); // true
Console.WriteLine(marks > 60);  // true
Console.WriteLine(marks <= 80); // true

bool hasId = true;
bool isActive = false;

Console.WriteLine(hasId && isActive); // false
Console.WriteLine(hasId || isActive); // true
Console.WriteLine(!hasId);            // false
~~~

- **&&:** Logical AND; both conditions must be true.
- **||:** Logical OR; at least one must be true.
- **!:** Logical NOT.
- **&& and || short-circuit:** the right side may not execute if the left side determines the result.

## 10. Assignment, conditional and null operators

~~~csharp
int total = 10;
total += 5; // 15
total -= 2; // 13
total *= 2; // 26

int age = 20;
string status = age >= 18 ? "Adult" : "Minor";

string? name = null;
string displayName = name ?? "Unknown";
~~~

- **?:** Conditional/ternary operator.
- **??:** Use right-side value when left side is null.
- **?.:** Null-conditional member access.
- **??=:** Assign only if current value is null.

~~~csharp
string? customerName = null;
int? length = customerName?.Length;
~~~

## 11. Bitwise operators

~~~csharp
int a = 5; // 0101
int b = 3; // 0011

Console.WriteLine(a & b);  // 1
Console.WriteLine(a | b);  // 7
Console.WriteLine(a ^ b);  // 6
Console.WriteLine(a << 1); // 10
Console.WriteLine(a >> 1); // 2
~~~

These operate on the binary representation of integral values. Learn them after fundamentals; they are not the first priority for object-based IPA problems.

## 12. Operator precedence

Multiplication and division generally happen before addition and subtraction. Use parentheses whenever the intended order might be unclear.

~~~csharp
int result = 2 + 3 * 4;   // 14
int clear = (2 + 3) * 4;  // 20
~~~

## 13. Common mistakes

1. Using 3.14 for float without suffix: use 3.14f.
2. Assigning a decimal literal to decimal without m: use 10.5m.
3. Comparing strings with == when the question requires case-insensitive comparison.
4. Dividing two integers when a fractional average is required.
5. Assuming casting double to int rounds; it truncates toward zero.
6. Using = instead of == in a comparison.
7. Ignoring possible null input from ReadLine().

### Quick self-test

- What is 7 / 2 when both operands are int? Answer: 3.
- What is (double)7 / 2? Answer: 3.5.
- What does 8 % 3 return? Answer: 2.
- What does x++ return in an expression? The old value.
- Which type is generally suitable for an IPA average? double, unless the required return type says otherwise.
