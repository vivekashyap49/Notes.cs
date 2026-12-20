# 10 — Dictionary, HashSet, Stack, Queue and Other Collections

## 1. Dictionary<TKey, TValue>

A Dictionary stores key/value pairs. Each key must be unique. It is useful when you need to find a value by its key.

~~~csharp
using System.Collections.Generic;

Dictionary<string, int> marks = new Dictionary<string, int>();

marks["Asha"] = 90;
marks["Ravi"] = 85;
marks.Add("Neha", 95);

Console.WriteLine(marks["Asha"]); // 90
Console.WriteLine(marks.ContainsKey("Ravi")); // true
Console.WriteLine(marks.ContainsValue(95)); // true
~~~

### Safe lookup with TryGetValue

~~~csharp
if (marks.TryGetValue("Asha", out int score))
{
    Console.WriteLine(score);
}
else
{
    Console.WriteLine("Student not found");
}
~~~

Using marks["Unknown"] when the key does not exist throws a KeyNotFoundException.

### Update or insert

~~~csharp
marks["Asha"] = 92; // updates existing key
marks["Karan"] = 80; // inserts new key
~~~

### Iterate a Dictionary

~~~csharp
foreach (KeyValuePair<string, int> item in marks)
{
    Console.WriteLine($"{item.Key} -> {item.Value}");
}
~~~

Dictionary enumeration order should not be used as a substitute for an explicitly required sort. Sort keys or values when order matters.

## 2. Character frequency using Dictionary

**IMPORTANT — IPA PRACTICE:** Use this pattern for character counts, word counts, repeated elements and frequency-based problems.

~~~csharp
string text = "programming";
Dictionary<char, int> frequency = new Dictionary<char, int>();

foreach (char ch in text)
{
    if (frequency.ContainsKey(ch))
        frequency[ch]++;
    else
        frequency[ch] = 1;
}
~~~

A shorter safe update:

~~~csharp
foreach (char ch in text)
{
    frequency.TryGetValue(ch, out int oldCount);
    frequency[ch] = oldCount + 1;
}
~~~

## 3. HashSet<T>

A HashSet stores unique values. Adding a duplicate does not create another element.

~~~csharp
HashSet<int> ids = new HashSet<int>();

ids.Add(10);
ids.Add(20);
ids.Add(10);

Console.WriteLine(ids.Count); // 2
Console.WriteLine(ids.Contains(20)); // true
~~~

Useful operations:

~~~csharp
HashSet<int> first = new HashSet<int> { 1, 2, 3 };
HashSet<int> second = new HashSet<int> { 3, 4, 5 };

HashSet<int> union = new HashSet<int>(first);
union.UnionWith(second); // {1,2,3,4,5}

HashSet<int> intersection = new HashSet<int>(first);
intersection.IntersectWith(second); // {3}

HashSet<int> difference = new HashSet<int>(first);
difference.ExceptWith(second); // {1,2}
~~~

HashSet is useful for duplicate detection and distinct values. It does not provide an index-based ordering contract.

### Second distinct highest value with HashSet

~~~csharp
int[] salaries = { 50000, 70000, 70000, 60000 };

List<int> distinctDescending = salaries
    .Distinct()
    .OrderByDescending(value => value)
    .ToList();

int? secondHighest = distinctDescending.Count >= 2
    ? distinctDescending[1]
    : null;
~~~

This correctly treats duplicate top salaries as one distinct value.

## 4. Stack<T> — Last In, First Out (LIFO)

The last item added is the first item removed.

~~~csharp
Stack<string> history = new Stack<string>();

history.Push("Home");
history.Push("Profile");
history.Push("Settings");

Console.WriteLine(history.Peek()); // Settings
Console.WriteLine(history.Pop());  // removes Settings
Console.WriteLine(history.Count);  // 2
~~~

Methods:
- Push(item): add on top.
- Pop(): remove and return top.
- Peek(): view top without removing.
- TryPop/TryPeek: safe alternatives.

Uses: undo operations, browser history, expression parsing, depth-first search.

## 5. Queue<T> — First In, First Out (FIFO)

The first item added is the first item removed.

~~~csharp
Queue<string> queue = new Queue<string>();

queue.Enqueue("First");
queue.Enqueue("Second");
queue.Enqueue("Third");

Console.WriteLine(queue.Peek());     // First
Console.WriteLine(queue.Dequeue()); // removes First
~~~

