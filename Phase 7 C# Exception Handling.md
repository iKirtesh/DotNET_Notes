Perfect 👍
Below are **COMPLETE & PROPER NOTES on EXCEPTION HANDLING in C#**, written **exactly for EXAM + INTERVIEW**, **NO topic left**, **simple language**, and **code for every concept**.

If you study **only this**, you are fully covered.

---

# 📘 EXCEPTION HANDLING IN C# — COMPLETE NOTES

*(Exam + Interview Oriented | With Code | No Gaps)*

---

## 1️⃣ WHAT IS AN EXCEPTION?

### Definition

> **An exception is a runtime error that disrupts the normal flow of a program.**

### Examples

* Divide by zero
* File not found
* Null reference
* Array index out of range

📌 **Exam line**

> Exceptions occur at **runtime**, not compile time.

---

## 2️⃣ WHY EXCEPTION HANDLING IS NEEDED?

Without exception handling:

* Program crashes
* Abrupt termination
* Poor user experience

With exception handling:

* Program continues safely
* Errors handled gracefully
* Debugging becomes easy

📌 **Interview line**

> Exception handling improves reliability and robustness of applications.

---

## 3️⃣ ERROR vs EXCEPTION (VERY IMPORTANT)

| Error                        | Exception       |
| ---------------------------- | --------------- |
| Compile-time or system error | Runtime problem |
| Cannot be handled            | Can be handled  |
| Example: Syntax error        | Divide by zero  |

---

## 4️⃣ EXCEPTION HANDLING MECHANISM IN C#

C# uses **5 keywords**:

1. `try`
2. `catch`
3. `finally`
4. `throw`
5. `throws` ❌ (Not in C# → use `throw`)

---

## 5️⃣ `try` BLOCK

### Meaning

> Code that **may cause an exception** is written inside `try`.

```csharp
try
{
    int a = 10;
    int b = 0;
    int c = a / b;
}
```

📌 Rules:

* `try` must have **catch or finally**
* Cannot be used alone

---

## 6️⃣ `catch` BLOCK

### Meaning

> Handles the exception thrown in `try`.

```csharp
catch (DivideByZeroException ex)
{
    Console.WriteLine("Cannot divide by zero");
}
```

📌 Rules:

* One `try` → multiple `catch` allowed
* Specific exceptions must come **before** general exception

---

## 7️⃣ MULTIPLE `catch` BLOCKS

```csharp
try
{
    int[] arr = new int[2];
    Console.WriteLine(arr[5]);
}
catch (IndexOutOfRangeException ex)
{
    Console.WriteLine("Index error");
}
catch (Exception ex)
{
    Console.WriteLine("General error");
}
```

📌 **Exam trap**

> Parent exception (`Exception`) must be **last**

---

## 8️⃣ `finally` BLOCK (VERY IMPORTANT)

### Meaning

> Code that **always executes**, whether exception occurs or not.

```csharp
finally
{
    Console.WriteLine("Cleanup code");
}
```

### Used for:

* Closing files
* Releasing resources
* Database connection close

📌 **Exam line**

> `finally` block always executes.

---

## 9️⃣ FLOW OF EXECUTION (EXAM FAVORITE)

```csharp
try → exception → catch → finally
```

If no exception:

```csharp
try → finally
```

---

## 🔟 COMMON BUILT-IN EXCEPTIONS (MUST MEMORIZE)

| Exception                | Cause          |
| ------------------------ | -------------- |
| DivideByZeroException    | Divide by zero |
| NullReferenceException   | Object is null |
| IndexOutOfRangeException | Invalid index  |
| FormatException          | Invalid format |
| FileNotFoundException    | File missing   |

📌 **Interview tip**

> All exceptions derive from `System.Exception`

---

## 1️⃣1️⃣ `throw` KEYWORD

### Meaning

> Used to **explicitly throw an exception**.

```csharp
throw new Exception("Invalid input");
```

### Example

```csharp
if (age < 18)
{
    throw new Exception("Not allowed");
}
```

📌 Exam line

> `throw` is used to create custom error conditions.

---

## 1️⃣2️⃣ RE-THROWING EXCEPTION (IMPORTANT)

```csharp
catch (Exception ex)
{
    Console.WriteLine(ex.Message);
    throw;
}
```

📌 Difference:

* `throw;` → preserves stack trace
* `throw ex;` → resets stack trace ❌

📌 **Interview trap**

---

## 1️⃣3️⃣ USER-DEFINED (CUSTOM) EXCEPTION

### Step 1: Create exception class

```csharp
class AgeException : Exception
{
    public AgeException(string message) : base(message)
    {
    }
}
```

### Step 2: Use it

```csharp
if (age < 18)
{
    throw new AgeException("Age must be 18 or above");
}
```

📌 **Exam line**

> Custom exceptions are created by inheriting `Exception` class.

---

## 1️⃣4️⃣ `using` STATEMENT (RESOURCE MANAGEMENT)

### Meaning

> Automatically disposes resources.

```csharp
using (StreamReader sr = new StreamReader("file.txt"))
{
    Console.WriteLine(sr.ReadLine());
}
```

📌 Internally calls:

```csharp
finally { Dispose(); }
```

---

## 1️⃣5️⃣ `try` WITHOUT `catch` (ALLOWED?)

```csharp
try
{
    // code
}
finally
{
    // cleanup
}
```

✅ Allowed
❌ `try` alone is NOT allowed

---

## 1️⃣6️⃣ NESTED `try-catch`

```csharp
try
{
    try
    {
        int x = 10 / 0;
    }
    catch
    {
        Console.WriteLine("Inner catch");
    }
}
catch
{
    Console.WriteLine("Outer catch");
}
```

📌 Used for layered handling.

---

## 1️⃣7️⃣ EXCEPTION PROPAGATION (INTERVIEW FAVORITE)

If exception not handled:

* It moves to caller
* Continues until handled or program terminates

📌 Exam line

> Unhandled exceptions propagate up the call stack.

---

## 1️⃣8️⃣ CHECKED vs UNCHECKED EXCEPTIONS ❌ (JAVA ONLY)

⚠️ In C#:

* **No checked exceptions**
* All exceptions are runtime

📌 **Interview trap**

---

## 1️⃣9️⃣ BEST PRACTICES (INTERVIEW GOLD)

✔ Catch specific exceptions
✔ Use finally for cleanup
✔ Do not catch `Exception` unnecessarily
✔ Do not use exceptions for normal flow
✔ Log exceptions properly

---

## 2️⃣0️⃣ MOST ASKED EXAM / INTERVIEW QUESTIONS

### Q1

What is exception handling?
✅ Handling runtime errors gracefully

### Q2

Does finally always execute?
✅ Yes

### Q3

Difference between throw and throws?
✅ C# has only `throw`

### Q4

Base class of all exceptions?
✅ `System.Exception`

### Q5

How to create custom exception?
✅ Inherit from `Exception`

---

## 🧠 ONE-LINE FINAL REVISION (VERY IMPORTANT)

> **Exception handling allows a program to handle runtime errors gracefully without crashing.**

---

## ✅ YOU NOW HAVE COMPLETE EXCEPTION HANDLING NOTES

✔ Exam-ready
✔ Interview-ready
✔ All keywords covered
✔ Code included
✔ Traps cleared

---

### 👉 NEXT (YOU CHOOSE)

1️⃣ **Exception Handling MCQs (easy → hard)**
2️⃣ **Output-based questions**
3️⃣ **Short interview Q&A**
4️⃣ **1-page final revision sheet**

Just tell me 👍
