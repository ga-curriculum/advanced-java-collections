<h1>
  <span class="headline">Advanced Java Collections</span>
  <span class="subhead">HashSet Class</span>
</h1>

**Learning objective:** By the end of this lesson, you'll be able to write code to implement and query `HashSet` objects.

## The `HashSet` class
`HashSet` is a class in Java that is part of the `java.util` package. It is a collection that uses a hash table for storing elements, which ensures efficient operations such as add, remove, and search. It's purpose is to store unique elements and allow quick access to them.

### Characteristics of `HashSet` objects
1. **No Duplicates**: `HashSet` does not allow duplicate elements.
2. **Unordered**: Elements are not stored in any specific order.
3. **Efficient**: Operations like add, remove, and contains are performed in constant time (O\(1\)) on average.
4. **Allows Null**: `HashSet` permits a single null value.

### Syntax to declare a `HashSet` object
We can create a `HashSet` object using its constructor as shown below:
```java
HashSet<Type> setName = new HashSet<>();
```
- **Type**: Specifies the type of elements to be stored (e.g., `String`, `Integer`, etc.).
- **setName**: The name of the `HashSet` object.

**Example**:
```java
HashSet<String> names = new HashSet<>();
```

## Commonly used methods of `HashSet` class
- **`add(Object o)`**: To add an object to the `HashSet` object. If `Object o` is already-existing in the `HashSet` object, then it doesn't get inserted at all.
- **`remove(Object o)`**: To remove an object from a `HashSet`.
- **`contains(Object o)`**: Checks the existence of an object in a `HashSet` and returns boolean `True` or `False`.
- **`size()`**: Returns the number of objects in a `HashSet`
- **`clear()`**: Deletes all objects in a `HashSet`

## Demo of using `HashSet` class to write programs
Let's write a program to demonstrate using a HashSet to store and retrieve from a collection of unique email addresses.
```java
import java.util.HashSet;

public class HashSetDemo {
    public static void main(String[] args) {
        // Create a HashSet to store email addresses
        HashSet<String> emailAddresses = new HashSet<>();

        // Adding email addresses to the HashSet
        emailAddresses.add("john.doe@example.com");
        emailAddresses.add("jane.smith@example.com");
        emailAddresses.add("john.doe@example.com"); // Duplicate entry

        // Display the HashSet
        System.out.println("Unique Email Addresses: " + emailAddresses);

        // Checking if a particular email exists
        String emailToCheck = "jane.smith@example.com";
        if (emailAddresses.contains(emailToCheck)) {
            System.out.println(emailToCheck + " is in the HashSet.");
        }

        // Removing an email
        emailAddresses.remove("john.doe@example.com");
        System.out.println("After removal: " + emailAddresses);

        // Displaying size of the HashSet
        System.out.println("Number of email addresses: " + emailAddresses.size());
    }
}
```

**Output:**
```
Unique Email Addresses: [john.doe@example.com, jane.smith@example.com]
jane.smith@example.com is in the HashSet.
After removal: [jane.smith@example.com]
Number of email addresses: 1
```
## Final reflections
1. `HashSet` is a powerful way to manage collections of unique elements efficiently.
2. We must always consider the lack of order when working with a HashSet.
3. Null elements are allowed but we have to ensure null checks when accessing.
4. We can use `HashSet` objects judiciously for tasks involving uniqueness and rapid lookup.

## Independent practice
(20 min)

Write a program that takes a paragraph of text and counts the unique words using a HashSet.

#### Example Paragraph:
```text
This is a simple example. This example is simple and clear.