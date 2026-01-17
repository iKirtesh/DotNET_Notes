Perfect 👍
Below are **COMPLETE, EXAM + INTERVIEW READY NOTES on COLLECTIONS in C#**,
**NO topic left**, **clear differences**, **WHY/WHEN to use**, and **CODE for each**.

This topic is **VERY VERY IMPORTANT** — many MCQs + interview questions come from here.

---

# 📘 COLLECTIONS IN C# — COMPLETE NOTES

*(Exam + Interview Oriented | With Code | No Gaps)*

---

## 1️⃣ WHAT ARE COLLECTIONS?

### Definition

> **Collections are classes used to store, manage, and manipulate a group of objects dynamically.**

### Why collections?

* Store multiple values
* Dynamic size (grow/shrink)
* Built-in methods (Add, Remove, Sort)

📌 **Exam line**

> Collections overcome the limitations of arrays.

---

## 2️⃣ TYPES OF COLLECTIONS IN C#

C# has **TWO MAIN TYPES**:

1️⃣ **Non-Generic Collections**
2️⃣ **Generic Collections** ✅ (MOST IMPORTANT)

---

# 🔴 A) NON-GENERIC COLLECTIONS

*(OLD STYLE — YOU MUST KNOW BUT AVOID IN PRACTICE)*

Namespace:

```csharp
using System.Collections;
```

---

## ❌ WHY NON-GENERIC COLLECTIONS ARE AVOIDED?

### 1️⃣ Not type-safe

* Can store **any data type**
* Errors occur at runtime

### 2️⃣ Boxing / Unboxing

* Value types converted to object
* Performance issue

📌 **Exam line**

> Non-generic collections are not type-safe and cause boxing/unboxing.

---

## 🔹 1. ArrayList

### Meaning

> Dynamic array that can store **any type of data**.

```csharp
ArrayList al = new ArrayList();
al.Add(10);
al.Add("Hello");
al.Add(3.5);
```

❌ Problems:

* Type casting required
* Runtime error possible

📌 Exam trap

> ArrayList stores objects as `object`

---

## 🔹 2. Hashtable

### Meaning

> Stores data in **key–value pairs** (keys must be unique).

```csharp
Hashtable ht = new Hashtable();
ht.Add(1, "One");
ht.Add(2, "Two");
```

❌ Problems:

* No type safety
* Casting required

---

## 🔹 3. Stack (Non-generic)

### Meaning

> Follows **LIFO** (Last In, First Out)

```csharp
Stack s = new Stack();
s.Push(10);
s.Push(20);
Console.WriteLine(s.Pop()); // 20
```

📌 Exam line

> Stack follows LIFO principle

---

## 🔹 4. Queue (Non-generic)

### Meaning

> Follows **FIFO** (First In, First Out)

```csharp
Queue q = new Queue();
q.Enqueue(10);
q.Enqueue(20);
Console.WriteLine(q.Dequeue()); // 10
```

📌 Exam line

> Queue follows FIFO principle

---

# 🟢 B) GENERIC COLLECTIONS (MOST IMPORTANT)

Namespace:

```csharp
using System.Collections.Generic;
```

### Why Generic Collections?

✔ Type-safe
✔ No boxing/unboxing
✔ Better performance
✔ Compile-time checking

📌 **Exam line**

> Generic collections are type-safe and faster than non-generic collections.

---

## 🔹 1. `List<T>`

### Meaning

> Dynamic array that stores **same type of elements**.

```csharp
List<int> list = new List<int>();
list.Add(10);
list.Add(20);
```

### Features

* Dynamic size
* Index-based access
* Faster than ArrayList

📌 **Exam favorite**

> List is type-safe, ArrayList is not

---

## 🔹 List vs Array

| Feature     | Array  | List            |
| ----------- | ------ | --------------- |
| Size        | Fixed  | Dynamic         |
| Type safety | Yes    | Yes             |
| Performance | Faster | Slightly slower |
| Flexibility | Low    | High            |

