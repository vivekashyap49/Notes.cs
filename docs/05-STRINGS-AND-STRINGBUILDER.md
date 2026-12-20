# 05 — Strings, Characters and StringBuilder

## 1. What is a string?

A string is a sequence of characters represented by System.String. Strings are reference types and are **immutable**: once a string object is created, its contents cannot be changed. Operations that appear to modify a string create another string.

~~~csharp
string name = "Vivek";
string upper = name.ToUpper();

Console.WriteLine(name);  // Vivek
Console.WriteLine(upper); // VIVEK
~~~

## 2. Declaring strings and characters

~~~csharp
string city = "Bengaluru";
char grade = 'A';

Console.WriteLine(city.Length);
Console.WriteLine(city[0]); // B
Console.WriteLine(grade);
~~~

A char is one UTF-16 code unit. Some Unicode symbols require more than one char; for ordinary IPA character questions, char is usually sufficient.

## 3. Common string properties and methods

~~~csharp
string text = "  Hello CSharp  ";

Console.WriteLine(text.Length);
Console.WriteLine(text.Trim());
Console.WriteLine(text.ToUpper());
Console.WriteLine(text.ToLower());
Console.WriteLine(text.Contains("CSharp"));
Console.WriteLine(text.StartsWith("  He"));
Console.WriteLine(text.EndsWith("  "));
Console.WriteLine(text.IndexOf("C"));
Console.WriteLine(text.Substring(2, 5));
Console.WriteLine(text.Replace("CSharp", "C#"));
~~~

Remember:
- Length is a property, not a method.
- Substring(startIndex, length) uses a starting index and a length.
- IndexOf returns -1 when the text is not found.
- Trim removes whitespace at the beginning and end.

## 4. Comparing strings correctly

~~~csharp
string first = "Bengaluru";
string second = "bengaluru";

Console.WriteLine(first == second); // false

bool same = string.Equals(
    first,
    second,
    StringComparison.OrdinalIgnoreCase);

Console.WriteLine(same); // true
~~~

For identifiers, categories and exact machine-readable text, Ordinal or OrdinalIgnoreCase is generally preferable to culture-sensitive comparison.

**IMPORTANT — ASKED IN IPA:** Several object-filtering patterns compare country, admin, category, type or brand without considering letter case. Use string.Equals(a, b, StringComparison.OrdinalIgnoreCase) when the question says comparison is case-insensitive.

## 5. String interpolation and formatting

~~~csharp
string student = "Ravi";
int marks = 90;

Console.WriteLine($"Student: {student}, Marks: {marks}");
Console.WriteLine($"Percentage: {87.456:F2}"); // 87.46
~~~

Useful format specifiers:
- F2: fixed-point with 2 decimal places.
- N2: number with grouping separators and 2 decimal places.
- P2: percentage with 2 decimal places.
- D4: integer padded to at least 4 digits.

Formatting depends on culture. For deterministic assessment output, use the exact formatting requested by the question.

## 6. Split and Join

~~~csharp
string csv = "red,green,blue";
string[] colors = csv.Split(',');

foreach (string color in colors)
    Console.WriteLine(color);

string result = string.Join(" | ", colors);
Console.WriteLine(result);
~~~

## 7. Convert between string and number

~~~csharp
string numberText = "250";
int number = int.Parse(numberText);

string output = number.ToString();
~~~

Prefer TryParse when the input may be invalid.

## 8. StringBuilder

Because strings are immutable, repeated concatenation in a large loop can create many temporary strings. StringBuilder is mutable and is useful for repeated modifications.

~~~csharp
using System.Text;

StringBuilder builder = new StringBuilder();

builder.Append("Hello");
builder.Append(' ');
builder.Append("World");
builder.AppendLine("!");

string finalText = builder.ToString();
Console.WriteLine(finalText);
~~~

Useful methods: Append, AppendLine, Insert, Remove, Replace, Clear and ToString.

Use ordinary string concatenation or interpolation for small, simple expressions. Use StringBuilder when repeatedly building a large string.

## 9. Character classification

