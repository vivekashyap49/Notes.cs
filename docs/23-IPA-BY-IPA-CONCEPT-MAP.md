# 23 — IPA-by-IPA C# Concept Map

This chapter maps the 54 available IPA folders in the companion repository to the programming concepts needed to understand their solutions. The method names below are taken from the C# solution files.

Companion repository: https://github.com/vivekashyap49/TCS-IPA-.cs

> **IMPORTANT:** IPA47 is not present in the source repository. The available folders are IPA01–IPA46 and IPA48–IPA55.

## 1. IPA concept map

| IPA | Main model | Processing method(s) | Concepts to revise |
|---:|---|---|---|
| 01 | Course | findAvgOfQuizByAdmin, sortCourseByHandsOn | Class, constructor, object array, filtering, average, sorting |
| 02 | Footwear | getCountByType, getSecondHighestPriceByBrand | Count, case-insensitive comparison, filtering, LINQ Where, OrderByDescending, ToArray, second-highest |
| 03 | Student | findCountofDayscholarStudents, findStudentWithSecondHighestScore | Boolean condition, count, filter eligible objects, second-highest, LINQ |
| 04 | College | findCollegeWithMaximumPincode, searchCollegeByAddress | Maximum, search, string comparison |
| 05 | Motel | totalNoOfRoomsBooked | Aggregation, total/sum, loop |
| 06 | RRT | getHighestPriorityTicket | Maximum by property, object return |
| 07 | Sim | transfer | Method call, object data update, conditions |
| 08 | Hotel | noOfRoomsBookedInGivenMonth, searchHotelByWifiOption | Filtering by month, search, boolean property, sorting/selection |
| 09 | Book | findBookWithMaximumPrice, searchBookByTitle | Maximum, search, string matching |
| 10 | Employee | findCountOfEmployeesUsingCompTransport, findEmployeeWithSecondHighestRating | Count, boolean filter, second-highest, object arrays |
| 11 | Player | findPointsForGivenSkill, getPlayerBasedOnLevel | Search/filter by skill and level, conditions |
| 12 | Medicine | getPriceByDisease | Filter by disease, compare strings, return matching price |
| 13 | AutonomousCar | findTestPassedByEnv, updateCarGrade | Filter by environment, update an object property |
| 14 | Movie | getMovieByGenre | Filter by genre, case-insensitive matching |
| 15 | Phone | findPriceForGivenBrand, getPhoneIdBasedOnOs | Search/filter by brand and operating system |
| 16 | NavalVessel | findAvgVoyagesByPct, findVesselByGrade | Average, filter by percentage, search by grade |
| 17 | Stu | findStudentByGradeAndMonth | Multiple conditions, date/month-related fields, search |
| 18 | Antenna | search, sortAntenna | Search, numeric threshold, filter, sort objects |
| 19 | Flower | findMinPriceByType | Filter by type, minimum value |
| 20 | Engine | findAvgEnginePriceByType, searchEngineByName | Average, filter by type, search by name |
| 21 | Fruits | findMaximumPriceByRating | Filter by rating, maximum value |
| 22 | Associate | associatesForGivenTechnology | Filter by technology, return matching records |
| 23 | Institution | FindNumClearancedByLoc, UpdateInstitutionGrade | Count by location, update property, conditions |
| 24 | Inventory | Replenish | Update stock/quantity, arithmetic, object mutation |
| 25 | Cinema | findAvgBudgetByDirector, getMovieByRatingBudget | Average by director, multiple-condition filtering |
| 26 | Player2 | findAverageOfRuns | Aggregation, average |
| 27 | Sim2 | matchAndSort | Match records, sort result |
| 28 | Team | findPlayer | Search and return an object |
| 29 | Account | calculateInterest | Formula, numeric types, arithmetic |
| 30 | Document | docWithOddPages | Filter by associate ID and odd page count |
| 31 | Music | findAvg, SortDur | Average, sorting by duration |
| 32 | TravelAgencies | findAgencyWithHighestPackagePrice, agencyDetailsForGivenIdAndType | Maximum, search by ID and type, case-insensitive comparison |
| 33 | Newspaper | findTotalPriceByPublicationYear, searchNewspaperByName | Sum by year, search by name |
| 34 | Player3 | findPlayerName | Filter by country and runs, then return sorted matching players |
| 35 | Car | RemoveAndRearrange | Remove by ID, build a new array, resize/copy, renumber remaining records |
| 36 | MobileDetails | getTotalPrice, getSecondMin | Sum, second minimum, comparison |
| 37 | Song | findSongDurationForArtist, getSongsInAscendingOrder | Filter by artist, sort ascending |
| 38 | HeadSets | findTotalPriceForGivenBrand, findAvailableHeadsetWithSecondMinPrice | Filter by brand/availability, sum, second minimum |
| 39 | Veg | findMinimumPriceByRating | Filter by rating, minimum price |
| 40 | Car | findMostExpensiveCar, getCarByMakeAndModel | Maximum price, search by two attributes |
| 41 | BankAccount | Withdraw, Deposit | Encapsulation, methods that update object state, validation |
| 42 | Person, Student, Faculty | findHighestGPAStudent, findHighestPaidFaculty | Inheritance, base constructor, arrays of derived objects, maximum |
| 43 | Student | calculateAverageGPA, getStudentsByCourse | Average, filter by course |
| 44 | Rectangle | calculateArea, calculatePerimeter | Formula, method return values |
| 45 | Employee | calculateYearlySalary, calculateTax | Formula, numeric calculation, methods |
| 46 | Player | searchPlayerForMatch | Search/filter by match |
| 48 | Score | ValidateScore, findValidScores | Validation, boolean result, filter valid values |
| 49 | Bill | findBillWithMaxBillAmountBasedOnStatus, getCountWithTypeOfConnection | Filter by status/type, maximum, count |
| 50 | BankAccount, Transaction | transferFunds | Multiple classes, properties, custom exception, try/catch, DateTime |
| 51 | Beach | findLeastRatingWithName | Minimum rating, return related name |
| 52 | Employee | findDept, findSecondHighestSalary | Search by department, second-highest salary |
| 53 | Course | findCourseStatus | Search, condition and status |
| 54 | Course | CountCourse | Count records matching a condition |
| 55 | Resort | findAvgPrice | Average price |

