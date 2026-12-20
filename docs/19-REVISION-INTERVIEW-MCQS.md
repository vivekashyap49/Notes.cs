# 19 — C# Quick Revision, Interview Questions and MCQs

## 1. Fundamentals

**Q1. What is C#?**  
A modern, statically typed, object-oriented language used on the .NET platform.

**Q2. What is .NET?**  
A development platform containing a runtime, libraries, SDK and tools.

**Q3. What is CLR?**  
The Common Language Runtime executes managed .NET code and provides services such as garbage collection and exception handling.

**Q4. What is the difference between int and double?**  
int stores whole numbers; double stores floating-point numbers.

**Q5. What is the difference between Parse and TryParse?**  
Parse throws on invalid input; TryParse returns false and avoids a format exception.

**Q6. What is the difference between Write and WriteLine?**  
Write does not automatically add a new line; WriteLine does.

## 2. OOP

**Q7. Class vs object?**  
A class defines a type; an object is an instance of that type.

**Q8. What is encapsulation?**  
Combining data and behaviour while controlling access to internal state.

**Q9. What is inheritance?**  
Creating a derived type that reuses or extends a base type.

**Q10. What is polymorphism?**  
Using a common base type or interface while different concrete types provide different behaviour.

**Q11. What is abstraction?**  
Exposing essential operations while hiding implementation details.

**Q12. Overloading vs overriding?**  
Overloading changes the parameter list; overriding replaces inherited virtual behaviour.

**Q13. Can C# support multiple class inheritance?**  
No. A class has one direct base class but can implement multiple interfaces.

**Q14. Abstract class vs interface?**  
An abstract class can share state and implementation; an interface defines a contract/capability. A class can implement multiple interfaces.

**Q15. What is a constructor?**  
A special member used to initialise an object; it has the class name and no return type.

**Q16. What does this mean?**  
The current object instance.

**Q17. What does base mean?**  
The base-class portion/member of the current derived object; also used to call a base constructor.

**Q18. What is a property?**  
A member that provides get/set accessors to data, potentially with validation or computed logic.

**Q19. Static vs instance member?**  
Static belongs to the type; instance belongs to an object.

## 3. Collections

**Q20. Array vs List<T>?**  
An array has a fixed length; List<T> can grow and shrink dynamically.

**Q21. List<T> vs Dictionary<TKey,TValue>?**  
List is an ordered sequence accessed by index; Dictionary maps unique keys to values.

**Q22. Dictionary vs HashSet?**  
Dictionary stores key/value pairs; HashSet stores unique values.

**Q23. Stack vs Queue?**  
Stack is LIFO; Queue is FIFO.

**Q24. What is a generic collection?**  
A collection whose element/key/value types are specified through type parameters, providing type safety.

**Q25. Why use TryGetValue?**  
It safely checks whether a dictionary key exists and retrieves its value without throwing for a missing key.

## 4. LINQ

**Q26. What does Where do?**  
Filters elements using a predicate.

**Q27. What does Select do?**  
Projects/transforms each element into another value.

**Q28. What does OrderBy do?**  
Sorts a sequence in ascending order by a key.

**Q29. What does GroupBy do?**  
Groups elements that share a key.

**Q30. What does Distinct do?**  
Removes duplicate values according to equality rules.

**Q31. What is deferred execution?**  
Some LINQ queries are evaluated when enumerated, not when the query variable is first created.

**Q32. What happens if Average is called on an empty numeric sequence?**  
It throws InvalidOperationException. Check for an empty sequence first.

## 5. Exceptions and advanced topics

**Q33. What is an exception?**  
An object representing an error or unexpected condition during execution.

**Q34. What is finally used for?**  
Cleanup code that should run during normal or exceptional control flow.

**Q35. What is a delegate?**  
A type-safe reference to a method with a compatible signature.

**Q36. What is an event?**  
A publisher/subscriber notification mechanism built on delegates.

**Q37. What does async/await do?**  
It makes asynchronous operations easier to compose without blocking while awaiting I/O.