Methods:
- Enqueue(item): add at end.
- Dequeue(): remove from front.
- Peek(): inspect front.
- TryDequeue/TryPeek: safe alternatives.

Uses: task scheduling, request processing and breadth-first search.

## 6. LinkedList<T>

A doubly linked list stores nodes connected to previous and next nodes.

~~~csharp
LinkedList<string> tasks = new LinkedList<string>();

tasks.AddLast("Build");
tasks.AddLast("Test");
tasks.AddFirst("Plan");

tasks.Remove("Test");
~~~

It is useful for frequent insertions/removals when you already have a node reference. Finding a value still requires traversal.

## 7. Sorted collections

- SortedSet<T>: unique values kept in sorted order.
- SortedDictionary<TKey,TValue>: key/value pairs sorted by key.
- SortedList<TKey,TValue>: sorted key/value collection with indexed access by position.

~~~csharp
SortedSet<int> sorted = new SortedSet<int> { 5, 1, 3, 3, 2 };

foreach (int value in sorted)
    Console.WriteLine(value); // 1, 2, 3, 5
~~~

## 8. Collection comparison

| Collection | Duplicate values | Access style | Typical use |
|---|---|---|---|
| Array | Yes | Index | Fixed-size sequence |
| List<T> | Yes | Index | Dynamic sequence |
| Dictionary<K,V> | Keys unique | Key | Lookup by key |
| HashSet<T> | No duplicates | Membership | Uniqueness |
| Stack<T> | Yes | Top | LIFO |
| Queue<T> | Yes | Front | FIFO |
| LinkedList<T> | Yes | Nodes | Linked sequence |
| SortedSet<T> | No duplicates | Sorted traversal | Unique sorted values |

## 9. Average-time complexity guide

These are typical average-case expectations for hash-based collections, not guarantees for every input or runtime condition.

| Operation | List<T> | Dictionary | HashSet |
|---|---:|---:|---:|
| Index access | O(1) | — | — |
| Search by value/key | O(n) | O(1) average | O(1) average |
| Add | O(1) amortised at end | O(1) average | O(1) average |
| Remove by value/key | O(n) | O(1) average | O(1) average |

## 10. Which collection should I use?

Ask these questions:
1. Do I need index access? Use an array or List<T>.
2. Do I need to find a value by a unique key? Use Dictionary<TKey,TValue>.
3. Do I only need to know whether a value exists and prevent duplicates? Use HashSet<T>.
4. Do I need newest-first processing? Use Stack<T>.
5. Do I need oldest-first processing? Use Queue<T>.
6. Do I need sorted unique values? Use SortedSet<T>.

**IMPORTANT — IPA CORE:** Learn List<T>, Dictionary<TKey,TValue> and HashSet<T> well. Understand why the question needs a collection instead of selecting one randomly.


## 11. Legacy and concurrent collections

### Non-generic collections

The older System.Collections namespace includes:

- ArrayList: resizable collection of object values.
- Hashtable: key/value collection using object keys and values.
- Queue and Stack: non-generic FIFO and LIFO collections.

They can store mixed types, but that reduces compile-time type safety and can require casting and boxing/unboxing.

~~~csharp
using System.Collections;

ArrayList legacyItems = new ArrayList();
legacyItems.Add(10);
legacyItems.Add("Hello");

int number = (int)legacyItems[0];
~~~

For modern C# code, prefer generic alternatives:

| Legacy type | Preferred generic type |
|---|---|
| ArrayList | List<T> |
| Hashtable | Dictionary<TKey,TValue> |
| Queue | Queue<T> |
| Stack | Stack<T> |

### Concurrent collections

The System.Collections.Concurrent namespace provides thread-safe collections for multi-threaded applications.

Examples:
- ConcurrentDictionary<TKey,TValue>
- ConcurrentQueue<T>
- ConcurrentStack<T>
- BlockingCollection<T>

~~~csharp
using System.Collections.Concurrent;

ConcurrentDictionary<string, int> scores =
    new ConcurrentDictionary<string, int>();

scores.TryAdd("Asha", 90);
scores.AddOrUpdate("Asha", 1, (key, oldValue) => oldValue + 5);
~~~

Use concurrent collections when multiple threads need to access and update shared collection state. They are usually unnecessary for a simple single-threaded IPA console solution.
