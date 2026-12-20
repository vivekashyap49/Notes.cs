# IPA Question Pattern Map: Concepts to Practise

This map links the question patterns discussed during preparation with the C# concepts and chapters needed to solve them. The examples are study patterns; actual assessment questions and wording can vary by batch.

## 1. Question-to-concept map

| Question pattern | Concepts required | C# tools to practise |
|---|---|---|
| Player: lowest runs for a player type; filter by match type | Model class, array traversal, condition, min, sorting | Player[], for/foreach, Math.Min, Array.Sort |
| Laptop: search by brand and sort | Class, string comparison, filtering, sorting | string.Equals, List<T>, OrderBy |
| Hotel: monthly bookings and second-highest bill | Class, month filter, sum/count, second distinct value | Where, Sum, Distinct, OrderByDescending |
| Course: average quiz by admin and sort by hands-on score | Constructor, properties, case-insensitive filter, average, sort | Course[], string.Equals, sum/count, Array.Sort |
| Employee: transport filter and second-highest rating | Object filtering, multiple conditions, distinct sort | Where, Distinct, OrderByDescending |
| Hotel: Wi-Fi and month filter | String comparison, multiple conditions | StringComparison.OrdinalIgnoreCase, && |
| Car: test-environment analysis | Model class, field matching, filtering and aggregation | arrays, loops, properties |
| SIM: circle filter and balance sort | String filter, numeric sorting | Where, OrderBy / OrderByDescending |
| Cricket Player: average calculation | Sum, count, division and return type | double, foreach, average |
| Student/Faculty: highest salary or GPA | Maximum, object property, tie handling | MaxBy or loop, sorting |
| Vegetable: second-lowest value and filtering | Distinct values, ascending sort, filter | Distinct, OrderBy, Skip |
| Character frequency | String traversal, Dictionary, loops | Dictionary<char,int>, TryGetValue |

**IMPORTANT — ASKED IN IPA:** The patterns above are the specific problem families discussed in your preparation. Master their building blocks rather than memorising only one solution.

## 2. The common model-class template

~~~csharp
class Product
{
    public int Id { get; set; }
    public string Name { get; set; }
    public string Category { get; set; }
    public double Price { get; set; }

    public Product(int id, string name, string category, double price)
    {
        Id = id;
        Name = name;
        Category = category;
        Price = price;
    }
}
~~~

For each new problem, replace the fields with the exact attributes in the question.

## 3. Pattern A — Filter and sort

Example: find players from a country whose runs exceed a threshold, then sort by name.

~~~csharp
static Player[] FindPlayers(Player[] players, string country, int minimumRuns)
{
    return players
        .Where(p =>
            string.Equals(p.Country, country, StringComparison.OrdinalIgnoreCase)
            && p.Runs > minimumRuns)
        .OrderBy(p => p.Name, StringComparer.OrdinalIgnoreCase)
        .ToArray();
}
~~~

Manual-loop version:

~~~csharp
static Player[] FindPlayersWithLoop(Player[] players, string country, int minimumRuns)
{
    List<Player> result = new List<Player>();

    foreach (Player player in players)
    {
        if (string.Equals(player.Country, country,
            StringComparison.OrdinalIgnoreCase)
            && player.Runs > minimumRuns)
        {
            result.Add(player);
        }
    }

    result.Sort((a, b) => string.Compare(
        a.Name, b.Name, StringComparison.OrdinalIgnoreCase));

    return result.ToArray();
}
~~~

Know both approaches. The loop version exposes the algorithm; the LINQ version is concise.

## 4. Pattern B — Average by category

~~~csharp
static double AveragePriceByCategory(Product[] products, string category)
{
    double sum = 0;
    int count = 0;

    foreach (Product product in products)
    {
        if (string.Equals(product.Category, category,
            StringComparison.OrdinalIgnoreCase))
        {
            sum += product.Price;
            count++;
        }
    }

    return count == 0 ? 0 : sum / count;
}
~~~

Check whether the required method returns int or double. Check how the problem defines “no matching records.”

## 5. Pattern C — Second distinct value

~~~csharp
static double? SecondLowestPrice(Product[] products)
{
    List<double> prices = products
        .Select(p => p.Price)
        .Distinct()
        .OrderBy(price => price)
        .ToList();

    return prices.Count >= 2 ? prices[1] : null;
}
~~~

If the question asks for the objects that have the second-lowest price, first find the value and then filter all objects with that value.

~~~csharp
double? second = SecondLowestPrice(products);

Product[] answer = second == null
    ? Array.Empty<Product>()
    : products.Where(p => p.Price == second.Value).ToArray();
~~~

## 6. Pattern D — Highest value with ties

~~~csharp
double highestGpa = students.Max(s => s.Gpa);

Student[] topStudents = students
    .Where(s => s.Gpa == highestGpa)
    .OrderBy(s => s.Name)
    .ToArray();
~~~

Do not return only one record if the question expects all records tied at the maximum.

## 7. Pattern E — Count by a field

~~~csharp
static int CountByMonth(Hotel[] hotels, string month)
{
    return hotels.Count(h => string.Equals(
        h.Month,
        month,
        StringComparison.OrdinalIgnoreCase));
}
~~~

Loop version:

~~~csharp
int count = 0;
foreach (Hotel hotel in hotels)
{
    if (string.Equals(hotel.Month, month,
        StringComparison.OrdinalIgnoreCase))
        count++;
}
~~~

## 8. Pattern F — Character frequency

~~~csharp
static Dictionary<char, int> Frequency(string text)
{
    Dictionary<char, int> map = new Dictionary<char, int>();

    foreach (char ch in text)
    {
        map.TryGetValue(ch, out int count);
        map[ch] = count + 1;
    }

    return map;
}
~~~

If the expected output needs the characters in original order, iterate the original string again rather than relying on dictionary enumeration.

## 9. Pattern G — Remove by ID

~~~csharp
static Car[] RemoveById(Car[] cars, int id)
{
    return cars.Where(car => car.Id != id).ToArray();
}
~~~

This removes every object with the matching ID. If the question says remove only the first match, use a loop with a bool flag.

## 10. IPA return-type checklist

Before coding, write down:

- Method name:
- Parameter count:
- Parameter order:
- Parameter types:
- Return type:
- Null/empty result rule:
- Sorting order:
- Case-sensitivity rule:
- Whether ties are included:
- Whether second value is distinct:

This small checklist prevents many avoidable errors.

## 11. Highest-priority study sequence

1. Class, object, constructor, fields and properties.
2. Arrays of objects.
3. for and foreach loops.
4. Methods, parameters and return types.
5. if conditions and string comparison.
6. List<T> and conversion to arrays.
7. Sorting and min/max.
8. Average, sum and count.
9. Dictionary and HashSet.
10. LINQ Where, Select, OrderBy, Distinct, GroupBy and aggregates.
11. Empty-result and duplicate-value edge cases.