**Q38. What is garbage collection?**  
Automatic reclamation of memory used by unreachable managed objects.

## 6. MCQ practice

### MCQ 1
What is the output?

~~~csharp
int a = 7;
int b = 2;
Console.WriteLine(a / b);
~~~

A. 3.5  
B. 3  
C. 4  
D. Compilation error

**Answer: B — 3.** Both operands are integers, so integer division is performed.

### MCQ 2
Which property gives the number of elements in an array?

A. Count  
B. Size  
C. Length  
D. Capacity

**Answer: C — Length.**

### MCQ 3
Which property gives the number of elements in List<T>?

A. Length  
B. Count  
C. Size  
D. Capacity

**Answer: B — Count.**

### MCQ 4
Which collection prevents duplicate values?

A. List<T>  
B. Array  
C. HashSet<T>  
D. Queue<T>

**Answer: C — HashSet<T>.**

### MCQ 5
Which collection stores key/value pairs?

A. Stack<T>  
B. Dictionary<TKey,TValue>  
C. HashSet<T>  
D. LinkedList<T>

**Answer: B — Dictionary<TKey,TValue>.**

### MCQ 6
What does ++x do?

A. Returns old value then increments  
B. Increments first then returns new value  
C. Decrements first  
D. No operation

**Answer: B.**

### MCQ 7
Which keyword allows a derived class to replace a virtual base method?

A. overload  
B. new  
C. override  
D. sealed

**Answer: C — override.**

### MCQ 8
Which keyword prevents a class from being inherited?

A. static  
B. sealed  
C. private  
D. readonly

**Answer: B — sealed.**

### MCQ 9
Which LINQ method filters elements?

A. Select  
B. Where  
C. OrderBy  
D. GroupBy

**Answer: B — Where.**

### MCQ 10
What does OrderByDescending do?

A. Sorts ascending  
B. Sorts descending  
C. Removes duplicates  
D. Groups values

**Answer: B — Sorts descending.**

### MCQ 11
What does FirstOrDefault return when no reference-type element matches?

A. Always throws  
B. null/default  
C. -1  
D. Empty list

**Answer: B — default value, which is null for a reference type.**

### MCQ 12
Which method safely parses an integer from text?

A. int.Convert  
B. int.TryParse  
C. int.Read  
D. int.Scan

**Answer: B — int.TryParse.**

### MCQ 13
Which keyword is used to call a base-class constructor?

A. super  
B. parent  
C. base  
D. this

**Answer: C — base.**

### MCQ 14
What does a Queue<T> follow?

A. LIFO  
B. FIFO  
C. Random order  
D. Sorted order

**Answer: B — FIFO.**

### MCQ 15
What does Distinct().OrderByDescending(x => x).Skip(1) select?

A. Maximum value  
B. Minimum value  
C. Second distinct highest value, if one exists  
D. Second element in original order

**Answer: C.**

## 7. Short coding questions to practise

1. Create a Student class with a parameterised constructor and properties.
2. Store five Employee objects in an array.
3. Find the employee with the highest salary.
4. Return all players from a given country.
5. Sort courses by hands-on score.
6. Calculate average quiz marks for a given admin.
7. Count employees whose age equals a given value.
8. Find the second distinct lowest salary.
9. Count character frequencies with Dictionary<char,int>.
10. Remove all cars having a given ID.
11. Group employees by department and calculate average salary.
12. Handle invalid integer input with TryParse.

## 8. Final assessment checklist

- [ ] I can create and run a console project.
- [ ] I understand int, double, string, bool and char.
- [ ] I can use if, switch, for, while and foreach.
- [ ] I can write methods with exact return types.
- [ ] I can create classes, objects and constructors.
- [ ] I understand fields, properties and access modifiers.
- [ ] I can explain all four OOP pillars.
- [ ] I can use arrays and List<T>.
- [ ] I can use Dictionary and HashSet.
- [ ] I can filter, sort, group and aggregate records.
- [ ] I can find min, max and second distinct values.
- [ ] I handle empty input and no-match cases.
- [ ] I can explain Java-to-C# syntax differences.
