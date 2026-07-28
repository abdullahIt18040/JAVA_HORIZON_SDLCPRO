# Java Enum (Enumeration) - নোট

## `enum` কী?

`enum` (Enumeration) হলো Java-এর একটি **special data type**, যা **নির্দিষ্ট (fixed) কিছু constant value** সংরক্ষণ করতে ব্যবহৃত হয়।

**উদাহরণ:**

* Week Days
* Months
* Order Status
* Payment Status
* Employee Role

---

# Syntax

```java
enum WEEK {
    SATURDAY,
    SUNDAY,
    MONDAY,
    TUESDAY,
    WEDNESDAY,
    THURSDAY,
    FRIDAY
}
```

---

# Enum ব্যবহার

```java
WEEK today = WEEK.MONDAY;

System.out.println(today);
```

**Output**

```text
MONDAY
```

---

# Method-এ Enum Pass করা

```java
enum WEEK {
    SATURDAY, SUNDAY, MONDAY
}

public class Main {

    static void fun(WEEK week) {
        System.out.println(week);
    }

    public static void main(String[] args) {
        fun(WEEK.SUNDAY);
    }
}
```

---

# সকল Enum Value (`values()`)

```java
for (WEEK day : WEEK.values()) {
    System.out.println(day);
}
```

---

# Index বের করা (`ordinal()`)

```java
System.out.println(WEEK.SATURDAY.ordinal()); // 0
System.out.println(WEEK.MONDAY.ordinal());   // 2
```

---

# String থেকে Enum (`valueOf()`)

```java
WEEK day = WEEK.valueOf("MONDAY");

System.out.println(day);
```

---

# Enum-এ Field, Constructor ও Method

```java
enum WEEK {

    SATURDAY(1),
    SUNDAY(2),
    MONDAY(3);

    private int value;

    WEEK(int value) {
        this.value = value;
    }

    public int getValue() {
        return value;
    }
}
```

ব্যবহার

```java
System.out.println(WEEK.MONDAY.getValue());
```

---

# Enum-এর Method

```java
enum WEEK {

    MONDAY;

    public void print() {
        System.out.println("Today is " + this);
    }
}

WEEK.MONDAY.print();
```

---

# Switch-এর সাথে Enum

```java
WEEK day = WEEK.SUNDAY;

switch (day) {

    case SATURDAY:
        System.out.println("Weekend");
        break;

    case SUNDAY:
        System.out.println("Holiday");
        break;

    default:
        System.out.println("Working Day");
}
```

---

# Real Project Example

### Order Status

```java
enum OrderStatus {
    PENDING,
    PROCESSING,
    SHIPPED,
    DELIVERED,
    CANCELLED
}
```

### Employee Role

```java
enum Role {
    ADMIN,
    MANAGER,
    EMPLOYEE
}
```

### Payment Status

```java
enum PaymentStatus {
    SUCCESS,
    FAILED,
    PENDING
}
```

---

# Enum-এর সুবিধা

* ✅ Type Safe (শুধু নির্ধারিত constant ব্যবহার করা যায়)
* ✅ Compile-Time Error (ভুল constant লিখলে compile error)
* ✅ Readable ও Clean Code
* ✅ Maintain করা সহজ
* ✅ `switch`-এর সাথে সহজে ব্যবহার করা যায়
* ✅ Field, Constructor এবং Method রাখা যায়

---

# String vs Enum

| String                    | Enum                                   |
| ------------------------- | -------------------------------------- |
| Typo হওয়ার সম্ভাবনা বেশি | Compile Error দেয়                     |
| যেকোনো String রাখা যায়   | শুধুমাত্র নির্ধারিত Constant রাখা যায় |
| Type Safe নয়             | Type Safe                              |
| Maintain করা কঠিন         | Maintain করা সহজ                       |

---

# Interview Questions

### 1. Enum কী?

Java-এর একটি special data type যা নির্দিষ্ট কিছু constant value সংরক্ষণ করতে ব্যবহৃত হয়।

### 2. Enum কেন ব্যবহার করা হয়?

* Type Safety
* Compile-Time Checking
* Readability
* Maintainability

### 3. Enum-এ কি Constructor থাকতে পারে?

হ্যাঁ। তবে Constructor implicit `private` হয় এবং বাইরে থেকে call করা যায় না।

### 4. Enum-এ কি Method থাকতে পারে?

হ্যাঁ। Field, Constructor এবং Method—সবই রাখা যায়।

### 5. Enum কি Class?

হ্যাঁ। প্রতিটি `enum` implicitভাবে `java.lang.Enum` class-কে extend করে।

---

# গুরুত্বপূর্ণ Methods

| Method      | কাজ                             |
| ----------- | ------------------------------- |
| `values()`  | সকল Enum Constant Return করে    |
| `valueOf()` | String থেকে Enum Return করে     |
| `ordinal()` | Enum-এর Index Return করে        |
| `name()`    | Enum Constant-এর নাম Return করে |

---

# সংক্ষেপে মনে রাখুন

* `enum` = Fixed Constants-এর Collection।
* `enum` Type Safe।
* Compile-Time Error প্রদান করে।
* `switch`-এর সাথে বেশি ব্যবহার হয়।
* Field, Constructor এবং Method রাখা যায়।
* Real Project-এ Status, Role, Priority, Payment, Gender ইত্যাদির জন্য `enum` ব্যবহার করা হয়।

এই নোটটি GitHub Markdown-এর জন্য উপযোগী। চাইলে আমি একই ফরম্যাটে **Create notes on Java OOP, Create notes on Interface, Create notes on Abstract Class, Create notes on Exception Handling, Create notes on Multithreading**-এর নোটও তৈরি করে দিতে পারি।