~~~csharp
char ch = 'A';

Console.WriteLine(char.IsLetter(ch));
Console.WriteLine(char.IsDigit(ch));
Console.WriteLine(char.IsUpper(ch));
Console.WriteLine(char.IsLower(ch));
Console.WriteLine(char.IsWhiteSpace(ch));
Console.WriteLine(char.ToLower(ch));
Console.WriteLine(char.ToUpper(ch));
~~~

## 10. Character frequency using Dictionary

**IMPORTANT — IPA PRACTICE:** Character frequency is a common string-and-collection pattern.

~~~csharp
using System;
using System.Collections.Generic;

string text = "banana";
Dictionary<char, int> frequency = new Dictionary<char, int>();

foreach (char ch in text)
{
    if (frequency.ContainsKey(ch))
        frequency[ch]++;
    else
        frequency[ch] = 1;
}

foreach (KeyValuePair<char, int> item in frequency)
{
    Console.WriteLine($"{item.Key} : {item.Value}");
}
~~~

Alternative with TryGetValue:

~~~csharp
foreach (char ch in text)
{
    frequency.TryGetValue(ch, out int count);
    frequency[ch] = count + 1;
}
~~~

If the question says case-insensitive frequency, normalise the character first, for example char.ToLowerInvariant(ch).

## 11. Character frequency using an array

For basic ASCII letters only, a fixed frequency array can be simpler:

~~~csharp
string text = "banana";
int[] frequency = new int[26];

foreach (char ch in text)
{
    if (ch >= 'a' && ch <= 'z')
        frequency[ch - 'a']++;
}

for (int i = 0; i < 26; i++)
{
    if (frequency[i] > 0)
        Console.WriteLine($"{(char)('a' + i)} : {frequency[i]}");
}
~~~

Do not use this exact 26-slot technique for arbitrary Unicode text or mixed uppercase/lowercase without normalising and validating characters.

## 12. Reverse a string

~~~csharp
string text = "hello";
char[] chars = text.ToCharArray();
Array.Reverse(chars);

string reversed = new string(chars);
Console.WriteLine(reversed); // olleh
~~~

## 13. Palindrome check

~~~csharp
static bool IsPalindrome(string text)
{
    int left = 0;
    int right = text.Length - 1;

    while (left < right)
    {
        if (text[left] != text[right])
            return false;

        left++;
        right--;
    }

    return true;
}
~~~

If the question ignores spaces, punctuation or case, normalise the text before checking.

## 14. First non-repeating character

~~~csharp
static char? FirstNonRepeating(string text)
{
    Dictionary<char, int> counts = new Dictionary<char, int>();

    foreach (char ch in text)
    {
        counts.TryGetValue(ch, out int count);
        counts[ch] = count + 1;
    }

    foreach (char ch in text)
    {
        if (counts[ch] == 1)
            return ch;
    }

    return null;
}
~~~

The second loop preserves the original character order. A dictionary alone should not be used as a substitute for understanding the required order.

## 15. Run-length encoding

Example: "aaabbc" becomes "a3b2c1".

~~~csharp
static string CompressRuns(string text)
{
    if (string.IsNullOrEmpty(text))
        return "";

    StringBuilder result = new StringBuilder();
    int count = 1;

    for (int i = 1; i <= text.Length; i++)
    {
        if (i < text.Length && text[i] == text[i - 1])
        {
            count++;
        }
        else
        {
            result.Append(text[i - 1]);
            result.Append(count);
            count = 1;
        }
    }

    return result.ToString();
}
~~~

**IMPORTANT — IPA PRACTICE:** Your existing practice set includes character-repeat/run-length style logic. Understand why the loop runs through i <= text.Length: the final iteration flushes the last group.

## 16. Common mistakes

- Believing ToUpper() changes the original string.
- Using == for case-insensitive comparison.
- Forgetting that IndexOf returns -1 when absent.
- Confusing Substring(start, length) with an end index.
- Accessing text[0] when the string is empty.
- Using a 26-element frequency array for arbitrary characters.
- Forgetting to append the last run in a run-length encoding loop.
