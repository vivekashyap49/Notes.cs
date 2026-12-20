# C# Notes — Start Here & Learning Roadmap

> A beginner-to-advanced C# reference with extra focus on TCS .NET ILP, OOP, Collections and IPA-style coding assessments.

## How to use this repository

Do not try to memorise every page in one sitting. Learn one concept, type the code yourself, change the inputs, predict the output, and then run it.

### Recommended order

| Stage | Read | What you should be able to do |
|---|---|---|
| 0. Setup | 01 | Create, build and run a .NET console project |
| 1. Fundamentals | 02–05 | Use variables, operators, conditions, loops, methods, arrays and strings |
| 2. OOP | 06–08 | Model a problem with classes, constructors, properties, inheritance and interfaces |
| 3. Collections | 09–10 | Choose between arrays, List, Dictionary, HashSet, Stack and Queue |
| 4. Data processing | 11 | Filter, sort, group and calculate using loops and LINQ |
| 5. Reliability | 12–14 | Handle errors, use delegates/events and work with files |
| 6. Advanced | 15 | Understand generics, nullable types, async/await and runtime concepts |
| 7. Assessment | 16, 18–20, 23 | Solve reusable IPA patterns, practise question types, review solutions and map every available IPA folder |
| 8. Language bridge | 17, 24 | Quickly compare Java syntax with C# and learn detailed Java-to-C# translation rules |
| 9. Design and deeper theory | 21–22 | Revise OOP relationships, SOLID, equality, sorting and comparers |

## Priority labels used in these notes

- **IMPORTANT — ASKED IN IPA:** A concept directly used by the IPA-style question patterns discussed for this preparation or visible in the existing TCS IPA solution set.
- **IMPORTANT — IPA CORE:** A building block repeatedly required to solve those questions, even when the question does not name the concept.
- **ADVANCED / EXTRA:** Useful for professional .NET development and interviews, but not the first priority for a basic OOP-and-Collections assessment.

The labels indicate preparation relevance. They are not a claim that every TCS assessment asks every listed topic.

## What your IPA problems are really testing

Most object-based IPA questions follow this shape:

1. Read input and create an array or collection of objects.
2. Define a model class such as Course, Player, Employee, Hotel, Laptop or Resort.
3. Store fields such as id, name, category, salary, rating or runs.
4. Write a static method with the exact required parameter and return types.
5. Filter records using one or more conditions.
6. Calculate a minimum, maximum, average, count or second distinct value.
7. Sort the matching records or values.
8. Return the required array/list/value, or null when no result exists.
9. Print the exact output format from the question.

**IMPORTANT — IPA CORE:** Classes, objects, constructors, fields/properties, arrays, loops, methods, conditions, string comparison, sorting, aggregation and return types.

**IMPORTANT — ASKED IN IPA:** Examples represented in the companion IPA and practice repositories include course average/filter/sort, player filtering, employee salary ranking and age count, removing a car by ID, resort average price, character frequency/run-length counting, and sorting/filtering records. Chapter 23 lists the exact method names for the available IPA folders.

## How to use the later reference chapters

- Chapter 16 teaches reusable IPA algorithms such as filter, count, min/max, average, sorting, second distinct value and remove-by-ID.
- Chapter 17 is a quick Java-to-C# conversion sheet.
- Chapter 18 maps broader IPA question patterns to the required concepts.
- Chapter 19 is for quick revision, interview questions and MCQs.
- Chapter 20 contains practice problems with solutions.
- Chapters 21 and 22 cover deeper OOP design, equality and custom sorting.
- Chapter 23 maps the method names and concepts in all 54 available IPA folders in the companion repository.
- Chapter 24 explains Java-to-C# conversion in detail.

## One important correction before you study Collections

Do not assume that every IPA question requires LINQ, Dictionary or List. Several solutions in your existing TCS IPA repository use fixed-size arrays and ordinary loops. Learn arrays and loops first; then learn List, Dictionary, HashSet and LINQ as cleaner alternatives.

| Situation | Good starting choice |
|---|---|
| Number of records is fixed by the question | Array |
| Number of records grows or shrinks | List<T> |
| Fast lookup by unique key | Dictionary<TKey,TValue> |
| Store unique values only | HashSet<T> |
| Last-in, first-out | Stack<T> |
| First-in, first-out | Queue<T> |
| Filter/sort/group/aggregate a sequence declaratively | LINQ |

## A repeatable IPA solving checklist