## 2. Concepts that appear repeatedly

### A. Classes and objects

Most IPA folders define a model class such as Course, Student, Employee, Hotel, Car, Player or Product.

You must understand:
- Class and object.
- Fields and properties.
- Constructors.
- this keyword.
- Getter and setter methods.
- Static processing methods.
- Returning an object or null.

**IMPORTANT — IPA CORE:** Build the model class before writing the processing logic.

### B. Arrays of objects

Many questions create a fixed-size array and fill it with objects.

~~~csharp
Employee[] employees = new Employee[3];

employees[0] = new Employee(101, "Amit", 50000);
employees[1] = new Employee(102, "Riya", 60000);
employees[2] = new Employee(103, "Karan", 45000);
~~~

Remember:
- Array length is fixed.
- Index starts at zero.
- Use Length for arrays.
- Check for an empty array before accessing index zero.

### C. Looping and conditions

The common pattern is:

~~~csharp
foreach (Employee employee in employees)
{
    if (employee.getSalary() > 50000)
    {
        // Process the matching employee.
    }
}
~~~

Know for, foreach, if, else, break, continue and early return.

### D. Search and filter

~~~csharp
static Employee? FindById(Employee[] employees, int id)
{
    foreach (Employee employee in employees)
    {
        if (employee.getId() == id)
            return employee;
    }

    return null;
}
~~~

A search usually returns one object or a sentinel value. A filter usually returns multiple objects.

### E. Count and aggregate

Count:

~~~csharp
int count = 0;

foreach (Employee employee in employees)
{
    if (employee.getDepartment() == "IT")
        count++;
}
~~~

Sum and average:

~~~csharp
double total = 0;
int count = 0;

foreach (Employee employee in employees)
{
    if (employee.getDepartment() == "IT")
    {
        total += employee.getSalary();
        count++;
    }
}

double average = count == 0 ? 0 : total / count;
~~~

### F. Minimum and maximum

