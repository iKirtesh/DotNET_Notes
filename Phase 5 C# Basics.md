Perfect.
Below are **PROPER, COMPLETE C# BASIC NOTES** (exam + interview ready) **with NOTHING LEFT**, followed by **MCQs from EASY → MEDIUM → HARD**.

This is **final-material level**.
If you study **only this**, you are safe for **CCEE + interviews**.

---

# 📘 C# BASICS – COMPLETE NOTES

*(No OOP | Exam + Interview Oriented)*

---

## 1️⃣ Structure of C# Program

```csharp
using System;

class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("Hello");
    }
}
```

### Key Points

* `using System` → imports built-in classes
* `class` → container of code
* `Main()` → entry point of execution
* Program **starts only from Main**
* `Main` must be **static**

---

## 2️⃣ Data Types in C#

### 🔹 Categories

1. **Value Types**
2. **Reference Types**

---

### Value Types

Examples:

* int, float, double, bool, char
* struct, enum

Characteristics:

* Store **actual value**
* Stored in **stack**
* Copied on assignment
* Change does NOT affect original

```csharp
int a = 10;
int b = a;
b = 20;   // a = 10
```

---

### Reference Types

Examples:

* string
* array
* class
* object

Characteristics:

* Store **address**
* Object stored in **heap**
* Shared on assignment
* Change affects all references

```csharp
int[] a = {1,2};
int[] b = a;
b[0] = 99;   // a[0] = 99
```

---

## 3️⃣ Stack vs Heap

| Stack              | Heap              |
| ------------------ | ----------------- |
| Stores value types | Stores objects    |
| Fast               | Slower            |
| Auto cleanup       | Garbage Collector |
| LIFO               | Dynamic           |

---

## 4️⃣ `var` Keyword

* Type inferred at **compile time**
* Strongly typed
* Must be initialized
* Not dynamic

```csharp
var x = 10;   // int
```

❌ Invalid:

```csharp
var x;
```

---

## 5️⃣ `static` Keyword

* Belongs to **class**
* Only **one copy**
* Shared by all objects

### Why Main is static?

* Program runs **before object creation**

Rules:

* Static → cannot access non-static
* Non-static → can access static

---

## 6️⃣ `const` vs `readonly`

### `const`

* Compile-time constant
* Value fixed forever
* Always static

```csharp
const int x = 10;
```

---

### `readonly`

* Runtime constant
* Value set once (constructor)
* Can be instance or static

```csharp
readonly int y;
```

---

### Difference Table

| Feature        | const        | readonly            |
| -------------- | ------------ | ------------------- |
| Value set      | Compile time | Runtime             |
| Change later   | ❌            | ❌ after constructor |
| Method allowed | ❌            | ✅                   |
| Static         | Yes          | No (default)        |

---

## 7️⃣ Access Modifiers

| Modifier  | Accessible where |
| --------- | ---------------- |
| private   | Same class       |
| protected | Class + derived  |
| internal  | Same assembly    |
| public    | Everywhere       |

Important:

* Default for class members → **private**
* Default for class → **internal**

---

## 8️⃣ Method Parameters

### `ref`

* Must be initialized
* Read & write

```csharp
void Change(ref int x)
```

---

### `out`

* No initialization required
* Must assign inside method

```csharp
void Get(out int x)
```

👉 **Why no initialization?**
Because method guarantees assignment.

---

### `in`

* Passed by reference
* Read-only

---

### Comparison

| Keyword | Read | Write | Init needed |
| ------- | ---- | ----- | ----------- |
| ref     | ✅    | ✅     | ✅           |
| out     | ❌    | ✅     | ❌           |
| in      | ✅    | ❌     | ✅           |

---

## 9️⃣ `string` vs `StringBuilder`

### string

* Immutable
* New object created on change
* Thread-safe

```csharp
string s = "Hi";
s += "!";
```

---

### StringBuilder

* Mutable
* Same object reused
* Fast for loops

```csharp
StringBuilder sb = new StringBuilder();
```

---

## 🔟 Default Values

| Type   | Default |
| ------ | ------- |
| int    | 0       |
| bool   | false   |
| string | null    |
| object | null    |

---

# 🎯 MCQs (EASY → HARD)

---

## 🟢 EASY MCQs

### Q1

Execution of C# program starts from:
A) class
B) using
C) Main
D) Console

✅ **Answer: C**

---

### Q2

Which is value type?
A) string
B) array
C) int
D) class

✅ **Answer: C**

---

### Q3

Where are value types stored?
A) Heap
B) Stack
C) GC
D) Register

✅ **Answer: B**

---

### Q4

Default access modifier for class members?
A) public
B) protected
C) internal
D) private

✅ **Answer: D**

---

## 🟡 MEDIUM MCQs

### Q5

Which keyword infers type at compile time?
A) dynamic
B) var
C) object
D) auto

✅ **Answer: B**

---

### Q6

Why Main method is static?
A) Faster execution
B) Memory saving
C) Runs without object
D) Security

✅ **Answer: C**

---

### Q7

Which does NOT require initialization?
A) ref
B) in
C) out
D) static

✅ **Answer: C**

---

### Q8

Which is immutable?
A) StringBuilder
B) char[]
C) string
D) array

✅ **Answer: C**

---

## 🔴 HARD MCQs (CCEE LEVEL)

---

### Q9

```csharp
int x = 10;
Change(ref x);
Console.WriteLine(x);
```

If Change sets x = 20, output?

A) 10
B) 20
C) Error
D) Garbage

✅ **Answer: B**

---

### Q10

Which statement is TRUE?

A) var is dynamic
B) readonly is compile-time constant
C) const can call methods
D) readonly value can be set in constructor

✅ **Answer: D**

---

### Q11

Which creates new object on every modification?
A) StringBuilder
B) char[]
C) string
D) Span

✅ **Answer: C**

---

### Q12

Which combination is correct?

A) Value type → Heap
B) Reference type → Stack
C) Value type → Copy
D) Reference type → Copy

✅ **Answer: C**

---

### Q13

Why out parameter must be assigned inside method?

A) Runtime rule
B) CLR rule
C) Compiler enforcement
D) GC rule

✅ **Answer: C**

---

## ✅ FINAL CONFIDENCE CHECK

If you can answer:

* Value vs reference
* const vs readonly
* ref vs out
* string vs StringBuilder

👉 **You are exam-ready**.

---

### NEXT (YOU CHOOSE)

* 🔁 More **hard MCQs**
* 🧠 **Output-based questions**
* 📄 **1-page final revision sheet**
* 🎤 **Interview rapid-fire Q&A**

Just say it.