- [ ] Read the complete question; underline input fields and output requirements.
- [ ] Write the model class before writing the processing method.
- [ ] Match every constructor parameter to the correct field.
- [ ] Copy the exact method name, parameter types and return type.
- [ ] Decide whether comparisons are case-sensitive.
- [ ] Decide whether “second highest/lowest” means second distinct value.
- [ ] Check empty result, one record, duplicate values and boundary values.
- [ ] Avoid changing the input array unless the question allows it.
- [ ] Print only what the required output format asks for.
- [ ] Compile and test with a normal case and at least two edge cases.

For the complete map of the **54 available IPA folders**, including each model class, processing method and concept, read [IPA-by-IPA Concept Map](23-IPA-BY-IPA-CONCEPT-MAP.md). For detailed Java-to-C# conversions, read [the translation guide](24-JAVA-TO-CSHARP-TRANSLATION-GUIDE.md).

## How to practise

For every example:
1. Read the explanation.
2. Hide the solution and write it yourself.
3. Change the sample values.
4. Test no-match and duplicate-value cases.
5. Explain why the return type is correct.

## 31-day study sequence

Use this as a parallel self-study plan alongside your training. The goal is not to finish every advanced topic at the same depth; protect enough time for OOP, collections and problem solving.

| Day | Study focus | Practice target |
|---:|---|---|
| 1 | C# vs .NET, CLR, SDK, project structure | Create and run a console project |
| 2 | Variables, data types, casting and operators | Calculator and unit conversion |
| 3 | Input/output, Parse and TryParse | Read mixed input and validate values |
| 4 | if/else, switch and logical operators | Grade and eligibility programs |
| 5 | for, while, do-while and foreach | Number patterns, factorial and digit sum |
| 6 | Methods, return types, overloading, ref/out | Calculator using separate methods |
| 7 | Arrays and array traversal | Sum, average, minimum and maximum |
| 8 | Strings, char methods and StringBuilder | Reverse, palindrome and frequency |
| 9 | Classes, objects and constructors | Student and Product model classes |
| 10 | Fields, properties, access modifiers and encapsulation | BankAccount with validation |
| 11 | Static members, null and object arrays | Search an employee by ID |
| 12 | Inheritance and base constructor | Person → Student and Faculty |
| 13 | Polymorphism, overloading and overriding | Vehicle hierarchy |
| 14 | Abstract classes, interfaces, structs and enums | Shape and payment examples |
| 15 | OOP revision and IPA42 | Explain and recreate the inheritance pattern |
| 16 | Arrays of objects and filtering | Filter records by one/two conditions |
| 17 | List<T> and generic collections | Add, update, search and remove objects |
| 18 | Dictionary<TKey,TValue> and HashSet<T> | Frequency count and duplicate removal |
| 19 | Stack, Queue, LinkedList and sorted collections | Ticket queue and undo-stack examples |
| 20 | LINQ: Where, Select, OrderBy | Filter and sort model objects |
| 21 | LINQ: Distinct, GroupBy and aggregates | Count, sum, average and second distinct |
| 22 | Searching, min/max and second-highest patterns | Solve 3 timed IPA-style methods |
| 23 | Exceptions and custom exceptions | Bank transfer and insufficient balance |
| 24 | Parsing, formatting and CultureInfo | Match exact numeric output |
| 25 | DateTime, files and JSON | Timestamp and simple file operations |
| 26 | Delegates, lambda expressions and events | Func, Action and event example |
| 27 | Advanced C#: nullable, tuples, pattern matching, generics | Read and modify advanced examples |
| 28 | IPA01–IPA18 | Solve without copying the repository code |
| 29 | IPA19–IPA40 | Focus on filters, averages, sorting and min/max |
| 30 | IPA41–IPA55 and standalone Practice programs | Focus on OOP, exceptions and edge cases |
| 31 | Full revision and mock assessment | One timed mock; review every mistake |

**Priority if time becomes limited:** finish fundamentals, OOP, arrays, strings, List/Dictionary/HashSet, LINQ filtering/sorting and the IPA patterns first. Delegates, events, reflection and advanced runtime topics can be revised after the core assessment syllabus.

## Official references

- [Microsoft C# guide](https://learn.microsoft.com/dotnet/csharp/)
- [C# programming concepts](https://learn.microsoft.com/dotnet/csharp/programming-guide/)
- [.NET documentation](https://learn.microsoft.com/dotnet/)
- [C# collections](https://learn.microsoft.com/dotnet/csharp/programming-guide/concepts/collections)
- [LINQ in C#](https://learn.microsoft.com/dotnet/csharp/fundamentals/statements/linq)

## Version target

Examples are written to be practical with **.NET 8 / C# 12** unless a section explicitly says otherwise. This is a sensible compatibility target for learning and IPA-style console programs. Newer C# features are identified separately; do not use a new feature in an assessment unless the compiler version supports it.