~~~csharp
Employee highest = employees[0];

foreach (Employee employee in employees)
{
    if (employee.getSalary() > highest.getSalary())
        highest = employee;
}
~~~

This returns the object with the highest salary, not merely the salary number.

### G. Second-highest and second-lowest

Know the difference between:
- Second element after sorting.
- Second distinct value.
- Second-highest object.
- Second-highest value among records that satisfy a filter.

Do not assume these mean the same thing. Chapter 16 explains the algorithms and edge cases.

### H. Sorting

~~~csharp
Array.Sort(employees, (a, b) =>
    a.getSalary().CompareTo(b.getSalary()));
~~~

This sorts the array in place. If the original order must be preserved, copy or filter into a new array first.

### I. Case-insensitive comparison

~~~csharp
bool same = string.Equals(
    employee.getDepartment(),
    requestedDepartment,
    StringComparison.OrdinalIgnoreCase);
~~~

Use the exact comparison rule requested by the question.

## 3. Important C# features visible in the IPA code

| Feature | What to understand | Example location |
|---|---|---|
| Main method | Entry point and orchestration | All console-style IPA programs |
| Static methods | Process supplied arrays without creating a processor object | Most IPA solution classes |
| Constructors | Create model objects with input values | Model classes throughout |
| Getter/setter methods | Read and update private fields | Most model classes |
| Properties | C# property accessors | IPA50 BankAccount and Transaction |
| Array of objects | Store records | Most object-based IPA questions |
| for / foreach | Traverse records | Many IPA solutions |
| StringComparison.OrdinalIgnoreCase | Case-insensitive search | IPA02, IPA04, IPA12, IPA15, IPA18, IPA20 and others |
| LINQ Where / OrderByDescending / ToArray | Filter and sort | IPA02 and IPA03 |
| Array.Sort | Sort matching objects | Examples include IPA18 and other sorting tasks |
| Inheritance and base(...) | Reuse Person data in derived classes | IPA42 |
| Exception and throw | Represent failed transfer | IPA50 |
| DateTime | Create a transaction timestamp | IPA50 |
| Numeric formatting and invariant culture | Stable decimal output | Several numeric-output solutions |

Some converted source files also contain helper code such as Scanner and JavaCompat to preserve Java-style input/formatting behaviour. These are compatibility helpers, not the main algorithm. Learn normal C# Console input, parsing and formatting as well.

## 4. The 71 standalone practice programs

The companion repository also contains 71 standalone practice programs under Practice/. Their names and problem patterns cover these areas:

| Area | Examples of practice patterns |
|---|---|
| Number logic | Armstrong, Fibonacci, prime count, perfect number, perfect square, palindrome, sum of digits |
| String logic | Reverse string, vowel/consonant count, word count, character frequency, first non-repeated character, duplicate removal |
| Arrays and sets | Merge, intersection, missing value, majority element, repeated number, sorting |
| Matrix | Prime values on diagonals and maximum prime diagonal |
| Object-oriented modelling | Book sorting, Player, Employee, Company and other object-based examples |
| Searching and counting | Largest/smallest, occurrence counts, unique characters and frequency |

Open the Practice/ folder in the companion repository for the actual C# examples.

## 5. Highest-priority revision order

For an OOP-and-Collections-focused assessment, use this order:

1. Class, object, constructor, fields, properties and getters/setters.
2. Arrays of objects and loops.
3. Methods, static, parameters and return types.
4. Conditions and string comparison.
5. Count, sum, average, minimum and maximum.
6. Sorting and second-highest/second-lowest.
7. List, Dictionary, HashSet, Stack and Queue.
8. LINQ: Where, OrderBy, Select, Sum, Average and ToArray.
9. Inheritance and base constructor.
10. Exceptions and DateTime.

## 6. How to use this map

When you open an IPA solution:
1. Read the method signature first.
2. Identify the model class and its fields.
3. Find the loop or LINQ query.
4. Identify the condition.
5. Identify the return type.
6. Trace what happens when no record matches.
7. Recreate the same logic without looking at the code.

The goal is to recognise the pattern and solve a new question, not memorise an existing answer.
