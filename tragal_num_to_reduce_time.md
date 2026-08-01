### enum = কোন কোন option আছে?
### EnumSet = সেই optionগুলোর মধ্যে কোনগুলো নির্বাচিত হয়েছে?
# Java `enum` vs `EnumSet`

## `enum` কী?

`enum` হলো Java-এর একটি বিশেষ type, যা **fixed constants** define করার জন্য ব্যবহৃত হয়।

```java
enum HttpMethod {
    GET,
    POST,
    PUT,
    DELETE
}
```

এখন একটি variable-এ **একটি মাত্র** enum value রাখা যায়।

```java
HttpMethod method = HttpMethod.GET;
```

এখানে `method`-এ শুধু `GET` আছে।

---

# `EnumSet` কী?

`EnumSet` হলো **enum values-এর জন্য একটি বিশেষ Set implementation**।

এটি শুধুমাত্র `enum` type-এর সাথে কাজ করে এবং একই সাথে **একাধিক enum constant** সংরক্ষণ করতে পারে।

```java
EnumSet<HttpMethod> methods =
        EnumSet.of(HttpMethod.GET, HttpMethod.POST);
```

এখন `methods`-এর মধ্যে আছে:

```
GET
POST
```

---

# `enum` vs `EnumSet`

| enum                            | EnumSet                        |
| ------------------------------- | ------------------------------ |
| নতুন enum type তৈরি করে         | enum values-এর Set তৈরি করে    |
| একটি variable-এ একটি value থাকে | একাধিক enum value রাখা যায়    |
| Constant define করে             | Selected constants সংরক্ষণ করে |
| Example: `Status.ACTIVE`        | Example: `{GET, POST}`         |

---

# Example

### enum

```java
enum Permission {
    READ,
    WRITE,
    DELETE
}
```

একটি Permission

```java
Permission permission = Permission.READ;
```

---

### EnumSet

একাধিক Permission

```java
EnumSet<Permission> permissions =
        EnumSet.of(
            Permission.READ,
            Permission.WRITE
        );
```

Output (Conceptually)

```
READ
WRITE
```

---

# কেন `EnumSet` ব্যবহার করবো?

যখন একাধিক enum constant একসাথে রাখতে হবে।

উদাহরণ:

* HTTP Methods
* User Permissions
* Days of Week
* Roles
* Feature Flags

---

# কেন `EnumSet` দ্রুত?

`HashSet`-এর মতো Hash Table ব্যবহার করে না।

`EnumSet` ভিতরে **Bit Vector (Bit Mask)** ব্যবহার করে।

ধরো

```java
enum HttpMethod {
    GET,
    POST,
    PUT,
    DELETE
}
```

Memory Representation

```
GET  POST  PUT  DELETE
 0     0     0      0
```

`DELETE` add করলে

```
GET  POST  PUT  DELETE
 0     0     0      1
```

শুধু একটি bit পরিবর্তন হয়।

---

# HashSet vs EnumSet

## HashSet

```
HashSet
   │
HashMap
   │
Bucket
   │
Node
   │
Enum Object
```

প্রতিবার `add()` করার সময়

* hashCode()
* Bucket calculate
* Collision check
* Node create

---

## EnumSet

```
Bit Vector

GET POST PUT DELETE

1    0    1     0
```

শুধু bit set/clear হয়।

---

# Performance Comparison

| Feature            | EnumSet    | HashSet    |
| ------------------ | ---------- | ---------- |
| add()              | ⭐⭐⭐⭐⭐      | ⭐⭐⭐        |
| contains()         | ⭐⭐⭐⭐⭐      | ⭐⭐⭐⭐       |
| remove()           | ⭐⭐⭐⭐⭐      | ⭐⭐⭐⭐       |
| Memory Usage       | খুব কম     | বেশি       |
| Internal Structure | Bit Vector | Hash Table |

---

# Common Factory Methods

### Empty EnumSet

```java
EnumSet<HttpMethod> methods =
        EnumSet.noneOf(HttpMethod.class);
```

---

### With Initial Values

```java
EnumSet<HttpMethod> methods =
        EnumSet.of(HttpMethod.GET, HttpMethod.POST);
```

---

### All Constants

```java
EnumSet<HttpMethod> methods =
        EnumSet.allOf(HttpMethod.class);
```

---

### Range

```java
EnumSet<Day> days =
        EnumSet.range(Day.MON, Day.FRI);
```

---

### Copy

```java
EnumSet<HttpMethod> copy =
        EnumSet.copyOf(methods);
```

---

# When to Use?

✅ Use **enum** when:

* Fixed constants define করতে হবে।
* একটি variable-এ একটি enum value থাকবে।

Example:

```java
Status status = Status.ACTIVE;
```

---

✅ Use **EnumSet** when:

* একাধিক enum constant সংরক্ষণ করতে হবে।
* Fast lookup দরকার।
* কম memory ব্যবহার করতে হবে।

Example:

```java
EnumSet<Permission> permissions =
        EnumSet.of(
            Permission.READ,
            Permission.WRITE
        );
```

---

# Interview Points ⭐

* `enum` একটি **special Java type** যা fixed constants define করে।
* `EnumSet` হলো **enum values-এর optimized Set implementation**।
* `EnumSet` শুধুমাত্র `enum` type-এর সাথে কাজ করে।
* `EnumSet` ভিতরে **Bit Vector (Bit Mask)** ব্যবহার করে, তাই এটি `HashSet`-এর তুলনায় দ্রুত এবং কম memory ব্যবহার করে।
* `EnumSet` ব্যবহার করা হয় যখন **একাধিক enum constants** একসাথে সংরক্ষণ করতে হয়।


```
import java.util.Arrays;

enum WEEK{
    SAT,SUN,MON,TUE,WED,THU,FRI;


}
enum HttpMethod{
    GET,POST,PUT,DELETE,UNKNOWN;

    private static final HttpMethod[] VALUES;
    static {
        VALUES =values();
    }
    public static HttpMethod fromString(String method)
    {
        return Arrays.stream(VALUES).filter(m->m.name().equals(method)).findFirst()
                .orElse(UNKNOWN);
    }
}
public class Main {




    public static void main(String[] args) {
        System.out.println(HttpMethod.fromString("PUT"));

    }
 }
 ```
```
import java.util.Arrays;
import java.util.EnumSet;
import java.util.HashSet;
import java.util.Set;

enum Status{
    COMPLETE("complete"),
    ACTIVE("active8898"),
    PENDING("pending");
    private final String label;
    Status(String label) {
        this.label = label;
    }

    public String getLabel() {
        return label;
    }
}

enum HttpMethod{
    GET,POST,PUT,DELETE,UNKNOWN;

    private static final HttpMethod[] VALUES;
    static {
        VALUES =values();
    }
    public static HttpMethod fromString(String method)
    {
        return Arrays.stream(VALUES).filter(m->m.name().equals(method)).findFirst()
                .orElse(UNKNOWN);
    }
}
public class Main {




    public static void main(String[] args) {

        Set<HttpMethod>methods1 = EnumSet.noneOf(HttpMethod.class);
        var st = System.nanoTime();
        methods1.add(HttpMethod.DELETE);
        var et = System.nanoTime();
        System.out.println(et-st);

        Set<HttpMethod>methods2 = new HashSet<>();
        var st1 = System.nanoTime();
        methods2.add(HttpMethod.DELETE);
        var et2 = System.nanoTime();
        System.out.println(et2-st1);

        System.out.println(HttpMethod.fromString("PUT"));
        System.out.println(Status.ACTIVE.getLabel());

    }
 }
```