📌 Exam line

> Use List when size is not fixed

---

## 🔹 List vs ArrayList (VERY IMPORTANT)

| Feature            | List<T> | ArrayList |
| ------------------ | ------- | --------- |
| Type-safe          | ✅       | ❌         |
| Boxing             | ❌       | ✅         |
| Performance        | High    | Low       |
| Compile-time error | ✅       | ❌         |

📌 **Exam trap**

> List<T> is preferred over ArrayList

---

## 🔹 2. `Dictionary<TKey, TValue>`

### Meaning

> Stores data as **key–value pairs** with type safety.

```csharp
Dictionary<int, string> dict = new Dictionary<int, string>();
dict.Add(1, "One");
dict.Add(2, "Two");
```

### Features

* Fast lookup
* Keys must be unique
* Type-safe

📌 Exam line

> Dictionary stores data as key-value pairs

---

## 🔹 Dictionary vs Hashtable (VERY IMPORTANT)

| Feature     | Dictionary  | Hashtable |
| ----------- | ----------- | --------- |
| Type-safe   | ✅           | ❌         |
| Boxing      | ❌           | ✅         |
| Performance | High        | Low       |
| Thread-safe | ❌ (default) | ✅         |

📌 Exam trap

> Hashtable is thread-safe, Dictionary is not (by default)

---

## 🔹 3. `Stack<T>`

### Meaning

> Generic stack following **LIFO**.

```csharp
Stack<int> st = new Stack<int>();
st.Push(10);
st.Push(20);
Console.WriteLine(st.Pop()); // 20
```

📌 Exam favorite

> LIFO → Stack

---

## 🔹 4. `Queue<T>`

### Meaning

> Generic queue following **FIFO**.

```csharp
Queue<int> q = new Queue<int>();
q.Enqueue(10);
q.Enqueue(20);
Console.WriteLine(q.Dequeue()); // 10
```

📌 Exam favorite

> FIFO → Queue

---

## 🔹 5. `HashSet<T>`

### Meaning

> Stores **unique elements only**.

```csharp
HashSet<int> hs = new HashSet<int>();
hs.Add(10);
hs.Add(10);  // Ignored
```

### Features

* No duplicates
* Fast search
* Unordered

📌 Exam line

> HashSet does not allow duplicate values

---

## 🔥 MOST IMPORTANT DIFFERENCES (EXAM GOLD)

### Stack vs Queue

| Stack      | Queue             |
| ---------- | ----------------- |
| LIFO       | FIFO              |
| Push / Pop | Enqueue / Dequeue |

---

### Dictionary vs List

| Dictionary  | List               |
| ----------- | ------------------ |
| Key–Value   | Index-based        |
| Fast lookup | Sequential         |
| Unique keys | Duplicates allowed |

---

## 🧠 EXAM FAVORITE ONE-LINERS

* FIFO → Queue
* LIFO → Stack
* Key–Value → Dictionary
* Unique values → HashSet
* Dynamic array → List
* Avoid ArrayList → Not type-safe

---

## 🎯 MOST ASKED EXAM / INTERVIEW QUESTIONS

1. Why avoid non-generic collections?
2. Difference between List and ArrayList
3. Dictionary vs Hashtable
4. Stack vs Queue
5. Why generics are faster?
6. When to use HashSet?
7. Which collection ensures uniqueness?

---

## 🧠 FINAL REVISION LINE (VERY IMPORTANT)

> **Generic collections are type-safe, faster, and preferred over non-generic collections.**

---

## ✅ YOU NOW HAVE COMPLETE COLLECTIONS NOTES

✔ Exam-ready
✔ Interview-ready
✔ All types covered
✔ Code included
✔ Differences clarified

---

### 👉 NEXT (YOU CHOOSE)

1️⃣ **Collections MCQs (easy → hard)**
2️⃣ **Output-based questions**
3️⃣ **1-page final revision sheet**
4️⃣ **Real interview questions**

Just tell me 👍
