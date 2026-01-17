Perfect 👍
Below are **COMPLETE, EXAM + INTERVIEW READY NOTES** on
**7️⃣ EXTENSION METHODS** and **8️⃣ FILE HANDLING in C#** —
**NO topic left**, **clear WHY + HOW**, **code included**, and **exam traps highlighted**.

---

# 📘 7️⃣ EXTENSION METHODS — COMPLETE NOTES

*(Very Important | Exam + Interview Oriented | With Code)*

---

## 1️⃣ WHAT IS AN EXTENSION METHOD?

### Definition

> **An extension method allows adding new methods to an existing class without modifying its source code or using inheritance.**

📌 **EXAM LINE (MUST MEMORIZE)**

> Extension methods add methods to existing classes **without modifying them**.

---

## 2️⃣ WHY EXTENSION METHODS ARE NEEDED?

### Problem (WITHOUT extension method)

* You want to add functionality to:

  * `string`
  * `int`
  * `List<T>`
* But:

  * Source code not accessible
  * Inheritance not possible (e.g., `string` is sealed)

### Solution

👉 **Extension methods**

📌 Interview line

> Extension methods provide flexibility and clean syntax without changing existing classes.

---

## 3️⃣ BASIC RULES OF EXTENSION METHODS (EXAM GOLD)

An extension method:

1. Must be in a **static class**
2. Must be a **static method**
3. First parameter must use **this keyword**
4. Namespace must be imported

---

## 4️⃣ SYNTAX (VERY IMPORTANT)

```csharp
public static class MyExtensions
{
    public static void MyMethod(this string s)
    {
        Console.WriteLine(s.ToUpper());
    }
}
```

### Usage

```csharp
string name = "hello";
name.MyMethod();   // HELLO
```

🧠 Meaning:

* `this string s` → method extends `string`
* `name.MyMethod()` looks like string’s own method

---

## 5️⃣ ROLE OF `this` KEYWORD (VERY IMPORTANT)

### Meaning

> `this` tells **which class is being extended**.

```csharp
this string s
```

👉 Means:

* Extend **string class**

📌 **EXAM LINE**

> `this` keyword specifies the type the extension method extends.

---

## 6️⃣ REAL EXAMPLE (INTERVIEW LIKED)

```csharp
public static class StringExtensions
{
    public static int WordCount(this string s)
    {
        return s.Split(' ').Length;
    }
}
```

```csharp
string msg = "Hello World from C#";
int count = msg.WordCount();   // 4
```

---

## 7️⃣ IMPORTANT POINTS (EXAM TRAPS)

❌ Cannot override existing methods
❌ Extension methods are **static internally**
❌ Called like instance methods (syntax sugar)

📌 Interview line

> Extension methods are resolved at **compile time**.

---

## 8️⃣ EXTENSION METHOD vs INHERITANCE

| Extension Method        | Inheritance       |
| ----------------------- | ----------------- |
| No modification         | Requires subclass |
| Works on sealed classes | Not possible      |
| Static methods          | Instance methods  |

---

## 🧠 QUICK REVISION (LOCK THIS 🔒)

> Extension methods add new methods to existing classes using `this` keyword without modifying the class.

---

---

# 📘 8️⃣ FILE HANDLING IN C# — COMPLETE NOTES

*(Exam + Interview Oriented | With Code | No Gaps)*

---

## 1️⃣ WHAT IS FILE HANDLING?

### Definition

> **File handling is used to read and write data to files stored on disk.**

Namespace:

```csharp
using System.IO;
```

---

## 2️⃣ FILE HANDLING CLASSES (MUST KNOW)

| Class        | Purpose                        |
| ------------ | ------------------------------ |
| File         | Static file operations         |
| FileInfo     | Instance-based file operations |
| StreamReader | Read text file                 |
| StreamWriter | Write text file                |

---

## 3️⃣ `File` CLASS

### Features

* Static methods
* No object creation
* Simple operations

### Example (Write File)

```csharp
File.WriteAllText("test.txt", "Hello File");
```

### Example (Read File)

```csharp
string data = File.ReadAllText("test.txt");
Console.WriteLine(data);
```

📌 Exam line

> `File` class provides static methods for file operations.

---

## 4️⃣ `FileInfo` CLASS

### Features

* Object-based
* More control
* Better for repeated operations

### Example

```csharp
FileInfo fi = new FileInfo("test.txt");
fi.WriteAllText("Hello using FileInfo");
```

---

## 5️⃣ FILE vs FILEINFO (VERY IMPORTANT)

| Feature         | File              | FileInfo            |
| --------------- | ----------------- | ------------------- |
| Type            | Static            | Instance            |
| Object creation | ❌                 | ✅                   |
| Performance     | Lower (repeated)  | Better              |
| Use case        | Simple operations | Repeated operations |

📌 **EXAM LINE**

> Use `FileInfo` when performing multiple operations on the same file.

---

## 6️⃣ `StreamWriter` (WRITE FILE)

### Example

```csharp
using (StreamWriter sw = new StreamWriter("data.txt"))
{
    sw.WriteLine("Hello");
    sw.WriteLine("C# File Handling");
}
```

📌 Automatically closes file

---

## 7️⃣ `StreamReader` (READ FILE)

### Example

```csharp
using (StreamReader sr = new StreamReader("data.txt"))
{
    string line;
    while ((line = sr.ReadLine()) != null)
    {
        Console.WriteLine(line);
    }
}
```

---

## 8️⃣ PROPER RESOURCE CLOSING (EXAM FAVORITE ⭐⭐⭐)

### Problem

* File remains locked
* Memory leak

### Solution

👉 Use `using` statement

```csharp
using (StreamReader sr = new StreamReader("data.txt"))
{
    // read file
}
```

📌 Internally calls `Dispose()` automatically.

---

## 9️⃣ EXCEPTION HANDLING WITH FILES (IMPORTANT)

```csharp
try
{
    string text = File.ReadAllText("abc.txt");
}
catch (FileNotFoundException ex)
{
    Console.WriteLine("File not found");
}
```

---

## 🔟 COMMON FILE METHODS (MEMORIZE)

| Method        | Purpose           |
| ------------- | ----------------- |
| ReadAllText   | Read entire file  |
| WriteAllText  | Write entire file |
| AppendAllText | Append text       |
| Exists        | Check file exists |
| Delete        | Delete file       |

---

## 1️⃣1️⃣ FILE HANDLING — EXAM QUICK QUESTIONS

### Q1

Difference between File and FileInfo?
✅ Static vs Instance

### Q2

Best way to close file?
✅ `using` statement

### Q3

Which class reads text file line by line?
✅ StreamReader

---

## 🧠 FINAL ONE-LINE REVISION (VERY IMPORTANT)

> **Extension methods extend existing classes without modification,
> and proper file handling requires correct resource management using `using`.**

---

## ✅ YOU NOW HAVE COMPLETE NOTES FOR:

✔ Extension Methods
✔ File Handling
✔ Exam traps cleared
✔ Code included

---

### 👉 NEXT (YOU CHOOSE)

1️⃣ **MCQs (Extension + File Handling)**
2️⃣ **Output-based questions**
3️⃣ **1-page final revision sheet**
4️⃣ **Complete .NET final crash revision**

Just tell me 👍
