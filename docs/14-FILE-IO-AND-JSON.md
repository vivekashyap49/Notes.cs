# 14 — File Handling, Streams and JSON

## 1. File handling namespaces

Use System.IO for files, directories and streams.

~~~csharp
using System;
using System.IO;
~~~

## 2. Read and write a complete text file

~~~csharp
string path = "notes.txt";

File.WriteAllText(path, "Learning C#");
string content = File.ReadAllText(path);

Console.WriteLine(content);
~~~

- WriteAllText creates or overwrites a file.
- AppendAllText adds content to the end.
- ReadAllText reads the complete file.
- ReadAllLines returns a string array.

## 3. Read and write lines

~~~csharp
string[] lines = { "C#", ".NET", "Collections" };
File.WriteAllLines("topics.txt", lines);

string[] loaded = File.ReadAllLines("topics.txt");

foreach (string line in loaded)
    Console.WriteLine(line);
~~~

## 4. StreamReader and StreamWriter

Use streams when you want to process a file progressively instead of loading all its content into memory.

~~~csharp
using (StreamWriter writer = new StreamWriter("log.txt"))
{
    writer.WriteLine("Application started");
}

using (StreamReader reader = new StreamReader("log.txt"))
{
    string? line;

    while ((line = reader.ReadLine()) != null)
    {
        Console.WriteLine(line);
    }
}
~~~

The using statement disposes the stream even if an exception occurs.

## 5. File and directory checks

~~~csharp
bool exists = File.Exists("notes.txt");

if (exists)
{
    Console.WriteLine(File.ReadAllText("notes.txt"));
}

Directory.CreateDirectory("Output");
~~~

Other useful methods:
- File.Delete(path)
- File.Copy(source, destination, overwrite)
- Directory.Exists(path)
- Directory.GetFiles(path)

## 6. Exception handling in file operations

File operations can fail because of missing files, permissions, invalid paths or unavailable storage.

~~~csharp
try
{
    string content = File.ReadAllText("input.txt");
    Console.WriteLine(content);
}
catch (FileNotFoundException)
{
    Console.WriteLine("Input file not found.");
}
catch (UnauthorizedAccessException)
{
    Console.WriteLine("Permission denied.");
}
catch (IOException ex)
{
    Console.WriteLine(ex.Message);
}
~~~

## 7. JSON serialization

JSON is a common format for exchanging structured data. .NET includes System.Text.Json.

~~~csharp
using System.Text.Json;

class Student
{
    public int Id { get; set; }
    public string Name { get; set; } = "";
}

Student student = new Student
{
    Id = 1,
    Name = "Asha"
};

string json = JsonSerializer.Serialize(student);
Console.WriteLine(json);

Student? copy = JsonSerializer.Deserialize<Student>(json);
Console.WriteLine(copy?.Name);
~~~

For custom formatting:

~~~csharp
var options = new JsonSerializerOptions
{
    WriteIndented = true
};

string prettyJson = JsonSerializer.Serialize(student, options);
~~~

## 8. Important safety notes

- Do not hard-code sensitive credentials in files or source code.
- Validate paths when they come from user input.
- Use using for IDisposable resources.
- Handle expected I/O exceptions.
- Avoid loading a very large file fully into memory when streaming is more suitable.

## 9. IPA relevance

**ADVANCED / EXTRA:** File I/O and JSON are useful for real .NET projects. Most basic object-based IPA tasks provide input through standard input, so focus on Console input/output before file handling.
